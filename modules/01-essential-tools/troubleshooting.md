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
## Lesson 01.2.6 — Standard Input, Output and Error

### Scenario 1 — Duplicate Output From cat

#### Symptom

Interactive input appears twice or becomes joined with other lines.

#### Root Cause

The terminal echoes entered characters, while `cat` independently writes received input to stdout.

Multiline pasted input can make the resulting display difficult to interpret.

#### Resolution

```bash
cat
```

Enter one line manually, press Enter, and observe the output.

Press `Ctrl+D` on an empty line to terminate the command.

#### Lesson Learned

Terminal echo and application output are separate mechanisms.

### Scenario 2 — Bash read Stores a Command Instead of Executing It

#### Symptom

The variable contains unexpected text after an interactive input operation.

#### Observed Implementation

```bash
read -p "Enter your name: " STUDENT
```

A shell command was entered while `read` was waiting for input.

#### Root Cause

Bash was executing the `read` builtin. Entered text was interpreted as input data rather than a new command.

#### Resolution

```bash
read -r -p "Enter your name: " STUDENT
```

Enter the intended value.

After the normal shell prompt returns:

```bash
printf 'Student: %s\n' "$STUDENT"
```

#### Lesson Learned

Distinguish between the shell command prompt and an application input prompt.

### Scenario 3 — A Command Appears to Be Frozen

#### Symptom

Executing `cat` without arguments does not return immediately.

#### Root Cause

The process is waiting for data through standard input.

#### Resolution

Provide input and press `Ctrl+D` on an empty line, or interrupt the command with `Ctrl+C`.

#### Lesson Learned

A process waiting for input is not necessarily malfunctioning.

### Scenario 4 — Error Messages Appear Despite Output Redirection

#### Symptom

```bash
ls /nonexistent-directory > output.txt
```

A diagnostic message still appears in the terminal.

#### Root Cause

Only standard output was redirected. Standard error remained connected to the terminal.

#### Resolution

```bash
ls /nonexistent-directory > output.txt 2> errors.txt
```

#### Verification

```bash
cat errors.txt
```

#### Lesson Learned

Standard output and standard error must be managed independently.

### Scenario 5 — A Failed Command Produces No Visible Error

#### Symptom

```bash
ls /nonexistent-directory 2> /dev/null
```

The command produces no visible output.

#### Root Cause

Standard error was redirected to `/dev/null`.

#### Verification

Immediately inspect the exit status:

```bash
echo $?
```

Observed result:

```text
2
```

#### Resolution

Remove error suppression when diagnosing the command:

```bash
ls /nonexistent-directory
```

#### Lesson Learned

Suppressing a diagnostic message does not resolve a failure.

Automation must evaluate command completion status.

### Scenario 6 — An Existing Output File Becomes Empty

#### Symptom

A previously populated output file becomes empty after another command executes.

#### Implementation

```bash
ls /nonexistent-directory > output.txt
```

#### Root Cause

Under normal Bash settings, output redirection truncates the destination file before command execution.

The command generated no standard output.

#### Verification

```bash
ls -l output.txt
wc -c output.txt
```

Expected file size:

```text
0
```

#### Resolution

Restore the intended output:

```bash
ls /etc/hostname /nonexistent-directory > output.txt 2> errors.txt
```

```bash
cat output.txt
cat errors.txt
```

#### Prevention

- Understand the difference between overwrite and append redirection.
- Verify destination paths before redirecting output.
- Avoid redirecting output into important files without understanding the consequences.

#### Lesson Learned

A failed command can still modify or truncate a destination file because the shell configures redirection before executing the command.

### Scenario 7 — Diagnostic Output Is Mistaken for Command Failure

#### Symptom

A diagnostic message appears, leading to the assumption that the command failed.

#### Verification

```bash
echo "Diagnostic message" >&2
echo $?
```

Expected exit status:

```text
0
```

#### Root Cause

Standard error and exit status serve different purposes.

#### Lesson Learned

A command can successfully write diagnostic information to stderr.

Use exit status to determine command completion status rather than relying exclusively on the presence of diagnostic messages.

### Troubleshooting Summary

| Issue | Diagnostic Approach |
|---|---|
| Duplicate interactive output | Distinguish terminal echo from stdout |
| Unexpected variable contents | Verify interactive input sequence |
| Command waiting indefinitely | Determine whether stdin is awaiting data |
| Unexpected terminal errors | Inspect stderr redirection |
| Silent command failure | Inspect exit status immediately |
| Empty output file | Inspect file size and redirection behavior |
| Diagnostic message with successful execution | Compare stderr with exit status |

Guided troubleshooting is complete.

Independent troubleshooting assessment remains pending.

## Lesson 01.2.7 — Redirection and Pipes

**Environment:** Server A — RHEL 10.3.

