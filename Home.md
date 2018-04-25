CLI commands:

```
varnishlog -g request -q "RespStatus >= 500 or BerespStatus >= 500"
varnishncsa -a -w /var/log/varnish/access.log -D -P /var/run/varnishncsa.pid
varnishlog -a -w /var/log/varnish/varnish50x.log -q "RespStatus >= 500 or BerespStatus >= 500"
```