# xray-config

каскад vpn: ru -> eu.

сайт-заглука живёт отдельно и разворачивается без vpn.
на ru vps бд и бекенд сайта-заглушки разворачиваются отдельно, angie и xray — отсюда.

## Структура

    angie-ru/        TLS и сайт на основном домене, vpn-вход, раздача конфигов
    xray-ru/         inbound от клиента, outbound в eu по ipv6 через reality
    angie-eu/        sni-маршрутизатор на 443 + сайт-заглушка, tls не терминирует
    xray-eu/         reality + xhttp, финальная маршрутизация: warp / direct / block
    warp-eu/         локальный socks Cloudflare WARP (1080)
    client.json      шаблон клиентского конфига, наполняется через envsubst
    docker-compose.yml  сервисы разнесены по профилям ru и eu

геодата (`geoip.dat`, `geosite.dat`) в папках не хранится — скачивается при билде.

запуск без `--profile` не поднимает ничего — профиль обязателен.

## Как это работает

    клиент
      | HTTPS (H2), SNI = DOMAIN_URL, секретный путь XRAY_PATH
      | VLESS + TLS + XHTTP packet-up, uTLS chrome, obfuscation
      v
    RU :443  angie-ru
      +-- /                   -> host.docker.internal:3000   сайт-заглушка
      +-- /<XRAY_PATH>        -> xray-ru:3000                 vpn
      +-- CONFIG_URL/configs/ -> /var/www/configs/             duckdns, файлы руками
                                     |
                                     | VLESS + TLS + XHTTP (packet-up, obfuscation)
                                     v
                                xray-ru
                                     |
                                     | VLESS + REALITY + XHTTP (stream-one)
                                     | IPv6 -> [XRAY_IPV6]:443
                                     v
    EU :443  angie-eu (stream ssl_preread, сырой tcp)
      +-- SNI = XRAY_URL          -> 127.0.0.1:8443  сайт-заглушка
      +-- остальные SNI (REALITY) -> xray-eu:443
                                          |
                                          v
                                     xray-eu
                                       +-- geoip:ru, геосайт ru -> block
                                       +-- youtube, всё остальное -> direct
                                       +-- google ai + авторизация -> warp-eu, при отказе direct

почему REALITY и ssl_preread на eu:

- на ru `angie-ru` по-прежнему терминирует TLS: провайдер в РФ видит только
  обычный https на основной домен сайта, иностранный sni не светится;
- на eu `angie-eu` TLS **не терминирует** — REALITY обязан увидеть исходный
  ClientHello, чтобы отличить своего клиента от зондировщика. `stream` с
  `ssl_preread` лишь маршрутизирует сырой tcp по sni: свой домен уходит на
  локальную заглушку, а запросы под sni цели REALITY (`REALITY_SERVER_NAME`)
  прозрачно уходят в `xray-eu`, который невалидные подключения форвардит на
  `REALITY_TARGET`;
- ClientHello от `xray-ru` к eu при этом выглядит как обычный визит к легитимному
  сайту (`REALITY_SERVER_NAME`), а не как vpn-рукопожатие к подозрительной подсети.

почему обфускация xhttp:

- убраны ручные `extra.headers`: статический `User-Agent` / `Content-Type` вместе
  с uTLS Chrome были двойной приметой;
- включён `xPaddingObfsMode` + `tokenish`: вместо известного маркера
  `Referer: ...?x_padding=XXXX...` генерируется случайный токен в `_dc`;
- `sessionIDPlacement` / `seqPlacement` перенесены в cookie — в path больше нет
  канонического UUIDv4;
- `scMinPostsIntervalMs: "10-50"` размывает фиксированный интервал отправки;
- `xmux.maxConnections: "4-6"` держит число одновременных соединений в пределах
  браузерной нормы (≤6), чтобы не срабатывал лимит ТСПУ на частые ClientHello.

почему ipv6 на хопе ru -> eu:

- ipv6 из той же подсети Baxet имеет другую адресную репутацию и режется реже;
- смена ipv4 внутри той же подсети при эвристике по AS/подсети ничего не даёт;
- ipv6 не отменяет REALITY и XMUX: это дополнительный слой, а не замена.

почему так (маршрутизация на eu):

- google блокирует ip датацентров у gemini, ai studio, notebooklm и antigravity.
  через warp идут только эти домены плюс `accounts.google.com`, `gstatic.com`,
  `googleusercontent.com` — чтобы аккаунт и сам сервис видели один и тот же ip;
- youtube (`youtube.com`, `googlevideo.com`, `ytimg.com`, `youtubei.googleapis.com`)
  и весь остальной трафик идут напрямую: гонять видео через warp бессмысленно,
  это дешевле по памяти и быстрее;
- `observatory` следит только за warp, поэтому при его падении google-домены
  уходят в `direct` через `fallbackTag`, а не в `block`.

## Переменные

