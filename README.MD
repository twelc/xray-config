# xray-config

каскад vpn: ru -> eu.

сайт живет отдельно в `hackaton` и разворачивается без vpn.
на ru vps бд и web берутся из `hackaton`, angie и xray — отсюда.

## Структура

    angie-ru/        TLS и сайт на основном домене, vpn-вход, раздача конфигов
    xray-ru/         inbound от клиента, outbound в eu
    angie-eu/        TLS и vpn-вход на домене eu
    xray-eu/         финальная маршрутизация: warp / direct / block

геодата (`geoip.dat`, `geosite.dat`) в папках не хранится — скачивается при билде.
    warp-eu/         локальный socks Cloudflare WARP (1080)
    docker-compose.yml  сервисы разнесены по профилям ru и eu

запуск без `--profile` не поднимает ничего — профиль обязателен.

## Как это работает

    клиент
      | HTTPS, SNI = DOMAIN_URL, секретный путь XRAY_PATH
      v
    RU :443  angie-ru
      +-- /                   -> host.docker.internal:3000   сайт
      +-- /<XRAY_PATH>        -> xray-ru:3000                 vpn
      +-- CONFIG_URL/configs/ -> /var/www/configs/             duckdns, файлы руками
                                     |
                                     | VLESS + TLS + XHTTP, SNI = XRAY_URL
                                     v
    EU :443  angie-eu -> xray-eu:3000
      +-- geoip:ru, геосайт ru        -> block
      +-- youtube, всё остальное     -> direct
      +-- google ai + авторизация    -> warp-eu, при отказе direct

старый `stream { ssl_preread }` убран: провайдер в РФ видит только обычный
https на основной домен сайта, иностранный sni больше не светится в clienthello.

почему так:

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

    DOMAIN_URL   основной домен сайта, он же адрес подключения клиентов
    CONFIG_URL   duckdns-домен с текстовыми конфигами
    XRAY_PATH    секретный путь, обязан совпадать на ru и eu
    CLIENT_ID    uuid клиента, обязан совпадать на ru и eu
    XRAY_URL     домен eu-ноды: сертификат, sni и host в ru -> eu
    XRAY_IP      ip eu-ноды, без порта

`XRAY_PATH` не должен пересекаться с маршрутами сайта (`/system`, `/planet`,
`/get_systems`, `/configs`).

## Развертывание

1. на обеих нодах подготовить `.env`:

       cp .env.example .env

2. ru vps — сначала сайт из `hackaton`:

       cd hackaton && docker compose up -d --build

   `web` слушает `3000:3000`, `angie-ru` заходит на него через
   `host.docker.internal:3000`. затем:

       cd xray-config && docker compose --profile ru up -d --build

3. eu vps:

       docker compose --profile eu up -d --build

4. геодата в репозитории не лежит: `geoip.dat` и `geosite.dat` скачиваются
   при билде из `XTLS/Xray-rules-dat` (geoip-lite + geosite standard) и
   кладутся в `/usr/local/share/xray`. чтобы обновить — пересобрать без кэша:

       docker compose --profile ru build --no-cache xray-ru
       docker compose --profile eu build --no-cache xray-eu

5. проверить конфиги перед проверкой боем:

       docker exec angie-ru   angie -t -c /etc/angie/angie.conf
       docker exec angie-eu   angie -t -c /etc/angie/angie.conf
       docker exec xray-ru    sh -c 'envsubst < /etc/xray/config.template.json > /tmp/config.json && xray -test -c /tmp/config.json'
       docker exec xray-eu    sh -c 'envsubst < /etc/xray/config.template.json > /tmp/config.json && xray -test -c /tmp/config.json'

6. положить клиентский файл в `angie-ru/configs/`. раздаётся по
   `https://CONFIG_URL/configs/<имя файла>`.

## Клиент

    address:  DOMAIN_URL
    port:     443
    uuid:     CLIENT_ID
    network:  xhttp
    host:     DOMAIN_URL
    path:     XRAY_PATH
    security: tls
    sni:      DOMAIN_URL

## Проверки

    docker compose --profile ru ps
    docker compose --profile eu ps
    curl -I https://DOMAIN_URL/
    curl -I https://CONFIG_URL/configs/<файл>
    docker compose --profile eu logs --tail=50 xray-eu

проверка выхода warp из сети eu:

    curl --socks5-hostname warp-eu:1080 https://cloudflare.com/cdn-cgi/trace

в ответе должно быть `warp=on`. у части пулов cloudflare google ошибочно
определяет страну как рф/иран — выбранный exit ip закрепить нельзя, поэтому при
`BardErrorInfo [1060]` или `region not supported` сначала смотрите trace и
переподключайте `warp-eu`, а не правьте xray.

## Память и логи

сервера по 500 мб, поэтому:

- `worker_processes 1` в angie, `gunicorn -w 1` в `hackaton`;
- postgres: `shared_buffers=32MB`, `work_mem=4MB`, `max_connections=20`, лимит 256M;
- буферы xhttp снижены до `500000-1000000` и `20`;
- логи docker ограничены: `max-size` 5m/50m, `max-file` 5;
- порты xray наружу не публикуются, только внутренняя сеть.

`.env`, `angie-*/acme/*`, `angie-ru/configs/*` и `warp-eu/*` в `.gitignore`.
