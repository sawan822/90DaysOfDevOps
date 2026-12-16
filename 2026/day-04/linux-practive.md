# Day 04 – Becoming a DevOps Engineer

## 1. Process Commands

![Process Linux](./Images/process-linux.jpeg)
![Process Linux](./Images/process-linux-2.jpeg)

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