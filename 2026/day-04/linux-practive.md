# Day For To Become An DevOps Engineer
1. Process Command ![notes](./Images/process-linux.jpeg)

## Two Log Commands
1. Diffrence Between journalctl and systemctl
=> systemctl status <unit> shows current state, PID, memory, and just a brief snippet of recent logs. journalctl gives you full, filterable log history across boots, times, and priority levels.

2. Tail Command => tail -n 50 app.txt
This Will Read the last 50 lines in my txt file.

## Inspect systemd Services
1. i Used Command => sudo systemctl status nginx.
Result:
ubuntu@ip-172-31-40-253:~$ sudo systemctl status nginx
● nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled; preset: enab>
     Active: active (running) since Wed 2026-12-16 07:29:18 UTC; 48min ago
 Invocation: 4b6909e156e14a688ddc20cd2415f402
       Docs: man:nginx(8)
    Process: 611 ExecStartPre=/usr/sbin/nginx -t -q -g daemon on; master_process >
    Process: 657 ExecStart=/usr/sbin/nginx -g daemon on; master_process on; (code>
   Main PID: 677 (nginx)
      Tasks: 3 (limit: 627)
     Memory: 4.6M (peak: 5.1M)
        CPU: 39ms
     CGroup: /system.slice/nginx.service
             ├─677 "nginx: master process /usr/sbin/nginx -g daemon on; master_pr>
             ├─680 "nginx: worker process"
             └─682 "nginx: worker process"

Dec 16 07:29:17 ip-172-31-40-253 systemd[1]: Starting nginx.service - A high perf>
Dec 16 07:29:18 ip-172-31-40-253 systemd[1]: Started nginx.service - A high perfo> 

2. Command => sudo systemctl status docker.
Result:
● docker.service - Docker Application Container Engine
     Loaded: loaded (/usr/lib/systemd/system/docker.service; enabled; preset: ena>
     Active: active (running) since Wed 2026-12-16 07:29:20 UTC; 53min ago
 Invocation: aa4c9a8e84114cb293ad5aab480432e1
TriggeredBy: ● docker.socket
       Docs: https://docs.docker.com
   Main PID: 916 (dockerd)
      Tasks: 9
     Memory: 92.2M (peak: 92.9M)
        CPU: 695ms
     CGroup: /system.slice/docker.service
             └─916 /usr/bin/dockerd -H fd:// --containerd=/run/containerd/contain>

Dec 16 07:29:20 ip-172-31-40-253 dockerd[916]: time="2026-12-16T07:29:20.39330260>
Dec 16 07:29:20 ip-172-31-40-253 dockerd[916]: time="2026-12-16T07:29:20.43246215>
Dec 16 07:29:20 ip-172-31-40-253 dockerd[916]: time="2026-12-16T07:29:20.43773358>
Dec 16 07:29:20 ip-172-31-40-253 dockerd[916]: time="2026-12-16T07:29:20.78643722>
Dec 16 07:29:20 ip-172-31-40-253 dockerd[916]: time="2026-12-16T07:29:20.80594826>
Dec 16 07:29:20 ip-172-31-40-253 dockerd[916]: time="2026-12-16T07:29:20.80706492>
Dec 16 07:29:20 ip-172-31-40-253 dockerd[916]: time="2026-12-16T07:29:20.85137234>
Dec 16 07:29:20 ip-172-31-40-253 dockerd[916]: time="2026-12-16T07:29:20.86258656>
Dec 16 07:29:20 ip-172-31-40-253 systemd[1]: Started docker.service - Docker Appl>
Dec 16 07:29:20 ip-172-31-40-253 dockerd[916]: time="2026-12-16T07:29:20.86272010>

3. command => sudo systemctl stop nginx
Result:
○ nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled; preset: enab>
     Active: inactive (dead) since Wed 2026-12-16 08:24:02 UTC; 27s ago
   Duration: 54min 43.687s
 Invocation: 4b6909e156e14a688ddc20cd2415f402
       Docs: man:nginx(8)
    Process: 611 ExecStartPre=/usr/sbin/nginx -t -q -g daemon on; master_process >
    Process: 657 ExecStart=/usr/sbin/nginx -g daemon on; master_process on; (code>
    Process: 1956 ExecStop=/sbin/start-stop-daemon --quiet --stop --retry QUIT/5 >
   Main PID: 677 (code=exited, status=0/SUCCESS)
   Mem peak: 6.6M
        CPU: 106ms

Dec 16 07:29:17 ip-172-31-40-253 systemd[1]: Starting nginx.service - A high perf>
Dec 16 07:29:18 ip-172-31-40-253 systemd[1]: Started nginx.service - A high perfo>
Dec 16 08:24:01 ip-172-31-40-253 systemd[1]: Stopping nginx.service - A high perf>
Dec 16 08:24:02 ip-172-31-40-253 systemd[1]: nginx.service: Deactivated successfu>
Dec 16 08:24:02 ip-172-31-40-253 systemd[1]: Stopped nginx.service - A high perfo

 
