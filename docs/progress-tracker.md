# RHCSA EX200 — Progress Tracker

## 1. Overview

This document tracks learning progress, technical mastery, practical performance, and examination readiness throughout the 15-day RHCSA preparation plan.

Progress is tracked at three levels:

- Examination domain progress.
- Daily training progress.
- Individual lesson progress.

The objective is to develop conceptual understanding, independent implementation skills, troubleshooting capabilities, and examination readiness.

## 2. Mastery Levels

| Level | Description |
|---|---|
| L0 | Not assessed |
| L1 | Can explain the concept |
| L2 | Can implement with guidance |
| L3 | Can implement independently |
| L4 | Can implement, troubleshoot, explain and verify persistence where applicable |

## 3. Exam Domain Progress

| Domain | Priority | Current Level | Target Level | Status |
|---|---|---|---|---|
| Essential tools | High | L2 (Partial) | L4 | In Progress |
| Software management | Medium | L0 | L3 | Pending |
| Shell scripting | Critical | L0 | L4 | Pending |
| Running systems | High | L0 | L4 | Pending |
| Local storage | Critical | L0 | L4 | Pending |
| File systems | Critical | L0 | L4 | Pending |
| System deployment | High | L0 | L4 | Pending |
| Networking | Critical | L0 | L4 | Pending |
| Users and groups | Maintenance | L0 | L3 | Pending |
| Security | Critical | L0 | L4 | Pending |

## 4. Daily Progress

| Day | Topic | Concepts | Practical | Troubleshooting | Status |
|---|---|---|---|---|---|
| 01 | Essential tools | In Progress | In Progress | In Progress | In Progress |
| 02 | Shell scripting | — | — | — | Pending |
| 03 | Software management | — | — | — | Pending |
| 04 | Partitioning and LVM | — | — | — | Pending |
| 05 | File systems and swap | — | — | — | Pending |
| 06 | NFS and Autofs | — | — | — | Pending |
| 07 | Networking | — | — | — | Pending |
| 08 | Users, permissions and firewall | — | — | — | Pending |
| 09 | SELinux | — | — | — | Pending |
| 10 | Systemd and maintenance | — | — | — | Pending |
| 11 | System operations and recovery | — | — | — | Pending |
| 12 | Mock examination 01 | — | — | — | Pending |
| 13 | Targeted remediation | — | — | — | Pending |
| 14 | Mock examination 02 | — | — | — | Pending |
| 15 | Final mock examination | — | — | — | Pending |

### 4.1 Module 01 — Essential Tools

**Target mastery:** L4

**Status:** In Progress

#### Lesson-Level Progress

| Lesson | Topic | Concepts | Guided Labs | Documentation | Mastery |
|---|---|---|---|---|---|
| 01.1 | Introduction to Linux and System Administration | Complete | Complete | Complete | L2 |
| 01.2.1 | Kernel, Shell and Terminal | Complete | Complete | Complete | L2 |
| 01.2.2 | Linux Filesystem Hierarchy | Complete | Complete | Complete | L2 |
| 01.2.3 | Command Structure and Execution | Complete | Verification Pending | Complete | L2 |
| 01.2.4 | Absolute and Relative Paths | Complete | Complete (Self-Reported) | Complete | L2 |
| 01.2.5 | File and Directory Management | Complete | Complete | Complete | L2 |
| 01.2.6 | Standard Input, Output and Error | Complete | Complete (Final Verification Self-Reported) | Pending local confirmation | L2 |
| 01.2.7 | Redirection and Pipes | Complete | Complete (Self-Reported) | Complete | L2 |
| 01.2.8 | Text Processing and Regular Expressions | Pending | Pending | Pending | L0 |
| 01.2.9 | Inodes, Hard Links and Symbolic Links | Pending | Pending | Pending | L0 |
| 01.2.10 | Ownership and Permissions | Pending | Pending | Pending | L0 |
| 01.2.11 | Archiving and Compression | Pending | Pending | Pending | L0 |
| 01.2.12 | SSH and Secure File Transfer | Pending | Pending | Pending | L0 |
| 01.2.13 | Local Documentation | Pending | Pending | Pending | L0 |

#### Module Progress Summary

| Metric | Result |
|---|---|
| Total lessons | 14 |
| Lessons studied | 8 |
| Remaining lessons | 6 |
| Lesson coverage | 57.1% |
| Current mastery | L2 (Partial) |
| Target mastery | L4 |
| Independent assessment | Pending |
| Troubleshooting assessment | Pending |
| Final assessment | Pending |