копируется `.env.example` -> `.env` на каждой ноде, значения реальные только на сервере.

    DOMAIN_URL            основной домен сайта, адрес подключения клиентов
    CONFIG_URL            duckdns-домен с текстовыми конфигами
    XRAY_PATH             секретный путь, обязан совпадать на ru и eu
    CLIENT_ID             uuid клиента, обязан совпадать на ru, eu и в клиенте
    XRAY_URL              домен сайта-заглушки на eu (сертификат и SNI angie-eu)
    XRAY_IPV6             ipv6-адрес eu-ноды, адрес outbound «eu» в xray-ru
    REALITY_TARGET        цель fallback: «домен:443», например example.org:443
    REALITY_SERVER_NAME   SNI цели REALITY, обязан приниматься REALITY_TARGET
    REALITY_PRIVATE_KEY   приватный ключ x25519 сервера (только eu)
    REALITY_PUBLIC_KEY    публичный ключ из той же пары (только ru, поле password)
    REALITY_SHORT_ID      shortId до 16 hex-символов, чётное число символов
    TLS_FINGERPRINT       uTLS-отпечаток клиента и xray-ru -> eu, по умолчанию chrome

на eu нужны: `XRAY_URL`, `XRAY_PATH`, `CLIENT_ID`, `REALITY_TARGET`,
`REALITY_SERVER_NAME`, `REALITY_PRIVATE_KEY`, `REALITY_SHORT_ID`.
на ru нужны: `DOMAIN_URL`, `CONFIG_URL`, `XRAY_PATH`, `CLIENT_ID`, `XRAY_IPV6`,
`REALITY_SERVER_NAME`, `REALITY_PUBLIC_KEY`, `REALITY_SHORT_ID`, `TLS_FINGERPRINT`.

`XRAY_PATH` не должен пересекаться с маршрутами сайта (`/system`, `/planet`,
`/get_systems`, `/configs`). каноничный формат — с ведущим `/` и без завершающего:

    XRAY_PATH=/wertujhgfds

одинаковый в ru и eu, в клиенте `path` тот же. Xray нормализует путь сам и
допишет `/`, но Angie нет: раньше значение без ведущего `/` давало
`location wertujhgfds`, который никогда не совпадал с URI `/wertujhgfds/...`.
Теперь Dockerfile нормализует значение перед подстановкой, так что
`wertujhgfds`, `/wertujhgfds` и `/wertujhgfds/` работают одинаково.

### Подготовка REALITY

1. сгенерировать пару ключей на eu:

       xray x25519

   `PrivateKey` -> `REALITY_PRIVATE_KEY` в `.env` на eu,
   `Password (PublicKey)` -> `REALITY_PUBLIC_KEY` в `.env` на ru.

2. shortId (можно сгенерировать случайно, 8 байт = 16 hex):

       openssl rand -hex 8

   один и тот же `REALITY_SHORT_ID` на обеих нодах (หรือ пустая строка,
   тогда `shortIds: [""]` и `shortId: ""`).

3. выбрать `REALITY_TARGET` и `REALITY_SERVER_NAME`:

       xray tls ping example.org:443

   цель должна быть реальным сайтом с большим сертификатом, принимать выбранный
   SNI и желательно находится в той же ASN, что и eu-нода — иначе сервер станет
   открытым ретранслятором для чужих запросов. не берите сайты за Cloudflare CDN
   и слишком популярные цели, которые уже светятся в списках (Xray предупредит
   при `xray -test`). `REALITY_SERVER_NAME` обычно равен домену цели без порта.

### IPv6 и Docker

- на eu: хостинг должен выдать IPv6, а Docker должен уметь публиковать IPv6
  (в `/etc/docker/daemon.json`: `"ipv6": true`, `"fixed-cidr-v6": "fd00::/8"` и
  маршрут IPv6 на хост). При `"ipv6": true` запись `"443:443"` в compose уже
  слушает и IPv4, и `[::]:443` — отдельную строку `"[::]:443:443"` добавлять
  **нельзя**, иначе Docker падает с `failed to bind host port [::]:443/tcp:
  address already in use`. Внутри контейнера `angie-eu` слушает `443` и
  `[::]:443`.
- на ru: сеть `app-network-ru` в compose уже включена с `enable_ipv6: true` и
  ULA-подсетью `fd00:7275:7275::/64`, Docker сам настраивает NAT66 наружу.
- проверить ipv6-выход из контейнера ru:

       docker exec xray-ru wget -6 -qO- https://cloudflare.com/cdn-cgi/trace

  в ответе должен быть адрес `ip=...` в формате IPv6.

## Развертывание

1. на обеих нодах подготовить `.env`:

       cp .env.example .env

   и заполнить переменные по разделу выше (REALITY-ключи и IPv6 обязательны).

2. ru vps — сначала поднять бекенд сайта-заглушки (postgres + web)
   по его собственному compose-файлу:

       docker compose -f <путь к бекенду>/docker-compose.yml up -d --build

   `web` слушает `3000:3000`, `angie-ru` заходит на него через
   `host.docker.internal:3000`. затем в этом каталоге:

       docker compose --profile ru up -d --build

