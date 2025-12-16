
## install some softwares
```shell
apk add apache2-utils
apk add squid
```

## add users for squid
```shell
htpasswd -c -bm /etc/squid/.users xxxx
```

## edit config's file of squid
```squid
acl allowed_network src x.x.x.x

auth_param basic program /usr/lib/squid/basic_ncsa_auth /etc/squid/.users
auth_param basic children 5
auth_param basic realm Proxy Authentication Required
auth_param basic credentialsttl 2 hours
auth_param basic  casesensitive off
acl auth_users proxy_auth REQUIRED

http_access allow allowed_network auth_users
http_access allow CONNECT allowed_network
http_access deny all

http_port 3128

# Leave coredumps in the first cache dir
coredump_dir /var/cache/squid
```

## some commands of squid
```shell
squid -k reconfigure
rc-service squid start
```