Lesson coverage measures progress through the learning material. It does not represent examination readiness or independent technical mastery.

#### Concepts Covered

**Linux Fundamentals**

- Linux operating system fundamentals.
- Red Hat Enterprise Linux architecture.
- Linux kernel and user space.
- System administration responsibilities.
- Terminal and Bash shell.

**Command Execution**

- Built-in and external commands.
- Environment variables and PATH.
- Command execution and exit statuses.
- Command options and arguments.
- Shell quoting and escaping.
- Shell expansion and command substitution.
- Conditional command execution.

**Filesystem and Path Navigation**

- Linux filesystem hierarchy.
- Virtual filesystems and mount points.
- Absolute and relative paths.
- Working directory navigation.
- Logical and physical path resolution.

**File and Directory Management**

- Files, directories and filesystem metadata.
- Introduction to inodes and directory entries.
- File creation and timestamp management.
- Directory creation and recursive directory structures.
- File and directory copying.
- Recursive and archive copying.
- File movement and renaming.
- Inode behavior during copying and moving.
- Interactive overwrite protection.
- Safe file and directory removal.
- File types and content identification.
- Access, modification, change and birth timestamps.
- File and directory searching.
- Line-based and byte-based file comparison.

**Standard Streams**

- Standard input, output and error.
- File descriptors 0, 1 and 2 and descriptor inheritance.
- Kernel input/output operations and `/proc` descriptor inspection.
- Terminal echo and interactive input.
- Basic input/output redirection and file truncation.
- `/dev/null` and the independence of stderr and exit status.

#### Practical Skills Practiced

**System Inspection**

- Inspecting operating system information.
- Inspecting hardware and system resources.
- Identifying shell processes.
- Identifying command types.
- Inspecting environment variables.
- Troubleshooting PATH configuration.

**Filesystem Navigation**

- Navigating the Linux filesystem hierarchy.
- Inspecting filesystem types and mount points.
- Navigating using absolute and relative paths.
- Resolving paths using `realpath` and `readlink`.
- Troubleshooting path-related errors.

**Command Execution**

- Executing commands with different options.
- Working with filenames containing spaces.
- Using shell expansion and glob patterns.
- Executing conditional commands.
- Inspecting command documentation.

**File and Directory Operations**

- Creating files using `touch`.
- Creating directory structures using `mkdir`.
- Copying files and directories using `cp`.
- Preserving file attributes using `cp -a`.
- Moving and renaming files using `mv`.
- Preventing unintended overwrites using interactive options.
- Removing files using `rm`.
- Removing empty directories using `rmdir`.
- Safely removing nested directory structures.
- Inspecting file metadata using `stat`.
- Identifying file types using `file`.
- Comparing inode numbers using `ls -i`.
- Searching for files using `find`.
- Executing commands against search results using `find -exec`.
- Comparing file contents using `diff` and `cmp`.
- Verifying file operation results.

**Standard Stream Operations**

- Inspecting descriptors using `ls` and `readlink`.
- Receiving interactive input using `cat` and `read`.
- Producing normal and diagnostic output.
- Separating stdout and stderr into files.
- Reading file input through stdin and counting lines using `wc -l`.
- Suppressing output and checking exit statuses.
- Diagnosing file truncation and input prompt behavior.

#### Previous Guided Lab Results

| Exercise | Result |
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

**Lesson:** 01.2.5 — File and Directory Management.

**Guided lab result:** 9 of 9 exercises passed.

**Mastery:** L2.

Independent implementation and formal troubleshooting assessments remain pending.

#### Guided Lab Results — Lesson 01.2.6

**Lesson:** 01.2.6 — Standard Input, Output and Error.

| Exercise | Result |
|---|---|
| A — File descriptor inspection | Passed |
| B — Interactive input | Passed after correction (self-reported) |
| C — Standard output | Passed |
| D — Standard error | Passed |
| E — Stream separation | Passed |
| F — File-based input | Passed |
| G — Output suppression | Passed |

**Guided lab result:** 7 of 7 complete; six directly verified from terminal output.

**Mastery:** L2.

Final verification was self-reported. Independent implementation and formal troubleshooting assessments remain pending.

#### Latest Guided Lab Results

**Lesson:** 01.2.7 — Redirection and Pipes.

