# RHCSA EX200 — Exam Objectives and Coverage Checklist

## 1. Overview

This document tracks the technical competencies required for the RHCSA EX200 examination based on Red Hat Enterprise Linux 10.

The checklist is organized around the official exam domains and maps them to the 15-day preparation roadmap.

- Exam: EX200
- Certification: RHCSA
- Platform: RHEL 10
- Format: Performance-based
- Objectives reviewed: November 29, 2026

## 2. Objective Coverage Matrix

| ID | Domain | Study Days | Priority | Status |
|---|---|---|---|---|
| 01 | Essential tools | 01 | High | Pending |
| 02 | Software management | 03, 10 | Medium | Pending |
| 03 | Shell scripting | 02, 13 | Critical | Pending |
| 04 | Running systems | 07, 11 | High | Pending |
| 05 | Local storage | 04, 05, 06 | Critical | Pending |
| 06 | File systems | 05, 06, 08 | Critical | Pending |
| 07 | System deployment | 03, 10, 11 | High | Pending |
| 08 | Networking | 07, 08 | Critical | Pending |
| 09 | Users and groups | 08 | Maintenance | Pending |
| 10 | Security | 08, 09 | Critical | Pending |

## 3. Essential Tools

**Module:** 01-essential-tools

### Competency Checklist

- [ ] Interactive shell usage and command syntax
- [ ] Streams, redirection and pipelines
- [ ] Text filtering and regular expressions
- [ ] Remote shell access
- [ ] User switching and multi-user sessions
- [ ] Archive creation and extraction
- [ ] Text file editing
- [ ] File and directory operations
- [ ] Symbolic and hard links
- [ ] Standard Unix permissions
- [ ] Offline documentation usage

### Tools and References

- Bash
- vim
- grep
- find
- tar
- gzip
- bzip2
- chmod
- chown
- ln
- ssh
- su
- man
- info
- /usr/share/doc

### Mastery Target

L4 — Independent implementation and troubleshooting.

---

## 4. Software Management

**Module:** 02-software-management

### Competency Checklist

- [ ] RPM repository configuration
- [ ] RPM installation and removal
- [ ] Flatpak remote configuration
- [ ] Flatpak installation and removal

### Tools and References

- rpm
- dnf
- flatpak
- subscription-manager
- /etc/yum.repos.d/

### Mastery Target

L3 — Independent implementation.

---

## 5. Shell Scripting

**Module:** 03-shell-scripting

### Competency Checklist

- [ ] Conditional execution
- [ ] Loop-based input and file processing
- [ ] Positional argument handling
- [ ] Command output processing

### Supporting Concepts

- Variables and quoting
- Command substitution
- Exit statuses
- Input validation
- Executable scripts

### Tools and References

- bash
- test
- if
- for
- while
- read
- echo
- exit

### Mastery Target

L4 — Independent scripting and debugging.

---

## 6. Running Systems

**Module:** 04-running-systems

### Competency Checklist

- [ ] Normal startup, shutdown and reboot
- [ ] Manual boot target selection
- [ ] Boot interruption and system recovery
- [ ] CPU and memory usage investigation
- [ ] Process termination
- [ ] Process priority management
- [ ] Performance tuning profiles
- [ ] Log and journal interpretation
- [ ] Persistent journal configuration
- [ ] Network service operation
- [ ] Secure file transfers

### Tools and References

- systemctl
- shutdown
- reboot
- ps
- top
- free
- kill
- nice
- renice
- tuned-adm
- journalctl
- scp
- sftp

### Mastery Target

L4 — Independent system operation and recovery.

---

## 7. Local Storage

**Module:** 05-local-storage

### Competency Checklist

- [ ] GPT partition administration
- [ ] LVM physical volume management
- [ ] Volume group membership
- [ ] Logical volume lifecycle management
- [ ] Persistent mounts using device identifiers
- [ ] Non-destructive storage and swap additions

### Tools and References

- lsblk
- blkid
- fdisk
- parted
- pvcreate
- pvremove
- pvs
- vgcreate
- vgextend
- vgs
- lvcreate
- lvremove
- lvs
- mkswap
- swapon
- /etc/fstab

### Mastery Target

L4 — Independent storage configuration, verification and troubleshooting.

---

## 8. File Systems

**Module:** 06-file-systems

### Competency Checklist

