```
FROM alpine:3.22

RUN apk update \
    && apk add --no-cache nginx nginx-mod-http-geoip2 \
    && rm -rf /var/cache/apk/*

ENTRYPOINT ["nginx", "-g", "daemon off;"]
```