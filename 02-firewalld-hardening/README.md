# Case Study 02 — Firewall Management with `firewalld`

## Scenario
Harden edge Linux servers running **both RHEL and Ubuntu** using `firewalld`: inspect zones, manage runtime vs. permanent rules, remove unauthorized exceptions, prevent conflicts with `ufw` on Ubuntu, and enforce a persistent web-tier baseline.

## Target Web-Tier Baseline (Final Challenge)
- **Allowed Services:** `ssh`, `http`, `https`
- **Allowed Ports:** `8080/tcp`
- **Persistence:** Survives `--reload` and full reboot

## Environment
- RHEL Node: RHEL/Rocky 9

---

## Parts & My Executed Solutions

### Part 1 — Inspect `firewalld` Daemon State
Check package installation, inspect it's status using systemctl, and start/enable if inactive.
```bash
rpm -q firewalld

systemctl status firewalld
```

**Output:**

```
firewalld-1.3.4-21.el9.noarch

● firewalld.service - firewalld - dynamic firewall daemon
     Loaded: loaded (/usr/lib/systemd/system/firewalld.service; en>
     Active: active (running) since Sat 2026-12-26 21:12:33 EET; 4>
     ...
```
### Part 2 — Audit Firewall Trust Zones
List available zones, identify the active zone bound to the default interface, and inspect its runtime config.
```bash
firewall-cmd --get-zones

firewall-cmd --get-active-zones

firewall-cmd --zone=public --list-all

```
**Output:**
```text

block dmz drop external home internal nm-shared omar public trusted work

public
  interfaces: ens160

public (active)
  target: default
  icmp-block-inversion: no
  interfaces: ens160
  sources: 
  services: cockpit dhcpv6-client ssh
  ports: 
  protocols: 
  ...
  
```

### Part 3 — Runtime Service Rule Injection (`http`)
Allow `http` at runtime only and verify it appears in the active zone rules.
```bash
firewall-cmd --zone=public --add-service=http

firewall-cmd --zone=public --list-services
```

**Output:**
```
success

cockpit dhcpv6-client http ssh
```

### Part 4 — Runtime Port Rule Injection (`8080/tcp`)
Allow 8080/tcp at runtime and verify.
```bash
firewall-cmd --zone=public --add-port=8080/tcp

firewall-cmd --zone=public --list-all
```

**Output:**
```
success 

public (active)
  target: default
  icmp-block-inversion: no
  interfaces: ens160
  sources: 
  services: cockpit dhcpv6-client http ssh
  ports: 8080/tcp
  ...
  
```

### Part 5 — Ingress Rule Revocation
Remove `http` from the live runtime config and verify it is gone.
```bash
firewall-cmd --zone=public --remove-service=http

firewall-cmd --list-services
```
**Output:**
```
success

cockpit dhcpv6-client ssh

```

### Part 6 — Persistent Policy Configuration (`https`)
Add `https` **permanently**, reload `firewalld`, and verify persistence.
```bash
firewall-cmd --permanent --zone=public --add-service=https

firewall-cmd --reload

firewall-cmd --list-services
```
**Output:**
```
success

success

cockpit dhcpv6-client https ssh
```

### Part 7 — RHEL Administration Practice
Repeat the zone check, service/port rules, permanent application, and reload on RHEL.
```bash
firewall-cmd --get-zones

firewall-cmd --list-all
```

### Part 8 — Ubuntu Administration Practice
Install `firewalld` via `apt`, **disable `ufw`** to prevent conflicting firewall rules, start/enable `firewalld`, and test rules + persistence.
```bash
# Reference commands (lab executed on RHEL/Rocky 9):
sudo ufw disable
sudo apt update && sudo apt install -y firewalld
sudo systemctl enable --now firewalld
```

### Final Challenge — Complete Web Tier Perimeter Hardening
Apply permanent rules for `ssh`, `http`, `https`, and `8080/tcp`, reload, and verify the active baseline.
```bash
firewall-cmd --permanent --add-service=http --add-service=https 

firewall-cmd --permanent --add-port=8080/tcp

firewall-cmd --reload

firewall-cmd --list-all

```
**Final Audit Output:**
```text
success

success

success  

public (active)
  target: default
  icmp-block-inversion: no
  interfaces: ens160
  sources: 
  services: cockpit dhcpv6-client http https ssh
  ports: 8080/tcp
  ...
  
```

---

## Key Takeaways (In My Own Words)
- **What happens to runtime-only rules when you reload or reboot?** Runtime, any services added using runtime are removed after reload or reboot, while adding services using permanent makes them permanent and relaod or reboot doesn't affect added services.
