# Day 04 – Becoming a DevOps Engineer

## 1. Process Commands

![Process Linux](./Images/process-linux.jpeg)
![Process Linux](./Images/process-linux-2.jpeg)

### top Command
``` text top - display Linux processes
     The  top  program provides a dynamic real-time view of a running system.  It can display system summary information as well as a list of processes or threads currently being managed by the Linux kernel.
     The types of system summary information shown and the types, order and size of information displayed for processes are all user  configurable  and  that  configuration  can  be  made  persistent  across
     restarts.
```
**Command:**

```bash
top
```
**Result:**

```text
top - 09:06:32 up  1:37,  3 users,  load average: 0.03, 0.01, 0.00
Tasks: 123 total,   1 running, 122 sleeping,   0 stopped,   0 zombie
%Cpu(s):  0.0 us,  0.2 sy,  0.0 ni, 99.8 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st
MiB Mem :    908.6 total,     97.6 free,    355.2 used,    567.1 buff/cache
MiB Swap:      0.0 total,      0.0 free,      0.0 used.    553.4 avail Mem

    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
    702 root      20   0 1793240  46580  32320 S   0.3   5.0   0:06.44 containerd
      1 root      20   0   25120  15856  10996 S   0.0   1.7   0:01.56 systemd
      2 root      20   0       0      0      0 S   0.0   0.0   0:00.00 kthreadd
      3 root      20   0       0      0      0 S   0.0   0.0   0:00.00 pool_workqueue_release
      4 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 kworker/R-rcu_gp
      5 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 kworker/R-sync_wq
      6 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 kworker/R-kvfree_rcu_reclaim
      7 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 kworker/R-slub_flushwq
      8 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 kworker/R-netns
     10 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 kworker/0:0H-kblockd
     13 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 kworker/R-mm_percpu_wq
     14 root      20   0       0      0      0 S   0.0   0.0   0:00.00 ksoftirqd/0
     15 root      20   0       0      0      0 I   0.0   0.0   0:00.10 rcu_sched
     16 root      20   0       0      0      0 S   0.0   0.0   0:00.00 rcu_exp_par_gp_kthread_worker/0
     17 root      20   0       0      0      0 S   0.0   0.0   0:00.00 rcu_exp_gp_kthread_worker
     18 root      rt   0       0      0      0 S   0.0   0.0   0:00.02 migration/0
     19 root      20   0       0      0      0 S   0.0   0.0   0:00.00 kprobe-optimizer
     20 root     -51   0       0      0      0 S   0.0   0.0   0:00.00 idle_inject/0
     21 root      20   0       0      0      0 S   0.0   0.0   0:00.00 cpuhp/0
     22 root      20   0       0      0      0 S   0.0   0.0   0:00.00 cpuhp/1
     23 root     -51   0       0      0      0 S   0.0   0.0   0:00.00 idle_inject/1
     24 root      rt   0       0      0      0 S   0.0   0.0   0:00.01 migration/1
     25 root      20   0       0      0      0 S   0.0   0.0   0:00.00 ksoftirqd/1
     27 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 kworker/1:0H-kblockd
     28 root      20   0       0      0      0 S   0.0   0.0   0:00.00 kdevtmpfs
     29 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 kworker/R-inet_frag_wq
     30 root      20   0       0      0      0 I   0.0   0.0   0:00.00 rcu_tasks_kthread
     31 root      20   0       0      0      0 I   0.0   0.0   0:00.00 rcu_tasks_rude_kthread
     32 root      20   0       0      0      0 S   0.0   0.0   0:00.00 kauditd
     33 root       0 -20       0      0      0 S   0.0   0.0   0:00.34 pr/ttyS0
     34 root      20   0       0      0      0 S   0.0   0.0   0:00.00 khungtaskd
     36 root      20   0       0      0      0 S   0.0   0.0   0:00.00 oom_reaper
     39 root      20   0       0      0      0 S   0.0   0.0   0:00.42 kcompactd0
     40 root      25   5       0      0      0 S   0.0   0.0   0:00.00 ksmd
     41 root      39  19       0      0      0 S   0.0   0.0   0:00.00 khugepaged
     42 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 kworker/R-kblockd
     43 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 kworker/R-blkcg_punt_bio
     44 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 kworker/R-kintegrityd
     45 root     -51   0       0      0      0 S   0.0   0.0   0:00.00 irq/9-acpi
     47 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 kworker/R-tpm_dev_wq
     48 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 kworker/R-ata_sff
     49 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 kworker/R-md_bitmap
     50 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 kworker/R-md_llbitmap_io
     51 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 kworker/R-md_llbitmap_unplug
     52 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 kworker/R-edac-poller
     53 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 kworker/R-devfreq_wq
     54 root     -51   0       0      0      0 S   0.0   0.0   0:00.00 watchdogd
     55 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 kworker/R-quota_events_unbound
     56 root      20   0       0      0      0 S   0.0   0.0   0:00.05 kswapd0
     57 root      20   0       0      0      0 S   0.0   0.0   0:00.00 ecryptfs-kthread
     58 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 kworker/R-kthrotld

```
## 2. Two Log Commands

### 1. Difference Between `journalctl` and `systemctl`

- **systemctl status:** Shows the current state of a service, PID, memory usage, and a brief snippet of recent logs.
- **journalctl:** Provides complete, filterable log history across system boots, time ranges, and priority levels.

### 2. Tail Command

```bash
tail -n 50 app.txt
```

**Explanation:** This command displays the last 50 lines of the `app.txt` file.

## 3. Inspect systemd Services

### 1. Check Nginx Service Status

**Command:**

```bash
sudo systemctl status nginx
```

**Result:**

```text
● nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled; preset: enabled)
     Active: active (running)
   Main PID: 677 (nginx)
      Tasks: 3
     Memory: 4.6M
        CPU: 39ms

Dec 16 07:29:17 systemd[1]: Starting nginx.service
Dec 16 07:29:18 systemd[1]: Started nginx.service
```

**Observation:** The Nginx service is active and running successfully.

### 2. Check Docker Service Status

**Command:**

```bash
sudo systemctl status docker
```

**Result:**

```text
● docker.service - Docker Application Container Engine
     Loaded: loaded (/usr/lib/systemd/system/docker.service; enabled; preset: enabled)
     Active: active (running)
 TriggeredBy: ● docker.socket
      Main PID: 916 (dockerd)
         Tasks: 9
        Memory: 92.2M
           CPU: 695ms

Dec 16 07:29:20 systemd[1]: Started docker.service
```

**Observation:** The Docker service is active and running successfully.

### 3. Stop Nginx Service

**Command:**

```bash
sudo systemctl stop nginx
```

**Result:**

```text
○ nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled; preset: enabled)
     Active: inactive (dead)
      Main PID: 677 (code=exited, status=0/SUCCESS)
```

**Observation:** The Nginx service has been stopped successfully. Its current status is `inactive (dead)`.

---

## Key Learnings

- Understood the difference between `journalctl` and `systemctl`.
- Learned how to read the last 50 lines of a file using `tail`.
- Practiced checking Nginx and Docker service statuses.
- Learned how to stop a Linux service using `systemctl`.

**Day 04 completed! 🚀**