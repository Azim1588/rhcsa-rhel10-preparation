# RHCSA EX200 — RHEL 10 Preparation

![Platform](https://img.shields.io/badge/Platform-RHEL%2010-red)
![Certification](https://img.shields.io/badge/Certification-RHCSA%20EX200-red)
![Shell](https://img.shields.io/badge/Shell-Bash-green)
![Status](https://img.shields.io/badge/Status-In%20Progress-blue)

## Overview

This repository documents my preparation for the Red Hat Certified System Administrator (RHCSA EX200) examination based on Red Hat Enterprise Linux 10.

The project focuses on developing both conceptual understanding and practical Linux system administration skills through structured learning, hands-on labs, troubleshooting exercises, and performance-based assessments.

Beyond certification preparation, this project aims to establish a strong Linux foundation applicable to backend engineering, cloud infrastructure, system administration, and DevOps.

## Learning Objectives

- Understand Linux system architecture and core components.
- Master essential Linux administration tools.
- Develop Bash scripting and automation skills.
- Configure and manage local and remote storage.
- Configure Linux networking and security.
- Deploy and maintain system services.
- Troubleshoot system and configuration failures.
- Perform administrative tasks independently.
- Ensure required system configurations persist after reboot.

## Learning Methodology

Each learning module follows a structured implementation framework:

1. Problem identification.
2. Conceptual understanding.
3. Architecture and components.
4. Guided implementation.
5. Independent practice.
6. Configuration verification.
7. Troubleshooting.
8. Persistence validation where applicable.
9. Assessment and documentation.

The objective is to understand why a technology exists, how it works, and how to implement and troubleshoot it independently.

## Technology Stack

| Technology | Purpose |
|---|---|
| RHEL 10 | Operating system |
| Bash | Shell scripting and automation |
| Systemd | System and service management |
| NetworkManager | Network configuration |
| LVM | Logical storage management |
| XFS, ext4, VFAT | File system management |
| NFS | Remote file system access |
| Autofs | On-demand mounting |
| SELinux | Mandatory access control |
| Firewalld | Network security |
| DNF and RPM | Package management |
| Flatpak | Application management |
| Chrony | Time synchronization |
| VMware Workstation | Virtualized lab environment |
| Git and GitHub | Version control and documentation |

## Study Modules

| Module | Exam Objective | Status |
|---|---|---|
| [01](modules/01-essential-tools/README.md) | Understand and use essential tools | In Progress |
| 02 | Manage software | Not Started |
| 03 | Create simple shell scripts | Not Started |
| 04 | Operate running systems | Not Started |
| 05 | Configure local storage | Not Started |
| 06 | Create and configure file systems | Not Started |
| 07 | Deploy, configure and maintain systems | Not Started |
| 08 | Manage basic networking | Not Started |
| 09 | Manage users and groups | Not Started |
| 10 | Manage security | Not Started |

## 15-Day Preparation Roadmap

| Day | Focus | Status |
|---|---|---|
| 01 | Linux foundations and essential tools | In Progress |
| 02 | Bash shell scripting | Pending |
| 03 | Software management | Pending |
| 04 | Disk partitioning and LVM | Pending |
| 05 | File systems, persistent mounts and swap | Pending |
| 06 | NFS, Autofs and storage integration | Pending |
| 07 | Linux networking | Pending |
| 08 | Users, permissions, SSH and firewall | Pending |
| 09 | SELinux administration | Pending |
| 10 | Systemd, scheduling and maintenance | Pending |
| 11 | System operations, boot and recovery | Pending |
| 12 | Mock examination 01 | Pending |
| 13 | Targeted remediation and integrated labs | Pending |
| 14 | Mock examination 02 | Pending |
| 15 | Final mock examination and readiness assessment | Pending |

## Current Learning Progress

| Metric | Status |
|---|---|
| Current training day | Day 01 |
| Active module | Module 01 — Essential Tools |
| Lessons studied and documented | 6 of 14 |
| Module lesson coverage | 42.9% |
| Current mastery | L2 (Partial) |
| Target mastery | L4 |
| Last lesson studied | 01.2.5 — File and Directory Management |
| Next lesson | 01.2.6 — Standard Input, Output and Error |
| Independent assessment | Pending |
| Examination readiness | Not yet assessed |

Lesson coverage represents progress through the learning material, not examination readiness.

Detailed learning progress, verification requirements, and assessment results are maintained in the [Progress Tracker](docs/progress-tracker.md).

## Project Documentation

- [15-Day Study Plan](docs/study-plan.md)
- [Exam Objectives](docs/exam-objectives.md)
- [Lab Environment](docs/lab-environment.md)
- [Progress Tracker](docs/progress-tracker.md)
- [Troubleshooting Log](docs/troubleshooting-log.md)
- [Module 01 — Essential Tools](modules/01-essential-tools/README.md)

## Repository Structure

```text
rhcsa-rhel10-preparation/
├── README.md
├── .gitignore
├── docs/
│   ├── study-plan.md
│   ├── exam-objectives.md
│   ├── lab-environment.md
│   ├── progress-tracker.md
│   └── troubleshooting-log.md
├── modules/
│   ├── 01-essential-tools/
│   ├── 02-software-management/
│   ├── 03-shell-scripting/
│   ├── 04-running-systems/
│   ├── 05-local-storage/
│   ├── 06-file-systems/
│   ├── 07-system-deployment/
│   ├── 08-networking/
│   ├── 09-users-and-groups/
│   └── 10-security/
├── mock-exams/
│   ├── mock-exam-01/
│   ├── mock-exam-02/
│   └── mock-exam-03/
└── scripts/
```

## Module Documentation Structure

Each module follows a consistent documentation structure:

| Document | Purpose |
|---|---|
| README.md | Module overview and learning roadmap |
| concepts.md | Technical concepts and underlying mechanisms |
| guided-labs.md | Guided practical implementation |
| independent-labs.md | Independent implementation exercises |
| troubleshooting.md | Failure scenarios and diagnostic procedures |
| assessment.md | Knowledge and practical assessments |
| images/ | Practical implementation evidence |

Module documentation is developed progressively as learning activities are completed.

## Mastery Levels

| Level | Description |
|---|---|
| L0 | Not assessed |
| L1 | Can explain the concept |
| L2 | Can implement with guidance |
| L3 | Can implement independently |
| L4 | Can implement, troubleshoot, explain and verify persistence where applicable |

## Mastery Criteria

A technical objective is considered mastered when I can:

- Explain its purpose and underlying concepts.
- Describe how its components interact.
- Implement the required configuration independently.
- Verify the expected behavior.
- Troubleshoot common failures.
- Validate required configuration persistence after reboot.

## Assessment Strategy

The preparation plan includes conceptual assessments, independent practical exercises, troubleshooting assessments, and three timed mock examinations.

| Assessment | Internal Target |
|---|---|
| Conceptual understanding | 85% |
| Independent implementation | 90% |
| Critical domain performance | 80% |
| Required configuration persistence | 100% |
| Mock examination 01 | 75% |
| Mock examination 02 | 85% |
| Final mock examination | 90% |

These targets are internal training benchmarks and do not represent official Red Hat examination scoring criteria.

## Version Control Workflow

The repository uses Git branches to separate active learning from completed module documentation.

- `main`: Completed and reviewed project documentation.
- `study/01-essential-tools`: Active Module 01 learning and implementation.

Learning documentation is committed at meaningful checkpoints. A module is reviewed and assessed before being merged into the main branch.

## References

- [Official RHCSA EX200 Exam Objectives](https://www.redhat.com/en/services/training/ex200-red-hat-certified-system-administrator-rhcsa-exam)
- [RHEL 10 Documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10)
- [Red Hat Developer Resources](https://developers.redhat