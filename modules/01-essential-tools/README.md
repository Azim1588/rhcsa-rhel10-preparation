# Module 01 — Understand and Use Essential Tools

![Platform](https://img.shields.io/badge/Platform-RHEL%2010-red)
![Module](https://img.shields.io/badge/Module-01-blue)
![Status](https://img.shields.io/badge/Status-In%20Progress-blue)
![Mastery](https://img.shields.io/badge/Mastery-L2%20Partial-orange)

## 1. Overview

This module develops the foundational Linux knowledge and command-line skills required for system administration on Red Hat Enterprise Linux 10.

The module starts with Linux architecture and command execution before progressing to filesystem operations, text processing, permissions, secure remote access, and local documentation.

These skills provide the foundation for subsequent RHCSA modules, including shell scripting, storage management, networking, system services, and security.

## 2. Learning Objectives

By the end of this module, I should be able to:

- Explain Linux architecture and core operating system components.
- Understand how the shell interprets and executes commands.
- Navigate the Linux filesystem independently.
- Create, copy, move, search, compare and remove files and directories.
- Understand standard input, output and error streams.
- Use input/output redirection and pipelines.
- Process text using command-line utilities and regular expressions.
- Create and manage hard links and symbolic links.
- Configure standard Linux ownership and permissions.
- Archive and compress files.
- Access remote systems using SSH.
- Securely transfer files between systems.
- Locate and interpret local Linux documentation.
- Diagnose and resolve common command-line failures.

## 3. Prerequisites

| Requirement | Status |
|---|---|
| RHEL 10 virtual machine | Available |
| VMware Workstation environment | Available |
| Bash shell | Available |
| Standard user account | Available |
| Administrative access through sudo | Available |
| Git repository | Initialized |
| Remote GitHub repository | Configured |

The primary training system is `servera.lab.example.com`.

A second virtual machine will be introduced when required for remote system and storage exercises. Remote-access exercises may also use the Windows host where appropriate.

See the [Lab Environment](../../docs/lab-environment.md) for additional information.

## 4. Learning Methodology

Each lesson follows a structured learning framework:

1. Definition of the concept.
2. Purpose and problem being solved.
3. Internal mechanisms and architecture.
4. Command syntax and configuration.
5. Guided practical implementation.
6. Implementation verification.
7. Troubleshooting.
8. Independent practice.
9. Real-world application.

The objective is to develop technical understanding rather than memorize commands without context.

## 5. Module Roadmap

| Lesson | Topic | Status | Mastery |
|---|---|---|---|
| 01.1 | Introduction to Linux and System Administration | Complete | L2 |
| 01.2.1 | Kernel, Shell and Terminal | Complete | L2 |
| 01.2.2 | Linux Filesystem Hierarchy | Complete | L2 |
| 01.2.3 | Command Structure and Execution | Verification Pending | L2 |
| 01.2.4 | Absolute and Relative Paths | Complete — Self-Reported | L2 |
| 01.2.5 | File and Directory Management | Complete | L2 |
| 01.2.6 | Standard Input, Output and Error | Next | L0 |
| 01.2.7 | Redirection and Pipes | Pending | L0 |
| 01.2.8 | Text Processing and Regular Expressions | Pending | L0 |
| 01.2.9 | Inodes, Hard Links and Symbolic Links | Pending | L0 |
| 01.2.10 | Ownership and Permissions | Pending | L0 |
| 01.2.11 | Archiving and Compression | Pending | L0 |
| 01.2.12 | SSH and Secure File Transfer | Pending | L0 |
| 01.2.13 | Local Documentation | Pending | L0 |

## 6. Current Progress

| Metric | Result |
|---|---|
| Total lessons | 14 |
| Lessons studied and documented | 6 |
| Remaining lessons | 8 |
| Lesson coverage | 42.9% |
| Current mastery | L2 (Partial) |
| Target mastery | L4 |
| Independent assessment | Pending |
| Troubleshooting assessment | Pending |
| Final assessment | Pending |

Lesson coverage does not represent independent mastery or examination readiness.

## 7. Module Documentation

| Document | Description | Status |
|---|---|---|
| [Concepts](concepts.md) | Technical concepts, command syntax and underlying mechanisms | In Progress |
| [Guided Labs](guided-labs.md) | Guided practical implementation and verification | In Progress |
| [Independent Labs](independent-labs.md) | Independent practical exercises | Pending |
| [Troubleshooting](troubleshooting.md) | Diagnostic procedures and failure scenarios | In Progress |
| [Assessment](assessment.md) | Conceptual and practical assessments | Pending |
| [Practical Evidence](images/) | Screenshots and implementation evidence | Deferred |

## 8. Technical Skills Covered

### Linux Fundamentals

- Operating system architecture.
- Kernel space and user space.
- Linux processes and system resources.
- System administration responsibilities.

### Shell and Command Execution

- Bash shell and terminal interaction.
- Built-in and external commands.
- Environment variables and PATH.
- Command options and arguments.
- Quoting, escaping and shell expansion.
- Command substitution.
- Exit statuses and conditional execution.

### Filesystem Navigation

- Linux filesystem hierarchy.
- Virtual filesystems and mount points.
- Absolute and relative paths.
- Logical and physical path resolution.

### File and Directory Management

- File and directory creation.
- Recursive directory operations.
- File copying, moving and removal.
- Interactive overwrite protection.
- File metadata and timestamps.
- Inode inspection.
- Filesystem searching.
- File content comparison.

## 9. Commands Practiced

| Category | Commands |
|---|---|
| System inspection | `uname`, `hostnamectl`, `whoami`, `id`, `lscpu`, `free`, `ps` |
| Shell inspection | `type`, `command`, `alias`, `unalias`, `printenv`, `echo`, `printf` |
| Navigation | `pwd`, `cd`, `ls`, `realpath`, `readlink`, `basename`, `dirname` |
| Filesystem inspection | `lsblk`, `df`, `findmnt` |
| File management | `touch`, `mkdir`, `cp`, `mv`, `rm`, `rmdir` |
| File inspection | `cat`, `head`, `stat`, `file` |
| Searching | `find` |
| Comparison | `diff`, `cmp` |
| Documentation | `man`, `help`, `--help` |

This list will expand as additional lessons are completed.

## 10. Latest Practical Checkpoint

**Lesson:** 01.2.5 — File and Directory Management.

| Guided Exercise | Result |
|---|---|
| Directory structure creation | Passed |
| File creation and timestamps | Passed |
| File and directory copying | Passed |
| File movement and renaming | Passed |
| Interactive overwrite protection | Passed |
| Safe file and directory removal | Passed |
| File metadata and type inspection | Passed |
| Filesystem searching | Passed |
| File comparison | Passed |

**Result:** 9 of 9 guided exercises passed.

**Mastery:** L2.

The guided implementation was verified using terminal output. Independent implementation and formal troubleshooting assessments remain pending.

## 11. Outstanding Verification

- [ ] Complete remaining verification exercises for Lesson 01.2.3.
- [ ] Verify Lesson 01.2.4 terminal output.
- [ ] Complete independent exercises for studied lessons.
- [ ] Complete formal troubleshooting scenarios.
- [ ] Collect practical screenshots.

## 12. Assessment Criteria

| Assessment | Target |
|---|---|
| Conceptual understanding | At least 85% |
| Independent practical implementation | At least 90% |
| Troubleshooting | At least 80% |
| Required configuration persistence | 100%, where applicable |
| Technical mastery | L4 |

These are internal learning targets.

## 13. Module Completion Checklist

- [ ] Complete all 14 lessons.
- [ ] Complete all guided labs.
- [ ] Complete outstanding verification exercises.
- [ ] Complete independent practical exercises.
- [ ] Complete troubleshooting assessments.
- [ ] Complete conceptual assessment.
- [ ] Complete final practical assessment.
- [ ] Collect practical evidence.
- [ ] Resolve identified knowledge gaps.
- [ ] Finalize module documentation.
- [ ] Achieve target mastery.
- [ ] Commit and push final module documentation.
- [ ] Review and merge the completed module into main.

## 14. Version Control

**Active branch:** `study/01-essential-tools`

### Completed Learning Checkpoints

| Commit | Description |
|---|---|
| `c778290` | Linux fundamentals, command execution and filesystem hierarchy |
| `5b0fc52` | Command structure, path navigation and file management |

New lessons are documented progressively.

Existing cumulative learning documents must be preserved when adding new lesson sections.

The module will remain on its study branch until learning activities and assessments are completed.

## 15. Next Lesson

**Lesson 01.2.6 — Standard Input, Output and Error**

The next lesson introduces:

- Process input and output streams.
- Standard input (stdin).
- Standard output (stdout).
- Standard error (stderr).
- File descriptors 0, 1 and 2.
- Terminal connections to process streams.
- Separation of normal output and diagnostic messages.

These concepts establish the foundation for input/output redirection, pipelines, shell scripting, and application logging.

## 16. References

- [Project Overview](../../README.md)
- [Study Plan](../../docs/study-plan.md)
- [Exam Objectives](../../docs/exam-objectives.md)
- [Progress Tracker](../../docs/progress-tracker.md)
- [Troubleshooting Log](../../docs/troubleshooting-log.md)

## Module Status

**In Progress — 42.9% lesson coverage.**

**Current mastery:** L2 (Partial).

**Next milestone:** Complete the remaining essential tools lessons and begin independent implementation assessments.