- [ ] VFAT file system administration
- [ ] ext4 file system administration
- [ ] XFS file system administration
- [ ] NFS client mounts
- [ ] Automatic mounting
- [ ] Logical volume expansion
- [ ] Permission failure diagnosis

### Tools and References

- mkfs.vfat
- mkfs.ext4
- mkfs.xfs
- mount
- umount
- findmnt
- df
- lvextend
- xfs_growfs
- resize2fs
- autofs
- /etc/fstab
- /etc/auto.master

### Mastery Target

L4 — Independent file system administration and recovery.

---

## 9. System Deployment and Maintenance

**Module:** 07-system-deployment

### Competency Checklist

- [ ] One-time and recurring task scheduling
- [ ] Systemd timer configuration
- [ ] Service lifecycle and startup configuration
- [ ] Persistent default boot targets
- [ ] Time synchronization clients
- [ ] Package installation and updates from multiple sources
- [ ] Bootloader modification

### Tools and References

- systemctl
- crontab
- at
- atq
- atrm
- chronyc
- chronyd
- dnf
- grubby
- /etc/cron.d/
- /etc/systemd/system/
- /etc/chrony.conf

### Mastery Target

L4 — Independent deployment, maintenance and troubleshooting.

---

## 10. Networking

**Module:** 08-networking

### Competency Checklist

- [ ] IPv4 addressing
- [ ] IPv6 addressing
- [ ] Hostname resolution
- [ ] Persistent network service activation
- [ ] Network traffic restrictions

### Supporting Concepts

- Subnets and prefixes
- Default gateways
- Routing tables
- DNS
- Network interfaces
- TCP and UDP ports

### Tools and References

- nmcli
- ip
- ss
- ping
- hostnamectl
- getent
- firewall-cmd
- /etc/hosts
- /etc/resolv.conf

### Mastery Target

L4 — Independent network configuration and troubleshooting.

---

## 11. Users and Groups

**Module:** 09-users-and-groups

### Competency Checklist

- [ ] Local account administration
- [ ] Password and expiration management
- [ ] Group and membership administration
- [ ] Delegated administrative privileges

### Tools and References

- useradd
- usermod
- userdel
- groupadd
- groupmod
- groupdel
- passwd
- chage
- id
- sudo
- visudo
- /etc/passwd
- /etc/shadow
- /etc/group
- /etc/sudoers.d/

### Mastery Target

L3 — Independent implementation.

---

## 12. Security

**Module:** 10-security

### Competency Checklist

- [ ] Firewall administration
- [ ] Default permission management
- [ ] SSH key authentication
- [ ] SELinux mode management
- [ ] File and process security labels
- [ ] Default context restoration
- [ ] SELinux port configuration
- [ ] SELinux Boolean configuration

### Tools and References

- firewall-cmd
- umask
- ssh-keygen
- ssh-copy-id
- getenforce
- setenforce
- sestatus
- semanage
- restorecon
- getsebool
- setsebool
- ausearch
- /etc/selinux/config

### Mastery Target

L4 — Independent security configuration and troubleshooting.

---

## 13. Mastery Levels

| Level | Description |
|---|---|
| L0 | Not assessed |
| L1 | Understand the concept |
| L2 | Implement with guidance |
| L3 | Implement independently |
| L4 | Implement, troubleshoot and verify persistence |

## 14. Definition of Done

Before marking a competency complete:

- [ ] Explain the problem the technology solves.
- [ ] Explain its underlying concepts.
- [ ] Identify its components and configuration files.
- [ ] Complete a guided implementation.
- [ ] Complete an independent exercise.
- [ ] Verify the expected system behavior.
- [ ] Troubleshoot a related failure.
- [ ] Verify persistence where applicable.
- [ ] Document the implementation and assessment results.

## 15. Examination Preparation Rules

- Use RHEL 10 for all practical exercises.
- Complete administrative tasks independently.
- Practice using local system documentation.
- Validate persistent configurations after reboot.
- Perform timed, hands-on assessments.
- Do not use confidential exam questions or exam dumps.

## 16. References

- [Official RHCSA EX200 Exam Objectives](https://www.redhat.com/en/services/training/ex200-red-hat-certified-system-administrator-rhcsa-exam)
- [RHEL 10 Documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10)

The competency checklist is an independently organized study aid based on the published exam objectives. The official Red Hat objectives remain the authoritative reference.