3. eu vps:

       docker compose --profile eu up -d --build

4. геодата в репозитории не лежит: `geoip.dat` и `geosite.dat` скачиваются
   при билде из `XTLS/Xray-rules-dat` (geoip-lite + geosite standard) и
   кладутся в `/usr/local/share/xray`. чтобы обновить ядро и геодату —
   пересобрать без кэша (в актуальном ядре ≥ v26.11.9 дефолтный uTLS —
   Chrome 155, а в v26.12.22 добавлена эмуляция H2 Chromium для XHTTP):

       docker compose --profile ru build --no-cache xray-ru
       docker compose --profile eu build --no-cache xray-eu

5. проверить конфиги перед проверкой боем:

       docker exec angie-ru   angie -t -c /etc/angie/angie.conf
       docker exec angie-eu   angie -t -c /etc/angie/angie.conf
       docker exec xray-ru    sh -c 'envsubst < /etc/xray/config.template.json > /tmp/config.json && xray -test -c /tmp/config.json'
       docker exec xray-eu    sh -c 'envsubst < /etc/xray/config.template.json > /tmp/config.json && xray -test -c /tmp/config.json'

6. сгенерировать клиентский конфиг из корня репозитория одной командой:

       envsubst '$DOMAIN_URL $CLIENT_ID $XRAY_PATH $TLS_FINGERPRINT' < client.json > angie-ru/configs/client.json

   проверить и положить на устройство; раздаётся также по
   `https://CONFIG_URL/configs/client.json`.

## Клиент

`client.json` в корне — полный рабочий конфиг для Xray-core: локальные
`socks` на `1080` (с UDP) и `http` на `1081`, outbound `proxy` в `DOMAIN_URL:443`.

    address:      DOMAIN_URL
    port:         443
    uuid:         CLIENT_ID
    network:      xhttp
    mode:         packet-up
    host:         DOMAIN_URL
    path:         XRAY_PATH
    security:     tls
    sni:          DOMAIN_URL
    alpn:         h2
    fingerprint:  TLS_FINGERPRINT (chrome = Chrome 155 в ядре ≥ v26.11.9)
    xPaddingObfsMode: true, tokenish, _dc в Referer, сессия в cookie
    xmux.maxConnections: 4-6

ядро на клиенте тоже должно быть ≥ v26.11.9 (лучше v26.12.22), иначе
останется на Chrome 133 и будет зависать на TLS по той же эвристике.
если chrome всё равно режется, поменяйте `TLS_FINGERPRINT` на `firefox`
одновременно на клиенте и в `xray-ru` и пересоздайте контейнеры.

при желании проверить сгенерированный файл локально:

    xray -test -c angie-ru/configs/client.json

## Проверки

    docker compose --profile ru ps
    docker compose --profile eu ps
    curl -I https://DOMAIN_URL/
    curl -si https://DOMAIN_URL/<XRAY_PATH>/     # 404 с пустым телом = ответ Xray
    curl -I https://CONFIG_URL/configs/client.json
    curl -I https://XRAY_URL/                    # заглушка с eu (200, index.html)
    docker compose --profile eu logs --tail=50 xray-eu
    docker compose --profile eu logs --tail=50 angie-eu

после изменения `.env` пересоздавайте контейнеры — `env_file` читается только
при создании:

    docker compose --profile ru up -d --force-recreate angie-ru xray-ru
    docker compose --profile eu up -d --force-recreate angie-eu xray-eu

если `<XRAY_PATH>` отдаёт 404 с телом 207 байт (страница Flask), значит запрос
ушёл на сайт мимо `location`. посмотреть, что реально подставилось:

    docker exec angie-ru grep -nE 'server_name|location' /etc/angie/angie.conf

проверка выхода warp из сети eu:

    curl --socks5-hostname warp-eu:1080 https://cloudflare.com/cdn-cgi/trace

в ответе должно быть `warp=on`. у части пулов cloudflare google ошибочно
определяет страну как рф/иран — выбранный exit ip закрепить нельзя, поэтому при
`BardErrorInfo [1060]` или `region not supported` сначала смотрите trace и
переподключайте `warp-eu`, а не правьте xray.

## Память и логи

сервера по 500 мб, поэтому:

- `worker_processes 1` в angie, `gunicorn -w 1` в бекенде сайта-заглушки;
- postgres: `shared_buffers=32MB`, `work_mem=4MB`, `max_connections=20`, лимит 256M;
- буферы xhttp снижены до `500000-1000000` и `20`;
- логи docker ограничены: `max-size` 5m/50m, `max-file` 5;
- порты xray наружу не публикуются, только внутренняя сеть (eu: 443 принимает
  через `angie-eu`, ru: 3000 только внутри compose).

`.env`, `angie-*/acme/*`, `angie-ru/configs/*` и `warp-eu/*` в `.gitignore`.
