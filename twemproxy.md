# twemproxy 例子
> 版本
```
线上:3.0a12
当前:3.3.2
```

> 配置
```
[supervisord]
logfile=/home/work/log/supervisord.log
pidfile=/home/work/supervisord.pid

[inet_http_server]
port=:3202

[supervisorctl]
serverurl=http://localhost:3202

[ctlplugin:quick]
supervisor.ctl_factory = supervisor_quick:make_quick_controllerplugin

[rpcinterface:supervisor]
supervisor.rpcinterface_factory = supervisor.rpcinterface:make_main_rpcinterface

[program:nutcracker]
priority=500
startsecs=2
autostart=true
autorestart=true
command=/home/work/bin/nutcracker -v 4 -s 3201 -o /home/work/log/nutcracker.log -m 16384 -c /home/work/conf/nutcracker.yml

[eventlistener:nutcracker_stats]
priority=800
startretries=5
autostart=true
autorestart=true
command=/home/work/bin/nutcracker_stats.py 3201 forum-btx jx
events=TICK_5
stderr_logfile=/home/work/log/nutcracker.stats.log
```

> 日志
```
# start
2020-10-25 22:48:00,381 INFO spawned: 'nutcracker' with pid 21248
2020-10-25 22:48:00,383 INFO spawned: 'nutcracker_stats' with pid 21251
2020-10-25 22:48:01,421 INFO success: nutcracker_stats entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
2020-10-25 22:48:02,434 INFO success: nutcracker entered RUNNING state, process has stayed up for > than 2 seconds (startsecs)

# stop
2020-10-25 22:55:13,102 INFO stopped: nutcracker_stats (terminated by SIGTERM)
2020-10-25 22:55:13,103 INFO stopped: nutcracker (terminated by SIGTERM)

# start
2020-10-25 22:55:26,404 INFO spawned: 'nutcracker' with pid 9488
2020-10-25 22:55:26,406 INFO spawned: 'nutcracker_stats' with pid 9489
2020-10-25 22:55:27,443 INFO success: nutcracker_stats entered RUNNING state, process has stayed up for > than 1 seconds (startsecs)
2020-10-25 22:55:28,445 INFO success: nutcracker entered RUNNING state, process has stayed up for > than 2 seconds (startsecs)
```
> 操作
```
# 启动 supervisor
supervisord -c /home/work/conf/supervisord.conf

# 查询状态，以及操作需要守护的进程
supervisorctl -c /home/work/conf/supervisord.conf status
supervisorctl -c /home/work/conf/supervisord.conf start nutcracker
```