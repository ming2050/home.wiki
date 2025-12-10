```
****.log {
    daily
    missingok
    rotate 7
    compress
    delaycompress
    notifempty
    sharedscripts
    postrotate
        docker exec nginx sh -c 'nginx -s reopen'
    endscript
}
```