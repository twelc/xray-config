FROM   docker.angie.software/angie:latest

ARG XRAY_URL
ENV XRAY_URL=$XRAY_URL

RUN apk add envsubst

# XRAY_PATH в .env может быть записан и со слешем, и без него.
# Для location нужен ровно один ведущий '/' — Xray нормализует путь сам, Angie нет.
CMD ["/bin/sh", "-c", "XRAY_PATH=\"$(printf '%s' \"$XRAY_PATH\" | sed 's#^/*##; s#/*$##')\"; [ -n \"$XRAY_PATH\" ] && XRAY_PATH=\"/$XRAY_PATH\"; export XRAY_PATH; envsubst '$XRAY_URL $XRAY_PATH' < /etc/angie.conf.template > /etc/angie/angie.conf && exec angie -g 'daemon off;'"]