**Practice directory:** `~/rhcsa-labs/redirection-pipes`.

**Assessment status:** Formal troubleshooting assessment pending.

### Troubleshooting Objectives

- Identify incorrect redirection operators.
- Diagnose unexpected file truncation.
- Troubleshoot standard output and standard error destinations.
- Understand redirection execution order.
- Detect hidden pipeline failures.
- Diagnose shell redirection errors.
- Understand noclobber protection.
- Apply safe file replacement practices.

### Scenario 01 — Existing File Contents Are Overwritten

#### Problem

An administrator attempts to add information to an existing report, but the original contents disappear.

#### Reproduce the Problem

```bash
cd ~/rhcsa-labs/redirection-pipes

echo "Original information" > reports/overwrite-demo.txt

echo "Additional information" > reports/overwrite-demo.txt

cat reports/overwrite-demo.txt
```

#### Expected Result

```text
Additional information
```

#### Root Cause

The `>` operator opens the destination file for writing and truncates its existing contents.

The administrator used overwrite redirection instead of append redirection.

#### Corrective Action

```bash
echo "Original information" > reports/overwrite-demo.txt

echo "Additional information" >> reports/overwrite-demo.txt

cat reports/overwrite-demo.txt
```

#### Expected Corrected Result

```text
Original information
Additional information
```

#### Verification

```bash
wc -l reports/overwrite-demo.txt
```

Expected line count: 2.

#### Prevention

Use `>>` when existing information must be preserved.

**Status:** Practice scenario documented; independent verification pending.

### Scenario 02 — Failed Command Truncates an Existing File

#### Problem

An existing report becomes empty even though the command responsible for generating new output fails.

#### Reproduce the Problem

```bash
echo "Important report" > reports/truncation-demo.txt

ls /missing-directory > reports/truncation-demo.txt

echo $?

wc -c reports/truncation-demo.txt
```

#### Expected Results

- The `ls` command returns exit status 2.
- A diagnostic message appears in the terminal.
- The report file contains zero bytes.

#### Root Cause

Bash configures output redirection before executing the command.

The destination file is truncated before `ls` attempts to access the nonexistent directory.

#### Corrective Action

Generate output in a temporary file and replace the original report only when the command succeeds.

```bash
echo "Important report" > reports/truncation-demo.txt

ls /missing-directory > reports/temp-report.txt &&
    mv reports/temp-report.txt reports/truncation-demo.txt

cat reports/truncation-demo.txt
```

#### Expected Result

```text
Important report
```

The original report remains unchanged because the failed command prevents `mv` from executing.

#### Prevention

Use conditional execution and separate temporary output files when replacing important information.

Production scripts should also consider secure temporary file creation, cleanup and metadata preservation.

**Status:** Practice scenario documented; independent verification pending.

### Scenario 03 — Standard Error Remains Visible

#### Problem

A command's output is redirected to a file, but diagnostic messages continue appearing in the terminal.

#### Reproduce the Problem

```bash
ls /etc/hostname /missing-directory > reports/stdout-demo.txt
```

#### Expected Behavior

Normal output is saved to the file.

The error message remains visible in the terminal.

#### Root Cause

The `>` operator redirects only file descriptor 1.

File descriptor 2 remains connected to its original destination.

#### Corrective Action A — Separate Streams

```bash
ls /etc/hostname /missing-directory \
    > reports/stdout-demo.txt \
    2> logs/stderr-demo.log
```

#### Corrective Action B — Combine Streams

```bash
ls /etc/hostname /missing-directory \
    > logs/combined-demo.log 2>&1
```

#### Verification

```bash
cat reports/stdout-demo.txt

cat logs/stderr-demo.log

cat logs/combined-demo.log
```

#### Prevention

Determine whether normal output and diagnostic messages should be separated, combined or discarded before configuring redirection.

**Status:** Practice scenario documented; independent verification pending.

### Scenario 04 — Incorrect Redirection Order

#### Problem

An administrator attempts to capture both output streams, but standard error remains visible in the terminal.

#### Incorrect Implementation

```bash
ls /etc/hostname /missing-directory \
    2>&1 > reports/order-error.txt
```

#### Root Cause

Bash processes redirections from left to right.

The first operation duplicates the current stdout destination onto stderr.

The second operation redirects stdout to the destination file.

Standard error remains connected to the original stdout destination.

#### Corrective Action

```bash
ls /etc/hostname /missing-directory \
    > reports/order-correct.txt 2>&1
```

#### Verification

```bash
wc -l reports/order-error.txt reports/order-correct.txt

cat reports/order-correct.txt
```

#### Expected Results

| File | Expected Lines |
|---|---:|
| order-error.txt | 1 |
| order-correct.txt | 2 |

#### Prevention

When combining streams into a file, configure stdout redirection before duplicating its destination onto stderr.

