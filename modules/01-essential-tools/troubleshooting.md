## Lesson 01.2.1 — Command Execution Troubleshooting

### Incident 01 — Command Not Found

**Category:** Command resolution

#### Problem

Bash could not locate a command.

```text
bash: rhcsa_unknown_command: command not found
```

#### Possible Causes

- Incorrect command spelling.
- Missing software package.
- Incorrect PATH configuration.
- Executable unavailable in searched directories.

#### Diagnostic Commands

```bash
type command_name
command -v command_name
type -P command_name
echo "$PATH"
```

#### Resolution

Verify the command spelling, executable availability, and PATH configuration.

#### Verification

Execute the corrected command and inspect its exit status.

```bash
echo $?
```

#### Lesson Learned

Command-not-found errors do not necessarily indicate that a program is missing. Command resolution must be investigated before reinstalling software.

### Incident 02 — Unexpected Exit Status 130

**Category:** Process interruption

#### Problem

An unknown command was executed, but the resulting exit status was 130 instead of 127.

#### Observed Behavior

```text
bash: rhcsa_unknown_command: command not found...
^C
```

```bash
echo $?
```

```text
130
```

#### Root Cause

Ctrl+C interrupted the command-not-found operation.

A command-not-found helper may have been running when the interrupt occurred.

#### Explanation

SIGINT has signal number 2.

Bash conventionally represents signal termination as:

```text
128 + signal number
```

Therefore:

```text
128 + 2 = 130
```

#### Verification

An unknown command that completed without interruption subsequently returned exit status 127.

#### Lesson Learned

Exit status 130 indicates an interruption rather than an ordinary command-not-found failure.

### Incident 03 — Incorrect PATH Configuration

**Category:** Environment configuration

**Type:** Controlled troubleshooting exercise

#### Problem

External commands cannot be located after PATH is incorrectly configured.

#### Failure Simulation

```bash
bash
export PATH=/nonexistent
hash -r
ls
```

#### Root Cause

PATH no longer contains directories where external executable programs are installed.

#### Diagnostic Commands

```bash
echo "$PATH"
type ls
type -P ls
```

An existing alias may still be reported even when the underlying executable cannot be located.

#### Temporary Workaround

Execute the program using its absolute path:

```bash
/usr/bin/ls
```

#### Recovery

Exit the temporary child shell:

```bash
exit
```

#### Verification

```bash
echo "$PATH"
ls
```

#### Lesson Learned

An executable can remain installed and functional even when Bash cannot locate it through PATH.

Temporary subshells provide an isolated environment for configuration experiments.

### Troubleshooting Summary

| Incident | Category | Status |
|---|---|---|
| Command not found | Command resolution | Resolved |
| Exit status 130 | Process interruption | Explained |
| Incorrect PATH | Environment configuration | Practice completed |

### General Troubleshooting Framework

1. Identify the observed failure.
2. Collect relevant command output.
3. Inspect command resolution and environment configuration.
4. Identify the likely root cause.
5. Apply the smallest appropriate correction.
6. Verify successful execution.
7. Document the results and lessons learned.

## Lesson 01.2.2 — Filesystem Hierarchy Troubleshooting

### Incident 01 — Permission Denied Accessing /root

**Category:** Filesystem permissions

#### Problem

A regular user attempted to list the root user's home directory.

```bash
ls /root
```

#### Observed Error

```text
ls: cannot open directory '/root': Permission denied
```

#### Diagnosis

```bash
whoami
id
ls -ld /root
```

The root directory permissions restrict access by regular users.

#### Resolution

Execute the authorized administrative operation using sudo.

```bash
sudo ls /root
```

#### Verification

The directory contents were successfully displayed after authentication.

#### Lesson Learned

Permission denied does not indicate that a directory is missing or that its filesystem is damaged.

Verify ownership, permissions, and current user privileges before making changes.

### Incident 02 — Sudo Authentication Failure

**Category:** Authentication

#### Observed Error

```text
Sorry, try again.
```

#### Resolution

Authentication was retried successfully.

#### Lesson Learned

Sudo authentication and filesystem authorization are separate security mechanisms.

### Environment Observation — Installation Media Utilization

The mounted RHEL installation ISO reported 100% utilization.

This is expected behavior for read-only ISO9660 installation media and does not indicate that the operating system root filesystem is full.

### Environment Observation — Network Interfaces

Server A currently exposes one non-loopback network interface.

The planned secondary network interface should be reviewed before multi-server networking exercises.

### Troubleshooting Summary

| Incident | Status |
|---|---|
| Permission denied | Resolved through authorized privilege elevation |
| Sudo authentication failure | Resolved |
| Installation media utilization | Normal behavior |
| Secondary network interface | Deferred until networking preparation |