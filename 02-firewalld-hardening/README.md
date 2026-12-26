# Case Study 02 — Firewall Management with `firewalld`

## Scenario
Harden edge Linux servers running **both RHEL and Ubuntu** using `firewalld`: inspect zones, manage runtime vs. permanent rules, remove unauthorized exceptions, prevent conflicts with `ufw` on Ubuntu, and enforce a persistent web-tier baseline.

## Target Web-Tier Baseline (Final Challenge)
- **Allowed Services:** `ssh`, `http`, `https`
- **Allowed Ports:** `8080/tcp`
- **Persistence:** Survives `--reload` and full reboot

## Environment
- RHEL Node: `TODO (e.g., Rocky Linux 9 / AlmaLinux 9 / RHEL)`
- Ubuntu Node: `TODO (e.g., Ubuntu 22.04 / 24.04)`

---

## Parts & My Executed Solutions

### Part 1 — Inspect `firewalld` Daemon State
Check package installation, inspect `systemctl status firewalld`, and start/enable if inactive.
```bash
# TODO: Paste your commands
```

### Part 2 — Audit Firewall Trust Zones
List available zones, identify the active zone bound to the default interface, and inspect its runtime config.
```bash
# TODO: Paste your commands
```
**Output:**
```text
TODO: Paste output
```

### Part 3 — Runtime Service Rule Injection (`http`)
Allow `http` at runtime only and verify it appears in the active zone rules.
```bash
# TODO: Paste your commands
```

### Part 4 — Runtime Port Rule Injection (`8080/tcp`)
Allow `8080/tcp` at runtime and verify.
```bash
# TODO: Paste your commands
```

### Part 5 — Ingress Rule Revocation
Remove `http` from the live runtime config and verify it is gone.
```bash
# TODO: Paste your commands
```

### Part 6 — Persistent Policy Configuration (`https`)
Add `https` **permanently**, reload `firewalld`, and verify persistence.
```bash
# TODO: Paste your commands
```

### Part 7 — RHEL Administration Practice
Repeat the zone check, service/port rules, permanent application, and reload on RHEL.
```bash
# TODO: Paste RHEL notes/output
```

### Part 8 — Ubuntu Administration Practice
Install `firewalld` via `apt`, **disable `ufw`** to prevent conflicting firewall rules, start/enable `firewalld`, and test rules + persistence.
```bash
# TODO: Paste Ubuntu commands & output
```

### Final Challenge — Complete Web Tier Perimeter Hardening
Apply permanent rules for `ssh`, `http`, `https`, and `8080/tcp`, reload, and verify the active baseline.
```bash
# TODO: Paste final commands + audit output
```
**Final Audit Output:**
```text
TODO: Paste output of your final zone inspection
```

---

## Key Takeaways (In My Own Words)
- **What happens to runtime-only rules when you reload or reboot?** `TODO`
- **Why must `ufw` be disabled before enabling `firewalld` on Ubuntu?** `TODO`
- **Difference between `--add-service=http` and `--add-port=80/tcp`:** `TODO`
- **Azure NTI Tie-In (How does `firewalld` compare to an Azure NSG?):** `TODO`
