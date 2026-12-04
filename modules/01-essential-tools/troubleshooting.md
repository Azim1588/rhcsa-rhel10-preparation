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

## Lesson 01.2.3 — Command Structure Troubleshooting

### Incident 01 — Missing Option Value

**Category:** Argument validation

#### Failed Command

```bash
head -n /etc/passwd
```

#### Observed Error

```text
head: invalid number of lines: '/etc/passwd'
```

#### Root Cause

The -n option requires a numeric value. The filename was incorrectly interpreted as that value.

#### Resolution

```bash
head -n 5 /etc/passwd
```

#### Status

Resolved.

### Incident 02 — Unexpected Brace Expansion

**Category:** Shell expansion

#### Command

```bash
echo file {1,2,3}
```

#### Observed Result

```text
file 1 2 3
```

#### Root Cause

Whitespace separated the prefix from the brace expression.

#### Resolution

```bash
echo file{1,2,3}
```

#### Verification

```text
file1 file2 file3
```

#### Status

Resolved.

### Incident 03 — Incomplete Quoted Command

**Category:** Shell parsing

#### Failed Command

```bash
echo "Current directory: $(pwd)
```

#### Observed Behavior

Bash displayed the secondary prompt and waited for additional input.

#### Root Cause

The closing double quote was missing.

#### Resolution

Cancel the incomplete input using Ctrl+C and execute the corrected command.

```bash
echo "Current directory: $(pwd)"
```

#### Status

Resolved.

### Incident 04 — Incorrect Filename

**Category:** Filesystem path resolution

#### Failed Command

```bash
ls "monthly report.txt"
```

#### Observed Error

```text
ls: cannot access 'monthly report.txt': No such file or directory
```

#### Root Cause

The actual filename was `montly report.txt`.

The command used correct quoting but incorrect spelling.

#### Successful Workaround

```bash
ls montly\ report.txt
```

#### Recommended Permanent Correction

```bash
mv -i "montly report.txt" "monthly report.txt"
```

#### Status

Root cause identified and file successfully accessed. Rename verification pending.

### Incident 05 — Incorrect Command Spelling

**Category:** Command resolution

#### Failed Command

```bash
hlep printf
```

#### Observed Error

```text
bash: hlep: command not found...
```

#### Root Cause

The Bash built-in help command was misspelled.

#### Resolution

```bash
help printf
```

#### Status

Correction identified; execution verification pending.

### Lessons Learned

- Verify required option values.
- Understand how whitespace affects shell parsing.
- Recognize incomplete command prompts.
- Verify actual filenames before investigating permissions.
- Use local documentation to confirm command syntax.
- Distinguish shell parsing errors from executable argument errors.

## Lesson 01.2.4 — Path Troubleshooting

The following scenarios represent intentional troubleshooting exercises.

### Scenario 01 — Missing Directory

```bash
cd /nonexistent-directory
```

**Expected error:** No such file or directory.

**Diagnosis:** Verify that the target directory exists and that its path is correct.

### Scenario 02 — Navigating into a Regular File

```bash
cd /etc/passwd
```

**Expected error:** Not a directory.

**Diagnosis:**

```bash
ls -ld /etc/passwd
file /etc/passwd
```

The cd command requires a directory rather than a regular file.

### Scenario 03 — Incorrect Working Directory

```bash
cd /var
cat hostname
```

**Root cause:** The relative path is resolved from `/var`.

**Resolution:**

```bash
cat /etc/hostname
```

### Scenario 04 — Quoted Tilde

```bash
ls "~/rhcsa-labs"
```

**Root cause:** Quoting prevents tilde expansion.

**Resolution:**

```bash
ls ~/rhcsa-labs
ls "$HOME/rhcsa-labs"
```

### Scenario 05 — Incorrect Filename

```bash
ls note.txt
```

**Diagnosis:**

```bash
pwd
ls -l
```

**Resolution:**

```bash
ls notes.txt
```

### Troubleshooting Workflow

1. Verify the current working directory.
2. Verify whether the path is absolute or relative.
3. Inspect the target and its parent directory.
4. Check spelling and capitalization.
5. Verify shell expansion and quoting.
6. Inspect permissions when necessary.
7. Correct the path and verify the result.

## Lesson 01.2.5 — File and Directory Management Troubleshooting

### Incident 01 — Unexpected Terminal Paste Sequence

**Symptom:**

```text
^[[200~cd ~/rhcsa-labs/file-management
bash: cd: command not found...
```

**Likely root cause:** A bracketed-paste control sequence was incorrectly included in the terminal input.

**Resolution:** Interrupt the malformed command using Ctrl+C and manually execute the intended command.

```bash
cd ~/rhcsa-labs/file-management
pwd
```

**Status:** Resolved.

### Incident 02 — Removing a Nonempty Directory

**Command:**

```bash
rmdir temp/remove-demo
```

**Error:**

```text
Directory not empty
```

**Root cause:** The rmdir command only removes empty directories.

**Corrective action:**

```bash
ls -R temp/remove-demo
rm -riv temp/remove-demo
```

This was an intentional troubleshooting exercise.

### Incident 03 — Incomplete Interactive Recursive Removal

**Symptom:** The target directory remained after executing recursive interactive removal.

**Diagnosis:**

```bash
ls -l temp
find temp/remove-demo
```

**Root cause:** Not all interactive removal prompts were confirmed.

**Corrective action:**

```bash
rm -riv temp/remove-demo
test ! -e temp/remove-demo && echo "Removal verified"
```

**Status:** Pending final verification.

### File Management Troubleshooting Principles

- Verify the current working directory.
- Inspect source and destination paths.
- Confirm whether the resource is a file or directory.
- Check required command options.
- Verify overwrite and deletion prompts.
- Inspect file permissions and metadata.
- Verify the final filesystem state after each operation.