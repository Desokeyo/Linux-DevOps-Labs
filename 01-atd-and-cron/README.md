# Case Study 01 — Task Automation with `atd` and `cron`

## Scenario
Automate maintenance tasks on a Linux server using:
- **One-time jobs** (`at` / `atd`)
- **Recurring jobs** (`cron` / `crontab`)
- **Queue inspection, verification, and cleanup**

## Environment
- OS / Distro: `Rocky Linux 9`
- Kernel / VM Setup: `VM workstation`

---

## Tasks & My Executed Solutions

### Task 1 — Inspect `atd` Daemon State
Check if `at` is installed, inspect `atd` via `systemctl`, and start/enable it if inactive.
```bash

rpm -q at
systemctl status atd

# Optional if inactive/disabled:
# systemctl enable --now atd

```
**Output / Verification:**
```text

at-3.1.23-13.el9.x86_64

 atd.service - Deferred execution scheduler
     Loaded: loaded (/usr/lib/systemd/system/atd.service; enabled; preset: enabled)
     Active: active (running) since Sat 2026-12-26 21:12:34 EET; 11min ago
    ...
    
```


### Task 2 — Schedule a One-Time Task (`at`)
Schedule a job **2 minutes from now** (non-interactively / via pipe) that writes system info to `/tmp/at-test.txt`.
```bash
echo "date >> /tmp/at-test.txt" | at now + 2 minutes
```
**Output / Verification:**
```text
warning: commands will be executed using /bin/sh
job 1 at Sat Dec 26 21:38:00 2026
```

### Task 3 — Audit and Verify One-Time Jobs
List pending jobs (`atq`), note the Job ID, wait 2 minutes, and verify `/tmp/at-test.txt`.
```bash
cat /tmp/at-test.txt
```
**Output:**
```text
Sat Dec 26 09:37:00 PM EET 2026
```

### Task 4 — Manage and Cancel Queued Jobs
Schedule a job 5 minutes out, capture its Job ID, cancel it before execution, and verify it is removed.
```bash
echo "date >> /tmp/at-test.txt" | at now + 5 min

atq

atrm 8

atq
```

**Output:**
```
warning: commands will be executed using /bin/sh
job 8 at Sat Dec 26 22:01:00 2026

8	Sat Dec 26 22:01:00 2026 a root

```

### Task 5 — Inspect `cron` Daemon State
Check the status of `cron` (Ubuntu/Debian) or `crond` (RHEL/CentOS/Rocky) and ensure it is running.
```bash
systemctl status crond
```

**Output:**
```
● crond.service - Command Scheduler
     Loaded: loaded (/usr/lib/systemd/system/crond.service; enable>
     Active: active (running) since Sat 2026-12-26 21:12:34 EET; 4>
...

```

### Task 6 — Configure Minute-Interval Recurring Task
Run every minute (`* * * * *`) and append the current `date` to `/tmp/cron-test.txt`.
```text

crontab -e

* * * * * date >> /tmp/cron-test.txt

```

### Task 7 — Audit Recurring Job Output
Wait 2–3 minutes and verify new timestamps appear every minute in `/tmp/cron-test.txt`.

```bash
cat /tmp/cron-test.txt
```

**Output:**
```
Sat Dec 26 10:12:01 PM EET 2026
Sat Dec 26 10:13:02 PM EET 2026
Sat Dec 26 10:14:01 PM EET 2026
```

### Task 8 — Configure Off-Peak Daily Schedule
Run daily at **02:00 AM** (`0 2 * * *`) and append a status message to `/tmp/daily-task.txt`.
```text

crontab -e

0 2 * * * echo "Daily maintenance OK - $(date)" >> /tmp/daily-task.txt

```

### Task 9 — Crontab Lifecycle Management & Cleanup
List active jobs, remove the test entries from Tasks 6 & 8, and confirm the crontab is clean.
```bash
crontab -l

crontab -e

crontab -l
```
**Output:**
```
* * * * * date >> /tmp/cron-test.txt
0 2 * * * echo "Daily maintenance OK - $(date)" >> /tmp/daily-task.txt
#After checking the crontab it should be empty
```

---

## Key Takeaways (In My Own Words)
- `at` vs `cron`: At is a one-time scheduled task, while Cron: a recurring scheduled task that repeats itself automatically on a schedule.
  
- `>` vs `>>` in cron jobs: (>) means to overwrite as it erases everything then writes the new output, while (>>) append means it keeps existing content or data and add the new output without affecting existing data.  
- Why cron jobs sometimes "silently fail": as cron has no terminal window to check for errors or inform you, if and error exist nothing shows on your terminal, only by inspecting you would know if there are any errors.
