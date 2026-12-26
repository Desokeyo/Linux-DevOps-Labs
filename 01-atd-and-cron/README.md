# Case Study 01 — Task Automation with `atd` and `cron`

## Scenario
Automate maintenance tasks on a Linux server using:
- **One-time jobs** (`at` / `atd`)
- **Recurring jobs** (`cron` / `crontab`)
- **Queue inspection, verification, and cleanup**

## Environment
- OS / Distro: `TODO (e.g., Ubuntu 24.04 / Rocky Linux 9)`
- Kernel / VM Setup: `TODO`

---

## Tasks & My Executed Solutions

### Task 1 — Inspect `atd` Daemon State
Check if `at` is installed, inspect `atd` via `systemctl`, and start/enable it if inactive.
```bash
# TODO: Paste the exact commands you ran
```
**Output / Verification:**
```text
TODO: Paste your terminal output
```

### Task 2 — Schedule a One-Time Task (`at`)
Schedule a job **2 minutes from now** (non-interactively / via pipe) that writes system info to `/tmp/at-test.txt`.
```bash
# TODO: Paste your command
```

### Task 3 — Audit and Verify One-Time Jobs
List pending jobs (`atq`), note the Job ID, wait 2 minutes, and verify `/tmp/at-test.txt`.
```bash
# TODO: Paste your verification commands
```
**Output:**
```text
TODO: Paste output
```

### Task 4 — Manage and Cancel Queued Jobs
Schedule a job 5 minutes out, capture its Job ID, cancel it before execution, and verify it is removed.
```bash
# TODO: Paste your commands
```

### Task 5 — Inspect `cron` Daemon State
Check the status of `cron` (Ubuntu/Debian) or `crond` (RHEL/CentOS/Rocky) and ensure it is running.
```bash
# TODO: Paste your commands
```

### Task 6 — Configure Minute-Interval Recurring Task
Run every minute (`* * * * *`) and append the current `date` to `/tmp/cron-test.txt`.
```text
# TODO: Paste your crontab entry
```

### Task 7 — Audit Recurring Job Output
Wait 2–3 minutes and verify new timestamps appear every minute in `/tmp/cron-test.txt`.
```bash
# TODO: Paste command + output
```

### Task 8 — Configure Off-Peak Daily Schedule
Run daily at **02:00 AM** (`0 2 * * *`) and append a status message to `/tmp/daily-task.txt`.
```text
# TODO: Paste your crontab entry
```

### Task 9 — Crontab Lifecycle Management & Cleanup
List active jobs, remove the test entries from Tasks 6 & 8, and confirm the crontab is clean.
```bash
# TODO: Paste your commands
```

---

## Key Takeaways (In My Own Words)
- **`at` vs `cron`:** `TODO`
- **`>` vs `>>` in cron jobs:** `TODO`
- **Why cron jobs sometimes "silently fail":** `TODO (hint: minimal PATH / environment!)`
