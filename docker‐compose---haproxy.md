### docker-compose.yml
```docker-compose.yml
services:
  web3:
    build: .
    restart: unless-stopped
    networks:
      - webnet
    scale: 2

    volumes:
     - /home/logs

  haproxy:
    image: haproxy:2.9
    container_name: haproxy
    ports:
      - "19999:19999"
    volumes:
      - ./haproxy/haproxy.cfg:/usr/local/etc/haproxy/haproxy.cfg:ro
    restart: unless-stopped
    depends_on:
      - web3
    networks:
      - webnet

networks:
  webnet:
```

### haproxy/haproxy.cfg
```
global
    log stdout format raw local0
    maxconn 4096

defaults
    log global
    mode tcp
    option dontlognull
    timeout connect 5s
    timeout client  1m
    timeout server  1m

resolvers docker
    nameserver dns 127.0.0.11:53
    resolve_retries       3
    timeout resolve      1s
    hold valid           5s

frontend web3_in
    bind *:19999
    log-format "time=%t client=%ci:%cp frontend=%ft backend=%b server=%s server_addr=%si:%sp bytes_out=%B"
    default_backend web3_out

backend web3_out
    balance roundrobin
    option tcp-check
    server-template web3 50 web3:19999 check resolvers docker init-addr none
```

### Dockerfile
```Dockerfile
FROM python:3.13-slim-trixie
WORKDIR /home
COPY web/ .
RUN pip install -r requirements.txt
CMD ["gunicorn", "-c", "gunicorn.conf.py", "app:app"]
```


### web/app.py (python web)
```python
from flask import Flask

app = Flask(__name__)

@app.route('/a')
def aaa():
    return ""
```

### web/gunicorn.conf.py (gunicorn's conf)
```python
import multiprocessing

bind = '0.0.0.0:19999'
workers = multiprocessing.cpu_count() * 2 + 1
threads = 1
timeout = 10
accesslog = '/home/logs/log.log'
errorlog = '/home/logs/error.log'
```

### web/requirements.txt
```
flask
gunicorn
```