**Status:** Practice scenario documented; independent verification pending.

### Scenario 05 — Pipeline Reports Success Despite a Failure

#### Problem

An automation workflow reports successful execution even though an earlier pipeline command fails.

#### Reproduce the Problem

```bash
(
    set +o pipefail

    ls /missing-directory | wc -l

    echo "Pipeline status: $?"
)
```

#### Expected Result

```text
Pipeline status: 0
```

#### Root Cause

By default, Bash uses the exit status of the final command in a pipeline.

The `ls` command fails, but `wc` successfully processes empty input.

#### Diagnostic Procedure

```bash
ls /missing-directory | wc -l

echo "${PIPESTATUS[@]}"
```

Expected result:

```text
2 0
```

#### Corrective Action

```bash
(
    set -o pipefail

    ls /missing-directory | wc -l

    echo "Pipeline status: $?"
)
```

#### Expected Corrected Result

```text
Pipeline status: 2
```

#### Prevention

Consider enabling `pipefail` in automation scripts that must detect failures across multiple pipeline stages.

**Status:** Practice scenario documented; independent verification pending.

### Scenario 06 — PIPESTATUS Contains Unexpected Values

#### Problem

An administrator attempts to inspect individual pipeline exit statuses but receives unexpected results.

#### Reproduce the Problem

```bash
ls /missing-directory | wc -l

echo "Checking pipeline"

echo "${PIPESTATUS[@]}"
```

#### Expected Result

```text
0
```

#### Root Cause

The intervening `echo` command replaces the previous PIPESTATUS array.

PIPESTATUS describes the most recent foreground pipeline, including a single simple command.

#### Corrective Action

Inspect the array immediately:

```bash
ls /missing-directory | wc -l

echo "${PIPESTATUS[@]}"
```

Expected result:

```text
2 0
```

Alternatively, preserve the values:

```bash
ls /missing-directory | wc -l

statuses=("${PIPESTATUS[@]}")

echo "${statuses[@]}"
```

#### Prevention

Capture pipeline exit statuses immediately before executing additional commands.

**Status:** Practice scenario documented; independent verification pending.

### Scenario 07 — Existing File Cannot Be Overwritten

#### Problem

Bash refuses to redirect output into an existing regular file.

#### Reproduce the Problem

```bash
(
    set +o noclobber

    echo "Original information" > reports/noclobber-demo.txt

    set -o noclobber

    echo "Replacement information" > reports/noclobber-demo.txt
)
```

#### Expected Diagnostic Message

```text
bash: reports/noclobber-demo.txt: cannot overwrite existing file
```

#### Root Cause

The Bash noclobber option prevents accidental overwriting of existing regular files through the `>` operator.

#### Diagnostic Procedure

```bash
set -o | grep noclobber

ls -l reports/noclobber-demo.txt
```

Inspect the shell option in the shell where the error occurred. Changes made inside a subshell do not modify the parent shell.

#### Corrective Action A — Append Information

```bash
echo "Additional information" >> reports/noclobber-demo.txt
```

#### Corrective Action B — Explicitly Authorize Overwrite

```bash
echo "Authorized replacement" >| reports/noclobber-demo.txt
```

#### Verification

```bash
cat reports/noclobber-demo.txt
```

Expected result:

```text
Authorized replacement
```

#### Prevention

Understand why overwrite protection is enabled before disabling or overriding it.

**Status:** Practice scenario documented; independent verification pending.

### Scenario 08 — Input File Becomes Empty During Processing

#### Problem

A text file becomes empty after an administrator attempts to sort its contents.

#### Reproduce the Problem

Use only a disposable practice file.

```bash
printf 'Linux\nBash\nRHCSA\n' > data/unsafe-demo.txt

sort < data/unsafe-demo.txt > data/unsafe-demo.txt

wc -c data/unsafe-demo.txt
```

#### Expected Result

The file contains zero bytes under normal Bash settings.

#### Root Cause

The input and output redirections reference the same file.

Bash truncates the output destination before the sort command reads its input.

#### Corrective Action

```bash
printf 'Linux\nBash\nRHCSA\n' > data/unsafe-demo.txt

sort < data/unsafe-demo.txt > data/sorted-temp.txt &&
    mv data/sorted-temp.txt data/unsafe-demo.txt
```

#### Verification

```bash
cat data/unsafe-demo.txt

wc -l data/unsafe-demo.txt
```

Expected contents:

```text
Bash
Linux
RHCSA
```

Expected line count: 3.

#### Prevention

Do not use the same regular file as both input and overwrite output in a command.

Generate results separately and replace the original only after successful execution.

**Status:** Practice scenario documented; independent verification pending.

### Scenario 09 — Redirection Fails Before Command Execution

#### Problem

A command fails because Bash cannot create its output destination.

#### Reproduce the Problem

