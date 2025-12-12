## build image of docker (with geoip2)

```dockerfile
FROM alpine:3.22

RUN apk update \
    && apk add --no-cache nginx nginx-mod-http-geoip2 \
    && rm -rf /var/cache/apk/*

ENTRYPOINT ["nginx", "-g", "daemon off;"]
```

## configuration of nginx 
```nginx
user  nginx;
worker_processes  auto;

error_log  /var/log/nginx/error.log notice;
pid        /run/nginx.pid;

load_module /usr/lib/nginx/modules/ngx_http_geoip2_module.so;

events {
    worker_connections  1024;
}


http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;

    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';

    access_log  /var/log/nginx/access.log  main;
    server_tokens   off;
    sendfile        on;
    # tcp_nopush     on;

    keepalive_timeout  65;

    gzip  on;

    geoip2 /etc/nginx/GeoLite2-Country.mmdb {
        $geoip2_data_country_code country iso_code;
    }
    map $geoip2_data_country_code $allowed_contry {
        default no;
        CN yes;
    }
    #if ($allowed_contry = no) {
    #    return 404;
    #}
    include ./vhosts/*.conf;
}
```

```
if ($host != 'xxxx') {
        return 404;
    }
if ($allowed_contry = no) {
        return 404;
    }

```