# 管理

supervisor 的配置文件，有一个配置项 inet_http_server，它可以实现在 WEB 界面上访问并管理 supervisortd 的各个进程。
# config
> supervisord.conf
```
[inet_http_server]
port=4401
```

# 关闭外部访问
(1) 修改配置
```
[inet_http_server]
port=localhost:4401
```
(2) 重启 supervisord
```
supervisorctl reload
or
supervisorctl -c /home/work/conf/supervisord.conf reload
```