Here are simple **log analysis scripts** you can use in Python for Linux/DevOps practice.

## 1. Print only ERROR lines

```python
log_file = "app.log"

with open(log_file, "r") as f:
    for line in f:
        if "ERROR" in line:
            print(line.strip())
```

Use this when you only want failed events.

---

## 2. Count ERROR, WARNING, INFO

```python
counts = {
    "ERROR": 0,
    "WARNING": 0,
    "INFO": 0
}

with open("app.log", "r") as f:
    for line in f:
        for level in counts:
            if level in line:
                counts[level] += 1

print(counts)
```

Example output:

```python
{'ERROR': 5, 'WARNING': 8, 'INFO': 21}
```

---

## 3. Count failed login attempts

```python
failed_count = 0

with open("auth.log", "r") as f:
    for line in f:
        if "Failed password" in line:
            failed_count += 1

print("Failed login attempts:", failed_count)
```

Very common for Linux auth log analysis.

---

## 4. Extract IP addresses from failed SSH logins

```python
import re

ips = []

with open("auth.log", "r") as f:
    for line in f:
        if "Failed password" in line:
            match = re.search(r"from (\d+\.\d+\.\d+\.\d+)", line)
            if match:
                ips.append(match.group(1))

print(ips)
```

---

## 5. Count top IPs

```python
import re

ip_counts = {}

with open("access.log", "r") as f:
    for line in f:
        match = re.search(r"^(\d+\.\d+\.\d+\.\d+)", line)
        if match:
            ip = match.group(1)
            ip_counts[ip] = ip_counts.get(ip, 0) + 1

for ip, count in sorted(ip_counts.items(), key=lambda x: x[1], reverse=True):
    print(ip, count)
```

Useful for finding most active clients.

---

## 6. Find HTTP 404 errors

Assume nginx/apache style access log.

```python
count_404 = 0

with open("access.log", "r") as f:
    for line in f:
        parts = line.split()
        if len(parts) > 8 and parts[8] == "404":
            count_404 += 1

print("Total 404 errors:", count_404)
```

---

## 7. Find HTTP 5xx server errors

```python
error_lines = []

with open("access.log", "r") as f:
    for line in f:
        parts = line.split()
        if len(parts) > 8:
            status = parts[8]
            if status.startswith("5"):
                error_lines.append(line.strip())

for line in error_lines:
    print(line)
```

Good for backend failure analysis.

---

## 8. Count requests per status code

```python
status_counts = {}

with open("access.log", "r") as f:
    for line in f:
        parts = line.split()
        if len(parts) > 8:
            status = parts[8]
            status_counts[status] = status_counts.get(status, 0) + 1

print(status_counts)
```

Example output:

```python
{'200': 1200, '404': 45, '500': 7}
```

---

## 9. Search logs by keyword

```python
keyword = "timeout"

with open("app.log", "r") as f:
    for line in f:
        if keyword.lower() in line.lower():
            print(line.strip())
```

Useful for words like:

* timeout
* refused
* exception
* denied

---

## 10. Save only error lines to another file

```python
with open("app.log", "r") as infile, open("errors_only.log", "w") as outfile:
    for line in infile:
        if "ERROR" in line:
            outfile.write(line)
```

---

## 11. Count log entries by date

Suppose log starts like:

```text
2026-04-05 10:00:01 ERROR DB failed
```

```python
date_counts = {}

with open("app.log", "r") as f:
    for line in f:
        parts = line.split()
        if parts:
            date = parts[0]
            date_counts[date] = date_counts.get(date, 0) + 1

print(date_counts)
```

---

## 12. Detect repeated errors

```python
error_counts = {}

with open("app.log", "r") as f:
    for line in f:
        if "ERROR" in line:
            msg = line.strip()
            error_counts[msg] = error_counts.get(msg, 0) + 1

for msg, count in sorted(error_counts.items(), key=lambda x: x[1], reverse=True):
    print(count, msg)
```

This helps identify the most frequent issue.

---

## 13. Basic real-time log monitor

```python
import time

log_file = "app.log"

with open(log_file, "r") as f:
    f.seek(0, 2)  # move to end of file

    while True:
        line = f.readline()
        if not line:
            time.sleep(1)
            continue

        if "ERROR" in line:
            print("ALERT:", line.strip())
```

This behaves a bit like `tail -f`.

---

## 14. Parse JSON logs

If logs are JSON like:

```json
{"level":"ERROR","message":"DB failed","service":"auth"}
```

```python
import json

with open("app.json.log", "r") as f:
    for line in f:
        data = json.loads(line)
        if data.get("level") == "ERROR":
            print(data.get("message"))
```

---

## 15. Alert if error count crosses threshold

```python
error_count = 0

with open("app.log", "r") as f:
    for line in f:
        if "ERROR" in line:
            error_count += 1

if error_count > 10:
    print("ALERT: Too many errors")
else:
    print("Error count normal")
```

---

## Small sample log

If `app.log` looks like this:

```text
2026-04-05 10:00:01 INFO App started
2026-04-05 10:00:05 ERROR Database connection failed
2026-04-05 10:00:10 WARNING Slow query
2026-04-05 10:00:15 ERROR Timeout while calling API
```

Then the above scripts will work nicely for practice.

## Most useful beginner scripts

Start with these:

* print only errors
* count INFO/WARNING/ERROR
* count status codes
* top IPs
* failed login attempts
* repeated errors
* threshold alert