```bash
echo "Test message" > nonexistent-folder/report.txt

echo $?
```

This example assumes the destination directory does not already exist.

#### Expected Diagnostic Message

```text
bash: nonexistent-folder/report.txt: No such file or directory
```

#### Root Cause

Output redirection can create a missing file but cannot automatically create missing parent directories.

Bash fails while preparing the destination, preventing the command from executing.

#### Diagnostic Procedure

```bash
pwd

ls -ld nonexistent-folder
```

#### Corrective Action

```bash
mkdir -p nonexistent-folder

echo "Test message" > nonexistent-folder/report.txt
```

#### Verification

```bash
cat nonexistent-folder/report.txt

ls -l nonexistent-folder/report.txt
```

Expected contents:

```text
Test message
```

#### Prevention

Verify destination paths, directory existence and permissions before redirecting output.

**Status:** Practice scenario documented; independent verification pending.

### Scenario 10 — Pipeline Does Not Process Standard Error

#### Problem

A pipeline processes normal output but excludes diagnostic messages.

#### Reproduce the Problem

```bash
ls /etc/hostname /missing-directory | wc -l
```

Expected line count: 1.

The diagnostic message appears separately in the terminal.

#### Root Cause

A normal pipe connects standard output to the receiving command's standard input.

Standard error is not automatically included.

#### Corrective Action

```bash
ls /etc/hostname /missing-directory 2>&1 | wc -l
```

Alternatively:

```bash
ls /etc/hostname /missing-directory |& wc -l
```

#### Expected Result

```text
2
```

#### Prevention

Identify which output streams must participate in the pipeline before connecting commands.

**Status:** Practice scenario documented; independent verification pending.

### Troubleshooting Command Reference

| Command or Operator | Diagnostic Purpose |
|---|---|
| `cat` | Inspect file contents |
| `wc -l` | Verify line counts |
| `wc -c` | Verify file size in bytes |
| `ls -l` | Inspect file metadata |
| `ls -ld` | Inspect destination directory |
| `diff -u` | Compare file contents |
| `echo $?` | Inspect the previous exit status |
| `echo "${PIPESTATUS[@]}"` | Inspect individual pipeline statuses |
| `set -o` | Inspect shell options |
| `set -o pipefail` | Enable pipeline failure detection |
| `set -o noclobber` | Enable overwrite protection |
| `tee` | Display and save output |
| `2>&1` | Duplicate stdout destination onto stderr |
| `>|` | Explicitly override noclobber |

### Troubleshooting Summary

| ID | Problem | Root Cause | Corrective Action |
|---|---|---|---|
| RP-01 | Existing contents overwritten | Incorrect redirection operator | Use append redirection |
| RP-02 | Failed command empties file | Truncation before execution | Use temporary output and conditional replacement |
| RP-03 | Errors remain visible | Only stdout redirected | Redirect stderr explicitly |
| RP-04 | Incorrect stream destinations | Redirection order | Configure stdout before descriptor duplication |
| RP-05 | Hidden pipeline failure | Default pipeline exit status | Enable pipefail |
| RP-06 | Incorrect PIPESTATUS values | Subsequent command execution | Capture statuses immediately |
| RP-07 | Overwrite rejected | Noclobber protection | Append or explicitly authorize overwrite |
| RP-08 | Input file becomes empty | Same input and output destination | Use separate temporary output |
| RP-09 | Command fails before execution | Missing destination directory | Create or correct destination path |
| RP-10 | Pipeline excludes diagnostics | Pipe transfers stdout by default | Combine streams explicitly |

### General Troubleshooting Methodology

1. Identify the expected command behavior.
2. Determine which file descriptors are involved.
3. Inspect redirection operators and their execution order.
4. Verify destination paths and permissions.
5. Inspect file contents and metadata.
6. Check command and pipeline exit statuses.
7. Inspect relevant Bash options.
8. Identify the underlying root cause.
9. Apply a targeted corrective action.
10. Verify the corrected behavior.

### Key Lessons Learned

- Redirection failures can occur before command execution.
- A failed command can still truncate an existing destination file.
- Standard output and standard error are independent streams.
- File descriptor duplication depends on redirection order.
- Pipeline success does not guarantee that every command succeeded.
- PIPESTATUS must be inspected immediately.
- Pipefail improves failure detection in automation.
- Noclobber protects against certain accidental overwrites.
- Separate temporary files reduce the risk of destructive file processing.
- Successful troubleshooting requires verification rather than assumptions.

### Assessment Status

**Guided implementation:** Complete — self-reported.

**Documented troubleshooting scenarios:** 10.

**Independent troubleshooting verification:** Pending.

**Current lesson mastery:** L2 — Provisional.

**Target mastery:** L4.

The scenarios and expected results provide a reference for future independent troubleshooting exercises. They are not recorded as independently verified practical results.