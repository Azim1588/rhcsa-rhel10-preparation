# RHCSA EX200 — Troubleshooting Log

## 1. Overview

This document records technical problems encountered during RHCSA preparation, including diagnostic procedures, root causes, corrective actions, and verification results.

The objective is to develop a systematic approach to Linux troubleshooting rather than relying on trial and error.

## 2. Troubleshooting Framework

Every technical problem follows the following troubleshooting process:

1. Identify the problem.
2. Determine the expected behavior.
3. Collect diagnostic information.
4. Develop a hypothesis.
5. Test the hypothesis.
6. Identify the root cause.
7. Implement the corrective action.
8. Verify the solution.
9. Validate persistence where applicable.
10. Document lessons learned.

## 3. Incident Register

| ID | Date | Domain | Problem | Root Cause | Status |
|---|---|---|---|---|---|
| INC-001 | — | — | — | — | Pending |

## 4. Incident Documentation Template

Copy this template for each troubleshooting incident.

### INC-XXX — Incident Title

**Date:**

**Training day:**

**Exam domain:**

**Environment:** Server A / Server B

**Severity:** Low / Medium / High / Critical

**Status:** Open / Investigating / Resolved

#### Problem Description

Describe the technical problem and its impact.

#### Expected Behavior

Describe how the system should behave.

#### Actual Behavior

Describe the observed behavior, including error messages.

#### Diagnostic Commands

Record the commands used to investigate the problem.

#### Diagnostic Observations

Document relevant command output, logs, and observations.

#### Hypothesis

Describe the suspected cause of the problem.

#### Root Cause

Identify the underlying technical reason for the failure.

#### Corrective Action

Document the commands and configuration changes used to resolve the problem.

#### Verification

Record how the solution was tested.

- [ ] Expected behavior restored.
- [ ] Configuration verified.
- [ ] Related services operational.
- [ ] Persistence verified where applicable.

#### Lessons Learned

Explain what was learned from the incident.

#### Prevention

Describe how similar problems can be prevented.

---

## 5. Diagnostic Command Reference

### General System Diagnostics

```bash
hostnamectl
uptime
free -h
top
ps aux
systemctl --failed
journalctl -p err -b
```

### Service Diagnostics

```bash
systemctl status SERVICE
systemctl is-active SERVICE
systemctl is-enabled SERVICE
journalctl -u SERVICE -b
```

### Storage Diagnostics

```bash
lsblk -f
blkid
df -h
findmnt
findmnt --verify
pvs
vgs
lvs
swapon --show
```

### Network Diagnostics

```bash
ip -br addr
ip route
nmcli device status
nmcli connection show
ss -tulnp
getent hosts HOSTNAME
ping -c 4 IP_ADDRESS
```

### Security Diagnostics

```bash
getenforce
sestatus
ls -Z
ps -eZ
sudo ausearch -m AVC -ts recent
sudo firewall-cmd --list-all
```

### Software Management Diagnostics

```bash
dnf repolist
dnf history
rpm -qa
flatpak remotes
flatpak list
```

### User and Permission Diagnostics

```bash
id USERNAME
getent passwd USERNAME
getent group GROUPNAME
ls -ld DIRECTORY
namei -l PATH
sudo -l
```

## 6. Troubleshooting Categories

| Category | Common Problems |
|---|---|
| Essential tools | Incorrect command syntax and permissions |
| Software management | Repository and dependency failures |
| Shell scripting | Syntax errors and incorrect script logic |
| Running systems | Process failures and boot problems |
| Local storage | Partition and LVM configuration failures |
| File systems | Mount failures and incorrect fstab entries |
| System deployment | Failed services and scheduled tasks |
| Networking | Connectivity and name resolution failures |
| Users and groups | Authentication and authorization failures |
| Security | SELinux denials and firewall restrictions |

## 7. Recurring Knowledge Gaps

| ID | Knowledge Gap | Related Incident | Required Practice | Status |
|---|---|---|---|---|
| — | — | — | — | — |

## 8. Troubleshooting Principles

- Collect evidence before modifying configurations.
- Understand error messages before applying solutions.
- Change one variable at a time.
- Identify root causes rather than treating symptoms.
- Use local system documentation.
- Avoid disabling security controls as a troubleshooting shortcut.
- Verify configurations before rebooting.
- Maintain access to the VMware console.
- Document successful and unsuccessful diagnostic approaches.

## 9. Incident Statistics

| Metric | Count |
|---|---|
| Total incidents | 0 |
| Resolved incidents | 0 |
| Open incidents | 0 |
| Recurring incidents | 0 |

## 10. Current Status

No troubleshooting incidents have been recorded for the new training environment.