# RHCSA EX200 — Lab Environment

## 1. Overview

This document describes the virtual infrastructure used for the RHCSA EX200 15-day preparation plan.

The environment provides a controlled and repeatable platform for learning Linux system administration, implementing configurations, troubleshooting failures, and completing performance-based assessments.

## 2. Infrastructure

| Component | Technology |
|---|---|
| Host operating system | Windows |
| Hypervisor | VMware Workstation Pro 25H2 |
| Guest operating system | RHEL 10 |
| Primary server | Server A |
| Secondary server | Server B — Planned |
| Version control | Git and GitHub |
| Documentation | Markdown and VS Code |

## 3. Lab Architecture

```text
Windows Host
│
├── VMware Workstation Pro
│   ├── Server A
│   │   ├── RHEL 10
│   │   ├── Operating system disk
│   │   └── Additional practice storage
│   │
│   └── Server B (Planned)
│       ├── RHEL 10
│       └── Remote services and storage
│
└── RHCSA Preparation Repository
```

## 4. Server A Configuration

Server A is the primary virtual machine used for practical Linux administration exercises.

| Parameter | Configuration |
|---|---|
| Virtual machine | RHCSA-ServerA |
| Operating system | RHEL 10 |
| Hostname | servera.lab.example.com |
| CPU | 2 vCPU |
| Memory | 4 GB |
| Operating system disk | 40 GB |
| Additional storage | 3 × 5 GB |
| Installation type | Minimal |
| SELinux | Enforcing |
| Firewall | Firewalld |
| Status | Installed |

## 5. Server B Configuration

Server B will be introduced before the remote storage and networking exercises.

| Parameter | Planned Configuration |
|---|---|
| Virtual machine | RHCSA-ServerB |
| Operating system | RHEL 10 |
| Hostname | serverb.lab.example.com |
| CPU | 2 vCPU |
| Memory | 2 GB |
| Operating system disk | 30 GB |
| Additional storage | 5 GB |
| Status | Planned |

Server B will support:

- NFS services
- Autofs exercises
- Remote administration
- SSH authentication
- Secure file transfers
- Network connectivity testing
- Firewall verification

## 6. Networking

The lab uses VMware virtual networking to support internet connectivity and communication between virtual machines.

| Network | Purpose |
|---|---|
| NAT | Internet access and software repositories |
| Host-only | Internal lab communication |

Static IP addresses and persistent network configurations will be implemented during the networking exercises.

### Verification Commands

```bash
nmcli device status
ip -br addr
ip route
hostnamectl
getent hosts redhat.com
```

## 7. Storage Architecture

Additional virtual disks provide a safe environment for practicing storage administration without modifying the operating system disk.

| Storage | Purpose |
|---|---|
| Operating system disk | RHEL installation |
| Practice disk 01 | GPT partitioning and file systems |
| Practice disk 02 | LVM configuration |
| Practice disk 03 | Storage expansion and swap |

### Verification Commands

```bash
lsblk
lsblk -f
blkid
df -h
```

Actual Linux device names must be verified before performing storage operations.

## 8. Software Repositories

The environment requires access to RHEL software repositories for package installation and software management exercises.

Required repositories:

- BaseOS
- AppStream

The RHEL DVD installation ISO may also be used for offline repository exercises.

### Verification Commands

```bash
sudo subscription-manager status
sudo dnf repolist
```

## 9. Security Baseline

The environment maintains standard Linux security controls.

| Component | Baseline |
|---|---|
| SELinux | Enforcing |
| Firewalld | Active and enabled |
| Privileged access | sudo or root |
| SSH | Configured during training |

### Verification Commands

```bash
getenforce
sestatus
systemctl is-active firewalld
systemctl is-enabled firewalld
```

## 10. Snapshot Strategy

VMware snapshots provide recovery points for practical exercises and troubleshooting.

| Snapshot | Purpose |
|---|---|
| 00-clean-baseline | Initial working environment |
| 01-pre-storage | Before storage exercises |
| 02-pre-networking | Before networking exercises |
| 03-pre-security | Before security exercises |
| 04-pre-mock-exam | Clean assessment environment |

Snapshots will be created as needed throughout the preparation period.

Snapshots are recovery points and are not substitutes for independent backups.

## 11. Baseline Verification Checklist

- [ ] RHEL 10 version verified.
- [ ] CPU and memory verified.
- [ ] Hostname configured.
- [ ] Additional storage devices attached.
- [ ] Network connectivity verified.
- [ ] DNS resolution verified.
- [ ] Software repositories verified.
- [ ] SELinux enforcing mode verified.
- [ ] Firewalld active and enabled.
- [ ] Baseline snapshot created.

## 12. Lab Safety Rules

- Verify storage device names before partitioning or formatting.
- Perform destructive exercises only on designated practice disks.
- Create snapshots before high-risk exercises.
- Do not store passwords or private SSH keys in Git.
- Verify persistent configurations before rebooting.
- Maintain access to the VMware console during networking and recovery exercises.
- Document configuration changes and troubleshooting procedures.

## 13. Lab Evidence

Screenshots and verification evidence are stored in:

```text
docs/images/lab-environment/
```

| Evidence | Filename |
|---|---|
| VMware hardware configuration | 01-vm-hardware.png |
| RHEL version | 02-rhel-version.png |
| Storage devices | 03-storage-devices.png |
| Network configuration | 04-network-configuration.png |
| Software repositories | 05-software-repositories.png |
| Security baseline | 06-security-baseline.png |
| VMware baseline snapshot | 07-baseline-snapshot.png |

## 14. Environment Status

Server A has been installed for the initial training modules.

Server B will be deployed before Day 6 to support remote storage and networking exercises.

The environment will be expanded as required by the preparation roadmap.