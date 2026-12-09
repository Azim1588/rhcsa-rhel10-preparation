# Module 01 — Understand and Use Essential Tools

![Platform](https://img.shields.io/badge/Platform-RHEL%2010-red)
![Module](https://img.shields.io/badge/Module-01-blue)
![Status](https://img.shields.io/badge/Status-In%20Progress-blue)
![Mastery](https://img.shields.io/badge/Mastery-L2%20Partial-orange)
![Progress](https://img.shields.io/badge/Progress-57.1%25-blue)

## 1. Overview

This module develops the foundational Linux knowledge and command-line skills required for system administration on Red Hat Enterprise Linux 10.

The module starts with Linux architecture and command execution before progressing to filesystem operations, standard streams, input/output redirection, text processing, permissions, secure remote access, and local documentation.

These skills provide the foundation for subsequent RHCSA modules, including shell scripting, storage management, networking, system services, and security.

## 2. Learning Objectives

By the end of this module, I should be able to:

- Explain Linux architecture and core operating system components.
- Understand how the shell interprets and executes commands.
- Navigate the Linux filesystem independently.
- Create, copy, move, search, compare and remove files and directories.
- Understand standard input, output and error streams.
- Inspect and explain process file descriptors.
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
| 01.2.6 | Standard Input, Output and Error | Complete — Final Verification Self-Reported | L2 |
| 01.2.7 | Redirection and Pipes | Complete — Self-Reported | L2 |
| 01.2.8 | Text Processing and Regular Expressions | Next | L0 |
| 01.2.9 | Inodes, Hard Links and Symbolic Links | Pending | L0 |
| 01.2.10 | Ownership and Permissions | Pending | L0 |
| 01.2.11 | Archiving and Compression | Pending | L0 |
| 01.2.12 | SSH and Secure File Transfer | Pending | L0 |
| 01.2.13 | Local Documentation | Pending | L0 |

## 6. Current Progress

| Metric | Result |
|---|---|
| Total lessons | 14 |
| Lessons studied | 8 |
| Remaining lessons | 6 |
| Lesson coverage | 57.1% |
| Current mastery | L2 (Partial) |
| Target mastery | L4 |
| Last lesson studied | 01.2.7 — Redirection and Pipes |
| Next lesson | 01.2.8 — Text Processing and Regular Expressions |
| Latest guided lab completion | 9 of 9 — Self-reported |
| Independent assessment | Pending |
| Troubleshooting assessment | Pending |
| Final assessment | Pending |

### Module Progress

`███████████░░░░░░░░░` 57.1%

Lesson coverage does not represent independent mastery or examination readiness.

Guided implementation establishes foundational practical experience. Independent implementation, troubleshooting and assessment are required to achieve higher mastery levels.

## 7. Module Documentation

| Document | Description | Status |
|---|---|---|
| [Concepts](concepts.md) | Technical concepts, command syntax and underlying mechanisms | Updated |
| [Guided Labs](guided-labs.md) | Guided practical implementation and verification | Updated |
| [Independent Labs](independent-labs.md) | Independent practical exercises | Pending |
| [Troubleshooting](troubleshooting.md) | Diagnostic procedures and failure scenarios | Updated |
| [Assessment](assessment.md) | Conceptual and practical assessments | Pending |
| [Practical Evidence](images/) | Screenshots and implementation evidence | Deferred |

### Latest Documentation Update

The latest learning material covers Lesson 01.2.7 — Redirection and Pipes.

The documentation update includes:

- Standard input and output redirection.
- Overwrite and append operations.
- Standard error redirection.
- File descriptor duplication.
- Left-to-right redirection execution.
- Single-stage and multistage pipelines.
- Simultaneous output display and storage using `tee`.
- Pipeline failure detection using `PIPESTATUS` and `pipefail`.
- File overwrite protection using `noclobber`.
- Safe temporary file processing.
- Ten documented redirection and pipeline troubleshooting scenarios.

Lesson 01.2.7 lab completion is self-reported. Terminal output has not yet been reviewed.

Documentation is developed progressively and committed at meaningful learning checkpoints.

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

### Standard Streams and Process Input/Output

- Standard input (stdin).
- Standard output (stdout).
- Standard error (stderr).
- Standard file descriptors 0, 1 and 2.
- Process file descriptor inheritance.
- Kernel input/output mechanisms.
- Process file descriptor inspection using `/proc`.
- Interactive input using `cat` and Bash `read`.
- Standard stream device paths.
- File-based standard input.
- Basic input/output redirection.
- Independent stdout and stderr redirection.
- Output suppression using `/dev/null`.
- File truncation during output redirection.
- Distinguishing diagnostic messages from command exit statuses.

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

### Practical Troubleshooting Skills

- Diagnosing command resolution and PATH problems.
- Identifying incorrect filesystem paths.
- Resolving shell quoting and filename issues.
- Preventing unintended file overwrites.
- Diagnosing file and directory operation failures.
- Identifying processes waiting for standard input.
- Diagnosing unexpected terminal output.
- Investigating suppressed error messages.
- Detecting unintended output file truncation.
- Diagnosing incorrect redirection order.
- Detecting hidden pipeline failures.
- Recognizing noclobber overwrite protection.
- Verifying command completion using exit statuses.

## 9. Commands Practiced

| Category | Commands |
|---|---|
| System inspection | `uname`, `hostnamectl`, `hostname`, `whoami`, `id`, `lscpu`, `free`, `ps` |
| Shell inspection | `type`, `command`, `alias`, `unalias`, `printenv`, `echo`, `printf` |
| Navigation | `pwd`, `cd`, `ls`, `realpath`, `readlink`, `basename`, `dirname` |
| Filesystem inspection | `lsblk`, `df`, `findmnt` |
| File management | `touch`, `mkdir`, `cp`, `mv`, `rm`, `rmdir` |
| File inspection | `cat`, `head`, `stat`, `file`, `wc` |
| Searching | `find` |
| Comparison | `diff`, `cmp` |
| Terminal inspection | `tty`, `echo $$` |
| File descriptor inspection | `ls -l /proc/$$/fd`, `readlink` |
| Interactive input | `cat`, `read` |
| Standard output | `echo`, `printf` |
| Exit status verification | `echo $?` |
| Documentation | `man`, `help`, `--help` |

### Shell Operators Introduced

| Operator | Purpose |
|---|---|
| `;` | Execute commands sequentially |
| `&&` | Execute the next command following success |
| `||` | Execute the next command following failure |
| `>` | Overwrite standard output |
| `>>` | Append standard output |
| `2>` | Overwrite standard error |
| `2>>` | Append standard error |
| `<` | Redirect standard input |
| `>&2` | Send standard output to the current standard error destination |
| `2>&1` | Send standard error to the current standard output destination |
| `|` | Pipe standard output to the next command |
| `|&` | Pipe standard output and standard error |
| `tee` | Display output and write it to a file |

These operators were practiced in Lesson 01.2.7. Lab completion is self-reported.

### Special Files and Paths Practiced

| Path | Purpose |
|---|---|
| `/proc/$$/fd` | Inspect the current shell's file descriptors |
| `/dev/pts/0` | Pseudo-terminal device observed during the lab |
| `/dev/stdin` | Access standard input |
| `/dev/stdout` | Access standard output |
| `/dev/stderr` | Access standard error |
| `/dev/null` | Discard written data and return EOF when read |

This list will expand as additional lessons are completed.

## 10. Latest Practical Checkpoint

**Lesson:** 01.2.7 — Redirection and Pipes.

**Status:** Guided implementation complete — self-reported.

**Lab environment:** Server A — RHEL 10.3.

**Lab directory:** `~/rhcsa-labs/redirection-pipes`.

**Current mastery:** L2 — Provisional.

### Guided Lab Results

| Guided Exercise | Result |
|---|---|
| A — Prepare the practice environment | Complete — Self-Reported |
| B — Overwrite and append redirection | Complete — Self-Reported |
| C — Standard input redirection | Complete — Self-Reported |
| D — Separate and combine output streams | Complete — Self-Reported |
| E — Redirection execution order | Complete — Self-Reported |
| F — Construct Linux pipelines | Complete — Self-Reported |
| G — Display and save output using tee | Complete — Self-Reported |
| H — Pipeline failure detection | Complete — Self-Reported |
| I — Noclobber protection | Complete — Self-Reported |

**Result:** 9 of 9 guided exercises reported complete.

**Mastery:** L2 — Provisional.

Terminal output verification is pending. Independent implementation and formal troubleshooting assessments remain pending.

### Practical Lab Directory

```text
~/rhcsa-labs/redirection-pipes/
├── data/
├── logs/
└── reports/
```

### Troubleshooting Outcomes

Ten redirection and pipeline troubleshooting scenarios are documented, including overwritten file contents, truncation before command execution, visible standard error, incorrect redirection order, hidden pipeline failure, unexpected `PIPESTATUS` values, `noclobber` protection, empty input files during processing, redirection that fails before execution, and pipelines that do not process standard error.

### Practical Evidence

| Screenshot | Status |
|---|---|
| `30-overwrite-append-redirection.png` | Deferred |
| `31-standard-input-redirection.png` | Deferred |
| `32-output-stream-separation.png` | Deferred |
| `33-redirection-execution-order.png` | Deferred |
| `34-multistage-pipelines.png` | Deferred |
| `35-tee-system-reports.png` | Deferred |
| `36-pipeline-failure-detection.png` | Deferred |
| `37-noclobber-protection.png` | Deferred |

### Previous Practical Checkpoint

**Lesson:** 01.2.6 — Standard Input, Output and Error.

**Lab environment:** RHEL 10 — `servera.lab.example.com`.

**Lab directory:** `~/rhcsa-labs/standard-streams`.

### Guided Lab Results

| Guided Exercise | Result |
|---|---|
| A — Standard file descriptor inspection | Passed |
| B — Interactive standard input | Complete — Final Verification Self-Reported |
| C — Standard output generation | Passed |
| D — Standard error generation | Passed |
| E — Standard output and error separation | Passed |
| F — File-based standard input | Passed |
| G — Output suppression | Passed |

**Result:** 7 of 7 guided exercises completed.

**Mastery:** L2 — Guided implementation.

Six guided exercises were directly verified using terminal output. The remaining interactive input correction and final verification were reported complete.

### Verified Technical Results

| Verification | Observed Result |
|---|---|
| Bash process ID | 3965 |
| Terminal device | `/dev/pts/0` |
| Standard input descriptor | FD 0 |
| Standard output descriptor | FD 1 |
| Standard error descriptor | FD 2 |
| Additional Bash descriptor | FD 255 |
| File-based input line count | 3 |
| Successful command exit status | 0 |
| Failed `ls` command exit status | 2 |
| Standard output and error separation | Successful |
| Output suppression | Successful |

Process IDs and terminal device numbers may change between sessions.

### Practical Lab Directory

```text
~/rhcsa-labs/standard-streams/
├── errors.txt
├── input.txt
└── output.txt
```

### Troubleshooting Outcomes

| Scenario | Learning Outcome |
|---|---|
| Duplicate interactive output | Distinguished terminal echo from application output |
| Unexpected Bash variable contents | Identified the difference between command prompts and input prompts |
| Command waiting for input | Recognized processes waiting on stdin |
| Errors appearing despite stdout redirection | Identified independent stderr behavior |
| Silent command failure | Used exit status to detect failure |
| Unexpected output file truncation | Identified overwrite redirection behavior |
| Diagnostic message without command failure | Distinguished stderr from exit status |

Independent implementation and formal troubleshooting assessments remain pending.

### Practical Evidence

| Screenshot | Status |
|---|---|
| `25-standard-file-descriptors.png` | Deferred |
| `26-standard-input.png` | Deferred |
| `27-output-error-separation.png` | Deferred |
| `28-file-standard-input.png` | Deferred |
| `29-dev-null-verification.png` | Deferred |

## 11. Outstanding Verification

- [ ] Complete remaining verification exercises for Lesson 01.2.3.
- [ ] Verify Lesson 01.2.4 terminal output.
- [ ] Collect terminal evidence for Lesson 01.2.6 final verification.
- [ ] Review terminal output for Lesson 01.2.7.
- [ ] Complete independent exercises for studied lessons.
- [ ] Complete independent file management exercises.
- [ ] Complete independent standard streams exercises.
- [ ] Complete formal troubleshooting scenarios.
- [ ] Collect practical screenshots.

The outstanding verification requirements do not prevent progression to the next guided lesson but must be addressed before final module completion.

## 12. Assessment Criteria

| Assessment | Target |
|---|---|
| Conceptual understanding | At least 85% |
| Independent practical implementation | At least 90% |
| Troubleshooting | At least 80% |
| Required configuration persistence | 100%, where applicable |
| Technical mastery | L4 |

### Mastery Levels

| Level | Description |
|---|---|
| L0 | Not assessed |
| L1 | Can explain the concept |
| L2 | Can implement with guidance |
| L3 | Can implement independently |
| L4 | Can implement, troubleshoot, explain and verify persistence where applicable |

These are internal learning targets and do not represent official Red Hat examination scoring criteria.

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

### Current Learning Milestones

- [x] Complete Linux fundamentals.
- [x] Complete kernel, shell and terminal fundamentals.
- [x] Complete Linux filesystem hierarchy.
- [x] Study command structure and execution.
- [x] Study absolute and relative paths.
- [x] Complete guided file and directory management.
- [x] Complete guided standard streams implementation.
- [x] Complete guided redirection and pipelines.
- [ ] Complete text processing and regular expressions.
- [ ] Complete hard links and symbolic links.
- [ ] Complete ownership and permissions.
- [ ] Complete archiving and compression.
- [ ] Complete SSH and secure file transfer.
- [ ] Complete local documentation.

## 14. Version Control

**Active branch:** `study/01-essential-tools`

**Remote branch:** `origin/study/01-essential-tools`

### Completed Learning Checkpoints

| Commit | Description |
|---|---|
| `c778290` | Linux fundamentals, command execution and filesystem hierarchy |
| `5b0fc52` | Command structure, path navigation and file management |
| `2888705` | Synchronize module progress and initialize essential tools overview |

### Current Documentation Checkpoint

The current documentation update covers:

- Lesson 01.2.6 — Standard Input, Output and Error.
- Lesson 01.2.7 — Redirection and Pipes.
- Updated progress tracker.
- Updated root README.
- Updated Module 01 README.

**Commit status:** Pending.

### Next Planned Commit

The pending learning checkpoint includes Lesson 01.2.6 and Lesson 01.2.7.

Planned commit message:

```text
docs: document standard streams, redirection and pipelines
```

### Documentation Integrity

New lessons are documented progressively.

Existing cumulative learning documents must be preserved when adding new lesson sections.

Before committing documentation changes:

1. Verify all previous lesson headings remain present.
2. Review the Git diff.
3. Check for unintended deletions.
4. Validate whitespace using `git diff --check`.
5. Stage the intended documentation files.
6. Commit and push the learning checkpoint.
7. Verify local and remote branch synchronization.

The module will remain on its study branch until learning activities and assessments are completed.

## 15. Next Lesson

**Lesson 01.2.8 — Text Processing and Regular Expressions**

### Lesson Objectives

The next lesson develops the ability to inspect, filter, and transform text from files and command output.

Planned topics include:

- Text file inspection.
- Pattern matching using `grep`.
- Basic and extended regular expressions.
- Text extraction using `cut`.
- Text transformation using `tr`.
- Text processing using `sed`.
- Field-based processing using `awk`.
- Sorting and duplicate management.
- Log analysis.
- Combining text-processing utilities with pipelines.

### Real-World Applications

These concepts are applicable to:

- Linux system administration.
- Log processing and analysis.
- Bash scripting and automation.
- Application deployment.
- Infrastructure troubleshooting.
- Backend engineering operations.

**Starting mastery:** L0.

**Target mastery:** L2.

The lesson will include conceptual learning, guided implementation, verification and troubleshooting exercises.

## 16. References

- [Project Overview](../../README.md)
- [Study Plan](../../docs/study-plan.md)
- [Exam Objectives](../../docs/exam-objectives.md)
- [Lab Environment](../../docs/lab-environment.md)
- [Progress Tracker](../../docs/progress-tracker.md)
- [Troubleshooting Log](../../docs/troubleshooting-log.md)

## Module Status

**In Progress — 57.1% lesson coverage.**

**Lessons studied:** 8 of 14.

**Remaining lessons:** 6.

**Current mastery:** L2 (Partial).

**Target mastery:** L4.

**Last lesson:** 01.2.7 — Redirection and Pipes.

**Next lesson:** 01.2.8 — Text Processing and Regular Expressions.

**Next milestone:** Complete text processing and regular expressions, continue the remaining essential tools lessons, and begin independent implementation assessments.