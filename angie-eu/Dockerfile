FROM   docker.angie.software/angie:latest

ARG XRAY_URL
ENV XRAY_URL=$XRAY_URL

RUN apk add envsubst

CMD ["/bin/sh" , "-c" , "envsubst '$XRAY_URL $XRAY_PATH'  < /etc/angie.conf.template > /etc/angie/angie.conf && exec angie -g 'daemon off;'"]
