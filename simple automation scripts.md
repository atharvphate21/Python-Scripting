Simple automation scripts 
commonly used scripts

* checking disk or memory
* backing up files
* parsing logs
* monitoring services
* running commands on schedule
* sending alerts
* cleaning temp files

## 1. Disk usage check in Python

```python
import shutil

total, used, free = shutil.disk_usage("/")

print(f"Total: {total // (1024**3)} GB")
print(f"Used: {used // (1024**3)} GB")
print(f"Free: {free // (1024**3)} GB")
```

This checks disk space.

---

## 2. Memory check in Linux shell

```bash
#!/bin/bash
free -h
```

Save as `memory_check.sh`, then run:

```bash
chmod +x memory_check.sh
./memory_check.sh
```

---

## 3. Check if a service is running

### Shell

```bash
#!/bin/bash

service_name="nginx"

if systemctl is-active --quiet "$service_name"; then
    echo "$service_name is running"
else
    echo "$service_name is not running"
fi
```

---

## 4. Restart service automatically if stopped

```bash
#!/bin/bash

service_name="nginx"

if ! systemctl is-active --quiet "$service_name"; then
    echo "$(date): $service_name is down, restarting..." >> service_monitor.log
    sudo systemctl restart "$service_name"
fi
```

---

## 5. Log error finder in Python

```python
log_file = "app.log"

with open(log_file, "r") as f:
    for line in f:
        if "ERROR" in line:
            print(line.strip())
```

This prints only error lines.

---

## 6. Count failed login attempts from a log

```python
count = 0

with open("auth.log", "r") as f:
    for line in f:
        if "Failed password" in line:
            count += 1

print("Failed login attempts:", count)
```

---

## 7. Backup a file with timestamp

### Python

```python
import shutil
from datetime import datetime

source = "data.txt"
timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
destination = f"data_backup_{timestamp}.txt"

shutil.copy(source, destination)
print("Backup created:", destination)
```

---

## 8. Run a Linux command from Python

```python
import subprocess

result = subprocess.run(["df", "-h"], capture_output=True, text=True)
print(result.stdout)
```

---

## 9. Delete old temp files

### Shell

```bash
#!/bin/bash
find /tmp -type f -mtime +7 -delete
echo "Old temp files deleted"
```

This deletes files older than 7 days from `/tmp`.

---

## 10. Ping a server

### Python

```python
import subprocess

host = "google.com"
result = subprocess.run(["ping", "-c", "2", host], capture_output=True, text=True)

if result.returncode == 0:
    print(f"{host} is reachable")
else:
    print(f"{host} is not reachable")
```

---

## 11. Read a config file and print values

Suppose `config.txt`:

```txt
HOST=localhost
PORT=8080
DEBUG=true
```

Python:

```python
config = {}

with open("config.txt", "r") as f:
    for line in f:
        line = line.strip()
        if not line:
            continue
        key, value = line.split("=", 1)
        config[key] = value

print(config)
print("Host:", config["HOST"])
```

---

## 12. Monitor CPU usage in shell

```bash
#!/bin/bash
top -bn1 | grep "Cpu(s)"
```

---

## 13. Check if file exists

### Python

```python
import os

filename = "data.txt"

if os.path.exists(filename):
    print("File exists")
else:
    print("File not found")
```

---

## 14. Simple directory cleanup script

```python
import os

folder = "test_folder"

for file in os.listdir(folder):
    path = os.path.join(folder, file)
    if os.path.isfile(path):
        os.remove(path)
        print("Deleted:", path)
```

---

## 15. Email or alert style logic example

```python
disk_usage_percent = 92

if disk_usage_percent > 90:
    print("ALERT: Disk usage is above 90%")
else:
    print("Disk usage is normal")
```

In real automation, this could send Slack, email, or SMS.

---

## Why these are useful

These scripts help reduce manual work in:

* server monitoring
* DevOps tasks
* system admin work
* file management
* log analysis

---

## Interview-style answer

Simple automation scripts are small scripts written in shell or Python to automate repetitive operational tasks such as checking system health, parsing logs, monitoring services, backing up files, or running cleanup jobs. They improve efficiency, reduce manual effort, and help in day-to-day DevOps and Linux administration tasks.

## Good beginner automation ideas

* disk usage monitor
* memory usage checker
* service status checker
* log parser
* backup script
* file cleanup script
* ping health check
* config reader