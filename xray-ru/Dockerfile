FROM alpine:latest

ARG GEOIP_URL=https://github.com/XTLS/Xray-rules-dat/releases/latest/download/geoip-lite.dat.gz
ARG GEOSITE_URL=https://github.com/XTLS/Xray-rules-dat/releases/latest/download/geosite.dat.gz

RUN apk add --no-cache gettext tzdata ca-certificates

COPY --from=ghcr.io/xtls/xray-core:latest /usr/local/bin/xray /usr/local/bin/xray

ENV XRAY_LOCATION_ASSET=/usr/local/share/xray

RUN mkdir -p "$XRAY_LOCATION_ASSET" && \
    wget -qO /tmp/geoip.dat.gz "$GEOIP_URL" && \
    gzip -dc /tmp/geoip.dat.gz > "$XRAY_LOCATION_ASSET/geoip.dat" && \
    wget -qO /tmp/geosite.dat.gz "$GEOSITE_URL" && \
    gzip -dc /tmp/geosite.dat.gz > "$XRAY_LOCATION_ASSET/geosite.dat" && \
    rm -f /tmp/geoip.dat.gz /tmp/geosite.dat.gz

ENTRYPOINT ["/bin/sh", "-c", "envsubst < /etc/xray/config.template.json | xray run -config stdin:"]