| Exercise | Result |
|---|---|
| A — Prepare the practice environment | Complete (Self-Reported) |
| B — Overwrite and append redirection | Complete (Self-Reported) |
| C — Standard input redirection | Complete (Self-Reported) |
| D — Separate and combine output streams | Complete (Self-Reported) |
| E — Redirection execution order | Complete (Self-Reported) |
| F — Construct Linux pipelines | Complete (Self-Reported) |
| G — Display and save output using tee | Complete (Self-Reported) |
| H — Pipeline failure detection | Complete (Self-Reported) |
| I — Prevent accidental file overwriting | Complete (Self-Reported) |

**Guided lab result:** 9 of 9 reported complete.

**Mastery:** L2 — Provisional.

Lab completion is self-reported. Terminal output verification, independent implementation, and formal troubleshooting assessments remain pending.

#### Module Completion Checklist

- [ ] Complete all foundational concepts.
- [ ] Complete all guided practical labs.
- [ ] Complete outstanding verification exercises.
- [ ] Complete independent practical exercises.
- [ ] Complete troubleshooting exercises.
- [ ] Complete conceptual assessment.
- [ ] Complete final practical assessment.
- [ ] Collect practical screenshots.
- [ ] Finalize module documentation.
- [ ] Commit and push final module documentation.
- [ ] Achieve target mastery level.

#### Outstanding Verification

- [ ] Confirm remaining verification exercises from Lesson 01.2.3.
- [ ] Review terminal output for Lesson 01.2.4.
- [ ] Complete independent exercises for studied lessons.
- [ ] Complete independent file management exercises.
- [ ] Complete independent standard stream exercises.
- [ ] Review terminal output for Lesson 01.2.7.
- [ ] Complete formal troubleshooting exercises.
- [ ] Collect screenshots for studied lessons.

#### Documentation Progress

| Document | Status |
|---|---|
| README.md | Updated |
| concepts.md | Updated |
| guided-labs.md | Updated |
| independent-labs.md | Pending |
| troubleshooting.md | Updated |
| assessment.md | Pending |
| images/ | Deferred |

#### Git Repository Progress

**Repository:** rhcsa-rhel10-preparation

**Working branch:** study/01-essential-tools

**Remote branch:** origin/study/01-essential-tools

**Branch strategy:** Complete and assess Module 01 on the study branch before merging into main.

##### Completed Git Checkpoints

| Commit | Description | Status |
|---|---|---|
| `3ebcab3` | Initialize RHCSA RHEL 10 preparation repository | Completed |
| `c778290` | Document Linux fundamentals, command execution and filesystem hierarchy | Completed |
| `5b0fc52` | Document command structure, path navigation and file management | Completed |
| `2888705` | Synchronize module progress and initialize essential tools overview | Completed |

##### Recorded Commit Checkpoint

**Commit:** `5b0fc52`

**Commit message:**

```text
docs: document command structure, path navigation and file management
```

This checkpoint includes documentation for:

- Lesson 01.2.3 — Command Structure and Execution.
- Lesson 01.2.4 — Absolute and Relative Paths.
- Lesson 01.2.5 — File and Directory Management.
- Updated progress tracker.
- Recovered cumulative learning documentation.

The checkpoint was successfully committed and pushed to GitHub.

##### Documentation Recovery

An accidental document replacement removed previous lessons from `concepts.md` and `guided-labs.md`.

The affected documents were reconstructed using previous document versions and backups of the latest lesson.

Recovery verification confirmed:

- All six expected concept lesson headings were present.
- All five expected guided lab lesson headings were present.
- All five expected troubleshooting lesson headings were present.
- Git whitespace validation passed.
- Recovered documentation was successfully committed and pushed.
- The working tree was clean after the push.
- The main branch remained unchanged.

##### Documentation Maintenance Checkpoint

**Status:** Complete — commit `2888705` pushed.

**Objectives:**

- [x] Recover cumulative learning documentation.
- [x] Verify lesson headings.
- [x] Commit and push recovered documentation.
- [x] Synchronize progress tracker with Lesson 01.2.5.
- [x] Update root README progress.
- [x] Initialize Module 01 README.
- [x] Commit and push documentation maintenance changes.

**Completed commit:**

```text
docs: synchronize module progress and initialize essential tools overview
```

#### Latest Learning Checkpoint

**Lesson:** 01.2.7 — Redirection and Pipes.

**Status:** Guided implementation complete — self-reported.

