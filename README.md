# RHCSA EX200 — RHEL 10 Preparation

![Status](https://img.shields.io/badge/Status-In%20Progress-blue)
![Platform](https://img.shields.io/badge/Platform-RHEL%2010-red)
![Module Progress](https://img.shields.io/badge/Module%2001-57.1%25-orange)
![Mastery](https://img.shields.io/badge/Mastery-L2-yellow)

## 1. Project Overview

This repository documents a structured, hands-on preparation program for the Red Hat Certified System Administrator (RHCSA) EX200 examination using Red Hat Enterprise Linux 10.

The project focuses on developing practical Linux system administration skills through conceptual learning, guided implementation, independent exercises, troubleshooting, documentation and mock examinations.

The objective is not simply to memorize Linux commands but to understand how Linux systems operate and develop the ability to configure, maintain and troubleshoot them independently.

## 2. Project Objectives

- Develop foundational Linux system administration knowledge.
- Understand Linux operating system architecture.
- Develop practical command-line proficiency.
- Configure and manage RHEL 10 systems.
- Develop Bash scripting and automation skills.
- Manage storage devices, logical volumes and file systems.
- Configure networking and system security.
- Troubleshoot operating system and application issues.
- Verify configuration persistence after reboot.
- Prepare for the RHCSA EX200 examination.
- Develop transferable infrastructure, backend engineering and DevOps skills.

## 3. Learning Methodology

Each technical topic follows a structured learning framework.

| Stage | Purpose |
|---|---|
| Definition | Understand what the technology is |
| Purpose | Understand the problem it solves |
| Internal mechanism | Understand how it works |
| Command syntax | Understand configuration and usage |
| Guided implementation | Practice with instructions |
| Verification | Confirm expected behavior |
| Troubleshooting | Diagnose and resolve failures |
| Independent practice | Implement without guidance |
| Real-world application | Connect knowledge to production environments |

### Mastery Levels

| Level | Description |
|---|---|
| L0 | Not assessed |
| L1 | Can explain the concept |
| L2 | Can implement with guidance |
| L3 | Can implement independently |
| L4 | Can implement, troubleshoot, explain and verify persistence where applicable |

The primary objective is to achieve L4 mastery across critical examination domains.

## 4. Lab Environment

The practical training environment uses VMware Workstation and RHEL 10 virtual machines.

| Component | Configuration |
|---|---|
| Host operating system | Windows |
| Virtualization | VMware Workstation |
| Guest operating system | RHEL 10.3 |
| Server A | Configured |
| Server B | Planned |
| Primary shell | Bash |
| Version control | Git and GitHub |
| Documentation editor | Visual Studio Code |

Detailed configuration information is available in [Lab Environment](docs/lab-environment.md).

## 5. Repository Structure

```text
rhcsa-rhel10-preparation/
├── README.md
├── .gitignore
├── docs/
│   ├── exam-objectives.md
│   ├── lab-environment.md
│   ├── progress-tracker.md
│   ├── study-plan.md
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

### Standard Module Structure

```text
module/
├── README.md
├── concepts.md
├── guided-labs.md
├── independent-labs.md
├── troubleshooting.md
├── assessment.md
└── images/
```

## 6. Examination Domain Progress

| Module | Domain | Current Mastery | Target Mastery | Status |
|---|---|---|---|---|
| 01 | Essential Tools | L2 Partial | L4 | In Progress |
| 02 | Software Management | L0 | L3 | Pending |
| 03 | Shell Scripting | L0 | L4 | Pending |
| 04 | Running Systems | L0 | L4 | Pending |
| 05 | Local Storage | L0 | L4 | Pending |
| 06 | File Systems | L0 | L4 | Pending |
| 07 | System Deployment | L0 | L4 | Pending |
| 08 | Networking | L0 | L4 | Pending |
| 09 | Users and Groups | L0 | L3 | Pending |
| 10 | Security | L0 | L4 | Pending |

## 7. Training Roadmap

The preparation program follows a planned 15-day training schedule.

| Day | Training Topic | Status |
|---|---|---|
| 01 | Essential Tools | In Progress |
| 02 | Shell Scripting | Pending |
| 03 | Software Management | Pending |
| 04 | Partitioning and LVM | Pending |
| 05 | File Systems and Swap | Pending |
| 06 | NFS and Autofs | Pending |
| 07 | Networking | Pending |
| 08 | Users, Permissions and Firewall | Pending |
| 09 | SELinux | Pending |
| 10 | Systemd and Maintenance | Pending |
| 11 | System Operations and Recovery | Pending |
| 12 | Mock Examination 01 | Pending |
| 13 | Targeted Remediation | Pending |
| 14 | Mock Examination 02 | Pending |
| 15 | Final Mock Examination | Pending |

See the [Study Plan](docs/study-plan.md) for detailed training activities.

## 8. Current Learning Progress

### Module 01 — Essential Tools

**Module coverage: 57.1%**

```text
███████████░░░░░░░░░ 57.1%
```

| Metric | Current Status |
|---|---|
| Total lessons | 14 |
| Lessons studied | 8 |
| Remaining lessons | 6 |
| Current mastery | L2 Partial |
| Target mastery | L4 |
| Latest guided labs | 9/9 — Self-reported |
| Independent assessment | Pending |
| Formal troubleshooting assessment | Pending |

### Lesson Roadmap

| Lesson | Topic | Status |
|---|---|---|
| 01.1 | Introduction to Linux and System Administration | Complete |
| 01.2.1 | Kernel, Shell, Terminal and Command Execution | Complete |
| 01.2.2 | Linux Filesystem Hierarchy | Complete |
| 01.2.3 | Command Structure and Execution | Verification Pending |
| 01.2.4 | Absolute and Relative Paths | Complete — Self-reported |
| 01.2.5 | File and Directory Management | Complete |
| 01.2.6 | Standard Input, Output and Error | Complete — Final Verification Self-reported |
| 01.2.7 | Redirection and Pipes | Complete — Self-reported |
| 01.2.8 | Text Processing and Regular Expressions | Next |
| 01.2.9 | Inodes, Hard Links and Symbolic Links | Pending |
| 01.2.10 | Ownership and Permissions | Pending |
| 01.2.11 | Archiving and Compression | Pending |
| 01.2.12 | SSH and Secure File Transfers | Pending |
| 01.2.13 | Local Documentation and Help | Pending |

Detailed learning progress is available in the [Progress Tracker](docs/progress-tracker.md).

## 9. Current Technical Skills

### Linux Fundamentals

- Linux kernel and user-space architecture.
- Shell and terminal interaction.
- Command execution and process identification.
- Environment variables and PATH management.
- Command resolution and aliases.
- Exit status interpretation.
- Linux filesystem hierarchy.

### File and Directory Management

- Absolute and relative path navigation.
- File and directory creation.
- File copying, moving and removal.
- File metadata inspection.
- File timestamp interpretation.
- Recursive file searches.
- File comparison.
- Logical and physical path resolution.

### Standard Streams

- Standard input, output and error.
- File descriptors 0, 1 and 2.
- Process file descriptor inspection.
- Terminal-based input.
- File-based standard input.
- Output stream separation.
- Output suppression using `/dev/null`.

### Redirection and Pipelines

- Overwrite and append redirection.
- Standard input redirection.
- Standard error redirection.
- File descriptor duplication.
- Left-to-right redirection execution.
- Single-stage and multistage pipelines.
- Combined output stream processing.
- Simultaneous display and file output using `tee`.
- Individual pipeline status inspection using `PIPESTATUS`.
- Pipeline failure detection using `pipefail`.
- Accidental overwrite prevention using `noclobber`.
- Safe temporary file processing.
- System resource report generation.

### Troubleshooting

- Command resolution failures.
- Incorrect command syntax.
- Invalid file paths.
- File and directory management errors.
- Unexpected standard stream behavior.
- Accidental file truncation.
- Incorrect redirection order.
- Hidden pipeline failures.
- Invalid redirection destinations.
- Overwrite protection errors.

These skills have been studied and practiced through guided implementation. Independent mastery remains subject to assessment.

## 10. Latest Learning Checkpoint

### Lesson 01.2.7 — Redirection and Pipes

**Status:** Guided implementation complete — self-reported.

**Current mastery:** L2 — Provisional.

**Practice environment:**

```text
~/rhcsa-labs/redirection-pipes/
```

### Guided Lab Progress

| Lab | Objective | Status |
|---|---|---|
| A | Prepare practice environment | Complete |
| B | Overwrite and append redirection | Complete |
| C | Standard input redirection | Complete |
| D | Separate and combine output streams | Complete |
| E | Redirection execution order | Complete |
| F | Construct Linux pipelines | Complete |
| G | Display and save output using tee | Complete |
| H | Pipeline failure detection | Complete |
| I | Noclobber protection | Complete |

All nine guided labs were reported complete. Terminal output verification remains pending.

### Documentation Deliverables

| Document | Status |
|---|---|
| Conceptual documentation | Updated |
| Guided lab documentation | Updated |
| Troubleshooting documentation | Updated |
| Progress tracker | Updated |
| Practical screenshots | Deferred |
| Independent assessment | Pending |
| Formal troubleshooting assessment | Pending |

Ten troubleshooting scenarios have been documented for redirection and pipeline failure modes.

### Next Learning Milestone

**Lesson 01.2.8 — Text Processing and Regular Expressions**

Planned topics include:

- Text file inspection.
- Pattern matching using grep.
- Basic and extended regular expressions.
- Text extraction using cut.
- Text transformation using tr.
- Text processing using sed.
- Field-based processing using awk.
- Sorting and duplicate management.
- Log analysis.
- Combining text-processing utilities with pipelines.

## 11. Practical Documentation

| Document | Purpose |
|---|---|
| [Exam Objectives](docs/exam-objectives.md) | Examination objective tracking |
| [Study Plan](docs/study-plan.md) | Structured preparation roadmap |
| [Lab Environment](docs/lab-environment.md) | Virtual machine configuration |
| [Progress Tracker](docs/progress-tracker.md) | Learning and assessment tracking |
| [Troubleshooting Log](docs/troubleshooting-log.md) | Technical issues and resolutions |
| [Essential Tools](modules/01-essential-tools/README.md) | Module 01 learning documentation |

## 12. Assessment Strategy

The preparation program evaluates knowledge and practical implementation through multiple assessment stages.

| Assessment | Internal Target |
|---|---:|
| Conceptual knowledge | 85% |
| Independent implementation | 90% |
| Critical examination domains | 80% |
| Configuration persistence | 100% |
| Mock examination 01 | 75% |
| Mock examination 02 | 85% |
| Final mock examination | 90% |

These targets are internal preparation benchmarks rather than official Red Hat examination scoring criteria.

### Examination Readiness

- [ ] Complete all examination domains.
- [ ] Complete independent practical exercises.
- [ ] Complete formal troubleshooting assessments.
- [ ] Verify configuration persistence where applicable.
- [ ] Complete three mock examinations.
- [ ] Resolve critical knowledge gaps.
- [ ] Complete the final readiness assessment.

**Current examination readiness:** Not yet assessed.

## 13. Version Control Strategy

The repository uses Git branches to separate active training work from completed and reviewed learning modules.

### Branch Structure

| Branch | Purpose |
|---|---|
| `main` | Stable and reviewed documentation |
| `study/01-essential-tools` | Active Essential Tools training |
| Future study branches | Additional training modules |

### Established Git Checkpoints

| Commit | Description |
|---|---|
| `3ebcab3` | Initialize RHCSA preparation repository |
| `c778290` | Document Linux fundamentals, command execution and filesystem hierarchy |
| `5b0fc52` | Document command structure, path navigation and file management |
| `2888705` | Synchronize module progress and initialize Essential Tools overview |

### Next Planned Checkpoint

```text
docs: document redirection and pipelines
```

Active module documentation will be merged into the main branch after the required learning and assessment activities are completed.

## 14. Real-World Applications

The skills developed through this preparation program support practical infrastructure and software engineering responsibilities.

| Area | Application |
|---|---|
| Linux administration | System configuration and maintenance |
| Backend engineering | Application deployment and diagnostics |
| DevOps | Infrastructure automation and CI/CD |
| Cloud engineering | Linux-based cloud workloads |
| Security | Access control and system hardening |
| Monitoring | System and application log analysis |
| Reliability | Failure detection and troubleshooting |
| Automation | Bash scripting and operational workflows |

For example, Linux pipelines can support backend application troubleshooting:

```bash
docker logs expense-api 2>&1 | grep -i error | tee api-errors.log
```

This illustrative workflow combines application logs, filters error messages and generates a diagnostic report.

## 15. Project Status

| Phase | Description | Status |
|---|---|---|
| 00 | Repository and lab preparation | Complete |
| 01 | Technical learning and guided implementation | In Progress |
| 02 | Independent implementation and assessment | Pending |
| 03 | Mock examinations and remediation | Pending |
| 04 | Final examination readiness assessment | Pending |

**Current training day:** Day 01 — Essential Tools.

**Latest lesson:** 01.2.7 — Redirection and Pipes.

**Next lesson:** 01.2.8 — Text Processing and Regular Expressions.

**Current module coverage:** 57.1%.

**Overall preparation status:** In Progress.

## 16. References

- [Red Hat RHCSA EX200 Examination](https://www.redhat.com/en/services/training/ex200-red-hat-certified-system-administrator-rhcsa-exam)
- [Red Hat Enterprise Linux Documentation](https://docs.redhat.com/)
- [GNU Bash Documentation](https://www.gnu.org/software/bash/manual/)
- [GNU Coreutils Documentation](https://www.gnu.org/software/coreutils/manual/)
- [Red Hat Developer Resources](https://developers.redhat.com/)

## Disclaimer

This repository is an independent educational project for Linux system administration and RHCSA examination preparation.

It is not affiliated with or endorsed by Red Hat.

All exercises are designed for legitimate technical learning using controlled lab environments.