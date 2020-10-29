# twemcache
> 配置
```
[supervisord]
logfile=/home/work/log/supervisord.log
pidfile=/home/work/supervisord.pid

[inet_http_server]
port=:2701

[supervisorctl]
serverurl=http://localhost:2701

[rpcinterface:supervisor]
supervisor.rpcinterface_factory = supervisor.rpcinterface:make_main_rpcinterface

[program:twemcache]
priority=500
startsecs=2
autostart=true
autorestart=true
command=/home/work/bin/twemcache -v 1 -p 2700 -o /home/work/log/twemcache.log -t 4 -m 850 -w -1 --klog-file /home/work/log/klog.log -y 1000000 -M 4
```
> agent stop
```
INFO: [2020-10-28 20:29:42] [logid:4001950620] [hook:stop] Check environment variables
INFO: [2020-10-28 20:29:42] [logid:4001950620] [hook:stop] Stop supervisord
INFO: [2020-10-28 20:30:52] [logid:4009022930] [hook:start] Check environment variables
INFO: [2020-10-28 20:30:52] [logid:4009022930] [hook:start] Start supervisord
```
> supervisor
```
# 启动
2018-03-30 13:02:36,287 INFO RPC interface 'supervisor' initialized
2018-03-30 13:02:36,287 CRIT Server 'inet_http_server' running without any HTTP authentication checking
2018-03-30 13:02:36,287 INFO daemonizing the supervisord process
2018-03-30 13:02:36,289 INFO supervisord started with pid 1983
2018-03-30 13:02:37,290 INFO spawned: 'twemcache' with pid 1996
2018-03-30 13:02:39,292 INFO success: twemcache entered RUNNING state, process has stayed up for > than 2 seconds (startsecs)

# 停止 supervisor 进程
2020-10-28 20:29:42,751 INFO waiting for twemcache to die
2020-10-28 20:29:42,770 INFO stopped: twemcache (terminated by SIGTERM)

# 启动 supervisor 进程
2020-10-28 20:30:53,159 INFO RPC interface 'supervisor' initialized
2020-10-28 20:30:53,159 CRIT Server 'inet_http_server' running without any HTTP authentication checking
2020-10-28 20:30:53,160 INFO daemonizing the supervisord process
2020-10-28 20:30:53,161 INFO supervisord started with pid 158921
2020-10-28 20:30:54,163 INFO spawned: 'twemcache' with pid 158931
2020-10-28 20:30:56,166 INFO success: twemcache entered RUNNING state, process has stayed up for > than 2 seconds (startsecs)
```
> 手动 kill 守护的进程
```
# kill -15
2020-10-29 23:09:08,288 INFO exited: twemcache (terminated by SIGTERM; not expected)
2020-10-29 23:09:09,290 INFO spawned: 'twemcache' with pid 164547
2020-10-29 23:09:11,292 INFO success: twemcache entered RUNNING state, process has stayed up for > than 2 seconds (startsecs)
# kill -9
2020-10-29 23:09:52,366 INFO exited: twemcache (terminated by SIGKILL; not expected)
2020-10-29 23:09:53,369 INFO spawned: 'twemcache' with pid 164625
2020-10-29 23:09:55,371 INFO success: twemcache entered RUNNING state, process has stayed up for > than 2 seconds (startsecs)
# kill
2020-10-29 23:10:27,016 INFO exited: twemcache (terminated by SIGTERM; not expected)
2020-10-29 23:10:28,018 INFO spawned: 'twemcache' with pid 164703
2020-10-29 23:10:30,020 INFO success: twemcache entered RUNNING state, process has stayed up for > than 2 seconds (startsecs)
```