**Environment:** Server A — RHEL 10.3.

**Current mastery:** L2 — Provisional.

**Guided labs:** 9 of 9 reported complete.

**Documented troubleshooting scenarios:** 10.

##### Technical Skills Developed

- Standard input and output redirection.
- Overwrite and append operations.
- Standard error redirection.
- File descriptor duplication.
- Left-to-right redirection execution.
- Single-stage and multistage pipelines.
- Simultaneous output display and storage using tee.
- Pipeline failure detection using PIPESTATUS.
- Pipeline exit status management using pipefail.
- File overwrite protection using noclobber.
- Safe temporary file processing.

##### Documentation Status

| Document | Status |
|---|---|
| concepts.md | Updated |
| guided-labs.md | Updated |
| troubleshooting.md | Updated |
| progress-tracker.md | Updated |
| Practical screenshots | Deferred |
| Terminal output verification | Pending |
| Independent assessment | Pending |
| Formal troubleshooting assessment | Pending |

##### Current Learning Position

- Lessons studied: 8 of 14.
- Remaining lessons: 6.
- Module coverage: 57.1%.
- Current module mastery: L2 (Partial).
- Target mastery: L4.
- Next lesson: 01.2.8 — Text Processing and Regular Expressions.

## 5. Daily Assessment Template

Copy this template for each completed training day.

### Day XX — Topic

**Date:**

**Study duration:**

| Assessment | Result | Target |
|---|---|---|
| Conceptual understanding | — | 85% |
| Independent implementation | — | 90% |
| Troubleshooting | — | 80% |
| Required configuration persistence | — | 100% |
| Mastery level | — | L3–L4 |

### Concepts Mastered

-

### Practical Tasks Completed

-

### Knowledge Gaps

-

### Implementation Difficulties

-

### Troubleshooting Lessons

-

### Required Follow-Up

-

### Completion Decision

- [ ] Ready to advance.
- [ ] Additional practice required.

## 6. Mock Examination Results

| Examination | Target | Actual Score | Duration | Persistence | Status |
|---|---|---|---|---|---|
| Mock 01 | 75% | — | — | — | Pending |
| Mock 02 | 85% | — | — | — | Pending |
| Mock 03 | 90% | — | — | — | Pending |

## 7. Remediation Backlog

| ID | Objective | Knowledge Gap | Priority | Corrective Action | Status |
|---|---|---|---|---|---|
| REM-001 | Essential tools | Independent command execution not yet assessed | High | Complete independent practical exercises | Pending |
| REM-002 | Command structure | Remaining command verification | Medium | Complete outstanding verification commands | Pending |
| REM-003 | Path navigation | Independent path resolution not yet assessed | High | Complete independent path navigation exercises | Pending |
| REM-004 | File management | Independent file operations not yet assessed | High | Complete independent file and directory management exercises | Pending |
| REM-005 | File management | Formal troubleshooting ability not yet assessed | High | Complete file management troubleshooting scenarios | Pending |
| REM-006 | Practical evidence | Screenshots have been deferred | Medium | Collect and organize practical evidence | Pending |
| REM-007 | Standard streams | Independent stream handling not yet assessed | High | Complete independent stdin, stdout and stderr exercises and troubleshooting | Pending |
| REM-008 | Redirection and pipes | Independent implementation and pipeline failure diagnosis not yet assessed | High | Complete independent redirection, pipeline and troubleshooting exercises | Pending |

## 8. Final Readiness Assessment

- [ ] Final mock examination score of at least 90%.
- [ ] Conceptual assessment score of at least 85%.
- [ ] Independent implementation score of at least 90%.
- [ ] Every critical domain scores at least 80%.
- [ ] All required configurations persist after reboot.
- [ ] Final mock examination completed within 180 minutes.
- [ ] Critical knowledge gaps resolved.

## 9. Final Decision

**Examination readiness:** Not yet assessed.

**Current training day:** Day 01 — Essential Tools.

**Last lesson studied:** Lesson 01.2.7 — Redirection and Pipes.

**Next lesson:** Lesson 01.2.8 — Text Processing and Regular Expressions.

**Lessons studied:** 8 of 14.

**Remaining lessons:** 6.

**Current module coverage:** 57.1%.

**Current mastery:** L2 (Partial).

**Target mastery:** L4.

**Overall preparation status:** In Progress.

These assessment thresholds are internal training benchmarks and are not official Red Hat examination scoring criteria.
