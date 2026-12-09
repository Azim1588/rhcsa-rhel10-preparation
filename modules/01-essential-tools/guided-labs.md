## Lesson 01.2.1 — Kernel, Shell, Terminal and Command Execution

**Environment:** Server A — RHEL 10.3

**Status:** Completed — guided practice

### Lab A — Shell and Process Identification

#### Objective

Identify the active shell, process identifiers, and associated terminal device.

#### Implementation

```bash
echo $SHELL
echo $0
echo $$
tty
ps -p $$ -o pid,ppid,comm,args
```

#### Observed Results

| Attribute | Result |
|---|---|
| Configured login shell | /bin/bash |
| Current shell invocation | /usr/bin/bash |
| Shell PID | 4049 |
| Parent PID | 3992 |
| Terminal | /dev/pts/0 |

#### Conclusion

The Bash shell executes as a user-space process associated with a pseudoterminal.

### Lab B — Command Type Identification

#### Objective

Distinguish built-in commands, external commands, and aliases.

#### Implementation

```bash
type cd
type ls
type echo
type pwd
type -a ls
type -a cd
type -a echo
```

#### Observed Results

```text
cd is a shell builtin
ls is aliased to `ls --color=auto'
echo is a shell builtin
pwd is a shell builtin
```

Additional definitions:

```text
ls is /usr/bin/ls
cd is /usr/bin/cd
echo is /usr/bin/echo
```

#### Conclusion

A command can have multiple definitions. Bash determines which implementation to use through command resolution.

### Lab C — Environment Variable Inspection

#### Objective

Inspect environment variables and understand their responsibilities.

#### Implementation

```bash
echo "$HOME"
echo "$USER"
echo "$SHELL"
echo "$PATH"
echo "$LANG"
echo "$TERM"
printenv HOME
```

#### Observed Results

```text
HOME=/home/lab-servera
USER=lab-servera
SHELL=/bin/bash
LANG=en_US.UTF-8
TERM=xterm-256color
```

#### Conclusion

Environment variables provide configuration information to the shell and its child processes.

### Lab D — Command Resolution

#### Objective

Identify how Bash resolves executable commands.

#### Implementation

```bash
command -v ls
command -v lsblk
type -P ls
```

#### Observed Results

```text
alias ls='ls --color=auto'
/usr/bin/lsblk
/usr/bin/ls
```

Compare execution using command resolution and an explicit executable path:

```bash
ls /tmp
/usr/bin/ls /tmp
```

#### Verification

Both commands successfully displayed the contents of `/tmp`.

#### Conclusion

Providing an absolute executable path bypasses alias expansion for the command name and PATH searching.

### Lab E — Alias Management

#### Objective

Create, inspect, execute, and remove a temporary alias.

#### Implementation

```bash
alias labinfo='hostnamectl'
labinfo
type labinfo
alias labinfo
```

#### Observed Results

```text
labinfo is aliased to `hostnamectl'
alias labinfo='hostnamectl'
```

#### Cleanup

```bash
unalias labinfo
type labinfo
```

Expected result:

```text
bash: type: labinfo: not found
```

#### Conclusion

Aliases provide temporary command shortcuts within an interactive shell.

Alias cleanup was reported completed.

### Lab F — Exit Status Verification

#### Objective

Interpret successful and unsuccessful command execution.

#### Implementation

```bash
ls /etc > /dev/null
echo $?

ls /nonexistent-directory
echo $?

rhcsa_unknown_command
echo $?
```

#### Observed Results

| Operation | Exit status |
|---|---|
| Successful directory listing | 0 |
| Nonexistent directory | 2 |
| Unknown command | 127 |
| Interrupted command-not-found operation | 130 |

#### Conclusion

Exit statuses allow scripts and administrators to determine the outcome of command execution.

### Lab G — PATH Troubleshooting

#### Objective

Simulate and recover from an incorrect PATH configuration.

#### Implementation

Start a child shell:

```bash
bash
```

Inspect the environment:

```bash
echo $$
echo $PPID
echo "$PATH"
```

Introduce a temporary configuration failure:

```bash
export PATH=/nonexistent
hash -r
```

Test command execution:

```bash
ls
```

Expected result:

```text
bash: ls: command not found
```

Bypass PATH searching:

```bash
/usr/bin/ls
```

Test a shell built-in:

```bash
echo "Bash still works"
```

Recover the original environment:

```bash
exit
echo "$PATH"
ls
```

#### Conclusion

An incorrect PATH can prevent external command resolution without removing the installed executable.

Built-in commands and explicitly specified executable paths remain available.

The experiment was reported completed.

### Lab H — Working Directory Isolation

#### Objective

Understand why changing directories requires a shell built-in.

#### Implementation

```bash
cd ~
pwd

/usr/bin/cd /tmp
pwd

cd /tmp
pwd

cd ~
```

#### Expected Behavior

The external cd program cannot directly change the parent shell's working directory.

The built-in cd command changes the current shell's working directory.

#### Conclusion

Processes maintain independent working directories.

### Evidence

Capture and save the following screenshots as available:

| Evidence | File |
|---|---|
| Shell identification | images/01-shell-identification.png |
| Command types | images/02-command-types.png |
| Environment variables | images/03-environment-variables.png |
| Exit status verification | images/04-exit-status.png |
| PATH troubleshooting | images/05-path-troubleshooting.png |

### Completion Checklist

- [x] Identify the shell and its process.
- [x] Distinguish built-in and external commands.
- [x] Inspect environment variables.
- [x] Understand PATH and command resolution.
- [x] Create and remove a temporary alias.
- [x] Verify command exit statuses.
- [x] Practice PATH troubleshooting and recovery.
- [x] Practice working directory isolation.
- [ ] Complete independent knowledge assessment.

### Mastery Status

L2 — Guided implementation completed.

Independent implementation and troubleshooting mastery will be evaluated during the Day 01 assessment.

## Lesson 01.2.2 — Linux Filesystem Hierarchy

**Environment:** Server A — RHEL 10.3

**Status:** Guided practical implementation completed

### Lab A — Directory Hierarchy

#### Implementation

```bash
pwd
ls /
ls -ld / /root /home /etc /usr /var /boot
```

#### Observed Results

The current working directory was `/home/lab-servera`.

Major system directories were successfully identified. The inspected system directories were owned by root.

#### Conclusion

Linux organizes system resources through a unified directory hierarchy.

### Lab B — System Configuration

#### Implementation

```bash
cat /etc/hostname
cat /etc/hosts
cat /etc/fstab
```

#### Observed Results

- Hostname: servera.lab.example.com
- Local hostname resolution includes IPv4 and IPv6 loopback entries.
- Persistent mount configuration includes root, boot, EFI, and swap entries.

#### Conclusion

System-wide configuration is maintained under `/etc`.

### Lab C — Executables and Symbolic Links

#### Implementation

```bash
type -P ls
ls -l /usr/bin/ls
ls -ld /bin /sbin /lib /lib64
readlink -f /bin/bash
readlink -f /usr/bin/bash
```

#### Observed Results

```text
/usr/bin/ls

/bin -> usr/bin
/sbin -> usr/sbin
/lib -> usr/lib
/lib64 -> usr/lib64
```

Both Bash paths resolved to `/usr/bin/bash`.

#### Conclusion

RHEL uses a merged `/usr` directory architecture.

### Lab D — User Directories and Permissions

#### Implementation

```bash
ls /home
ls -la ~
ls -ld /root
ls /root
sudo ls /root
```

#### Observed Results

The regular user could access their home directory but could not list the root user's home directory without elevated privileges.

#### Conclusion

Filesystem permissions restrict access independently of directory organization.

### Lab E — Application and Boot Data

#### Implementation

```bash
ls /var
ls /var/log
ls /var/lib
ls -lh /boot
```

#### Observed Results

System logs, application state directories, kernel images, initramfs images, and bootloader resources were identified.

#### Conclusion

Linux separates changing application data from boot resources.

### Lab F — Device Files

#### Implementation

```bash
ls -l /dev/sda
ls -l /dev/nvme0n1
ls -l /dev/null
ls -l /dev/pts/0
```

#### Observed Results

| Device | Type |
|---|---|
| /dev/sda | Block |
| /dev/nvme0n1 | Block |
| /dev/null | Character |
| /dev/pts/0 | Character |

#### Conclusion

Linux exposes device interfaces through special files.

### Lab G — Virtual Filesystems

#### Implementation

```bash
echo $$
head -n 15 /proc/$$/status
head -n 10 /proc/meminfo
cat /proc/uptime
ls /sys/class/net
ls /sys/block
ls /run
```

#### Observed Results

- Bash PID: 3961
- Bash parent PID: 3899
- Total usable memory: approximately 1.63 GiB
- Network interfaces: ens160 and lo
- Block devices: dm-0, dm-1, nvme0n1, sda, and sr0

#### Conclusion

Virtual filesystems expose process, memory, hardware, and runtime information.

### Lab H — Filesystems and Mount Points

#### Implementation

```bash
lsblk -f
df -hT
findmnt /
findmnt /boot/efi
findmnt /proc
findmnt /sys
findmnt /run
```

#### Observed Results

| Mount point | Source | Filesystem |
|---|---|---|
| / | /dev/mapper/rhel-root | XFS |
| /boot | /dev/nvme0n1p2 | XFS |
| /boot/efi | /dev/nvme0n1p1 | VFAT |
| /proc | proc | proc |
| /sys | sysfs | sysfs |
| /run | tmpfs | tmpfs |

The root filesystem reported approximately 16 GiB of capacity and 40% utilization.

The `/boot` mount was verified through `lsblk` and `df`.

#### Conclusion

Multiple persistent and virtual filesystems are integrated into the Linux directory hierarchy.

### Evidence

Screenshots will be added later.

### Completion Checklist

- [x] Explore the Linux directory hierarchy.
- [x] Inspect system configuration files.
- [x] Identify executable locations.
- [x] Verify symbolic links.
- [x] Explore user directories and permissions.
- [x] Identify system logs and boot resources.
- [x] Distinguish block and character devices.
- [x] Inspect virtual filesystems.
- [x] Identify mounted filesystems.
- [ ] Complete independent assessment.
- [ ] Add screenshots.

### Mastery Status

L2 — Guided implementation completed.

## Lesson 01.2.3 — Command Structure and Execution

**Environment:** Server A — RHEL 10.3

**Practice directory:** `~/rhcsa-labs/command-structure`

### Lab A — Command Structure and Options

```bash
ls /etc
ls -l /etc
ls -lh /etc
ls -lah /etc
ls -ld /etc /var /home

head -n 5 /etc/passwd
head --lines=5 /etc/passwd
```

#### Observed Results

Different options changed the listing format, displayed hidden entries, and presented human-readable file sizes.

Both corrected head commands displayed the same five lines.

#### Conclusion

Command options control program behavior, and some options require additional values.

### Lab B — Quoting and Escaping

```bash
echo $HOME
echo "$HOME"
echo 'HOME'
echo \$HOME

PROJECT="Expense Tracker API"

printf '<%s>\n' $PROJECT
printf '<%s>\n' "PROJECT"
printf '<%s>\n' "$PROJECT"
```

#### Observed Results

Unquoted variable expansion:

```text
<Expense>
<Tracker>
<API>
```

Literal string:

```text
<PROJECT>
```

Quoted variable expansion:

```text
<Expense Tracker API>
```

#### Conclusion

Quoting determines how Bash expands values and constructs command arguments.

### Lab C — Shell Expansion

```bash
echo ~
echo "$USER"
echo /etc/host*
echo /etc/*.conf
echo server{1..5}
echo file{1,2,3}
echo "Current user: $(whoami)"
echo "Current directory: $(pwd)"
echo $((25 + 15))
```

#### Observed Results

```text
/home/lab-servera
lab-servera
server1 server2 server3 server4 server5
file1 file2 file3
Current user: lab-servera
Current directory: /home/lab-servera
40
```

Pathname expansion successfully matched existing configuration files.

#### Conclusion

Different shell expansion mechanisms transform expressions before command execution.

### Lab D — Command Execution Operators

```bash
whoami; hostname; pwd

ls /etc > /dev/null && echo "Success"

ls /nonexistent-directory && echo "Success"

ls /nonexistent-directory || echo "Operation failed"

ls /nonexistent-directory; echo "Execution continues"
```

#### Observed Results

| Operator | Result |
|---|---|
| `;` | Continued execution regardless of failure |
| `&&` | Executed the next command on success |
| `\|\|` | Executed the next command on failure |

#### Conclusion

Conditional command execution is controlled by exit statuses.

### Lab E — Practical Filename Handling

```bash
mkdir -p ~/rhcsa-labs/command-structure
cd ~/rhcsa-labs/command-structure

touch report.txt
touch "montly report.txt"
touch file{1..5}.txt

ls -l
ls montly\ report.txt

ls file*.txt
ls file?.txt
ls file[1-3].txt
```

#### Observed Results

Five numbered files were successfully created.

The filename containing a space was successfully accessed using an escaped space and the correct spelling.

The range pattern returned:

```text
file1.txt file2.txt file3.txt
```

#### Conclusion

Filename spelling, quoting, and pathname expansion must be handled correctly.

### Lab F — Filenames Beginning with a Hyphen

```bash
touch -- -report.txt
ls -- -report.txt
ls ./-report.txt
```

#### Observed Results

Both methods successfully accessed the filename.

#### Conclusion

The option terminator and explicit relative paths prevent filenames from being incorrectly interpreted as options.

### Lab G — Local Documentation

```bash
ls --help
man ls
help cd
```

#### Observed Results

Command help and Bash built-in documentation were successfully accessed.

The attempted `help printf` command contained a spelling error and requires a corrected execution.

### Completion Checklist

- [x] Understand command options and arguments.
- [x] Practice quoting and escaping.
- [x] Practice shell expansion.
- [x] Verify conditional command execution.
- [x] Create and access filenames containing spaces.
- [x] Handle filenames beginning with a hyphen.
- [x] Access command documentation.
- [ ] Complete remaining verification commands.
- [ ] Complete independent assessment.
- [ ] Add screenshots.

### Mastery Status

L2 — Guided implementation demonstrated.

Remaining verification exercises and independent assessment are pending.

## Lesson 01.2.4 — Absolute and Relative Paths

**Environment:** Server A — RHEL 10.3

**Practice directory:** `~/rhcsa-labs/path-navigation`

### Lab A — Working Directory Navigation

```bash
cd ~
pwd
echo "$PWD"

cd /etc
cd /var/log
cd -

pwd
echo "$OLDPWD"
```

**Objective:** Navigate between directories and inspect working directory variables.

### Lab B — Absolute and Relative Paths

```bash
cd /etc
cat hostname
cat ./hostname
cat /etc/hostname

cd /var
cat hostname
cat /etc/hostname
```

**Expected result:** Absolute paths remain valid regardless of the working directory, while relative paths depend on the current location.

### Lab C — Practice Directory Hierarchy

```bash
mkdir -p ~/rhcsa-labs/path-navigation/{documents,backups,scripts}

touch ~/rhcsa-labs/path-navigation/documents/notes.txt
touch ~/rhcsa-labs/path-navigation/backups/backup.txt
touch ~/rhcsa-labs/path-navigation/scripts/check.sh

ls -R ~/rhcsa-labs/path-navigation
```

### Lab D — Relative Path Navigation

```bash
cd ~/rhcsa-labs/path-navigation/documents

ls .
ls ..
ls ../backups
ls ../scripts

cd ../backups
pwd

cd ../scripts
pwd

cd ..
ls ../command-structure
```

### Lab E — Path Resolution Utilities

```bash
cd ~/rhcsa-labs/path-navigation/documents

realpath .
realpath ..
realpath ../backups/backup.txt

basename /etc/ssh/sshd_config
dirname /etc/ssh/sshd_config
```

### Lab F — Logical and Physical Paths

```bash
cd /bin

pwd
pwd -L
pwd -P

realpath .
realpath /bin/bash
readlink -f /bin/bash
```

**Expected result:** Logical navigation preserves `/bin`, while physical path resolution identifies `/usr/bin`.

### Lab G — Path Troubleshooting

```bash
cd /nonexistent-directory
cd /etc/passwd

cd /var
cat hostname
cat /etc/hostname

ls "~/rhcsa-labs"
ls "$HOME/rhcsa-labs"

cd ~/rhcsa-labs/path-navigation/documents
ls note.txt
ls notes.txt

cd ~
```

### Completion Checklist

- [x] Practice working directory navigation.
- [x] Practice absolute and relative paths.
- [x] Create a practice directory hierarchy.
- [x] Navigate using parent directory references.
- [x] Practice path inspection utilities.
- [x] Explore logical and physical paths.
- [x] Practice path troubleshooting.
- [ ] Complete independent assessment.
- [ ] Add screenshots.

### Mastery Status

L2 — Guided implementation reported complete.

Terminal output verification and independent assessment remain pending.

## Lesson 01.2.5 — File and Directory Management

**Environment:** Server A — RHEL 10.3

**Practice directory:** `~/rhcsa-labs/file-management`

**Date:** December 3, 2026

**Status:** Guided practical implementation completed.

### Learning Objectives

- Create files and directory hierarchies.
- Copy, move and rename filesystem resources.
- Understand file metadata and inode behavior.
- Safely remove files and directories.
- Protect existing files against accidental overwrites.
- Identify filesystem object types.
- Search for files using different conditions.
- Compare file contents and configuration changes.
- Verify the results of filesystem operations.

### Lab A — Practice Environment Preparation

#### Objective

Create an isolated environment for practicing file and directory management without modifying system configuration files.

#### Implementation

```bash
mkdir -p ~/rhcsa-labs/file-management/{documents,backups,config,logs,temp}

cd ~/rhcsa-labs/file-management

pwd
ls -R
tree
```

#### Observed Results

```text
/home/lab-servera/rhcsa-labs/file-management
```

Initial directory structure:

```text
.
├── backups
├── config
├── documents
├── logs
└── temp

6 directories, 0 files
```

#### Conclusion

The mkdir command combined with brace expansion and the -p option provides an efficient method for creating directory hierarchies.

**Status:** Passed.

### Lab B — File Creation and Metadata

#### Objective

Create regular files, inspect metadata, and understand how touch affects existing files.

#### Implementation

```bash
touch documents/report.txt
touch documents/notes.txt
touch logs/app{1..3}.log
touch config/settings.conf

ls -l documents
ls -l logs

stat documents/report.txt
file documents/report.txt
```

Add content to the report:

```bash
printf 'RHCSA Training Report\n' > documents/report.txt

cat documents/report.txt
stat documents/report.txt
```

Update file timestamps:

```bash
touch documents/report.txt

cat documents/report.txt
stat documents/report.txt
```

#### Observed Results

| Property | Initial File | After Writing | After touch |
|---|---|---|---|
| File size | 0 bytes | 22 bytes | 22 bytes |
| Allocated blocks | 0 | 8 | 8 |
| Inode | 9737470 | 9737470 | 9737470 |
| Permissions | 0644 | 0644 | 0644 |
| Modification time | 19:55:29 | 19:58:23 | 19:59:25 |
| Birth time | 19:55:29 | 19:55:29 | 19:55:29 |

File contents:

```text
RHCSA Training Report
```

The file contents remained unchanged after executing touch.

#### Storage Allocation Observation

The stat command reported:

```text
Size: 22
Blocks: 8
IO Block: 4096
```

The file contained 22 bytes of data while occupying 4096 bytes of allocated storage.

The allocated block count is expressed in 512-byte units.

#### Conclusion

The touch command creates missing files or updates timestamps without removing existing file contents.

File size, allocated storage, timestamps and inode information describe different properties of a filesystem object.

**Status:** Passed.

### Lab C — Copying Files and Directories

#### Objective

Understand file copying, recursive copying, archive copying and inode behavior.

#### Implementation

Copy an individual file:

```bash
cp -v documents/report.txt backups/report-copy.txt
```

Copy multiple files:

```bash
cp -v documents/*.txt backups/
```

Copy a directory recursively:

```bash
cp -rv config backups/config-copy
```

Create an archive-style copy:

```bash
cp -av documents backups/documents-archive
```

Inspect the results:

```bash
ls -R backups

ls -li documents/report.txt backups/report-copy.txt
```

#### Observed Results

| Resource | Inode |
|---|---|
| documents/report.txt | 9737470 |
| backups/report-copy.txt | 18338211 |

The original file and its copy had different inode numbers.

#### Archive Metadata Preservation

| Resource | Modification Time |
|---|---|
| Original report | 19:59 |
| Regular copy | 20:00 |
| Archive copy | 19:59 |

The archive copy preserved the original modification time.

#### Additional Experiment — Existing Destination Directory

The archive copy command was executed again:

```bash
cp -av documents backups/documents-archive
```

Observed result:

```text
'documents' -> 'backups/documents-archive/documents'
'documents/report.txt' -> 'backups/documents-archive/documents/report.txt'
'documents/notes.txt' -> 'backups/documents-archive/documents/notes.txt'
'documents/final.txt' -> 'backups/documents-archive/documents/final.txt'
```

Because the destination directory already existed, cp created a nested copy of the source directory.

| Destination Condition | Behavior |
|---|---|
| Destination does not exist | Creates the destination as a copy of the source |
| Destination already exists | Copies the source directory inside the destination |

To copy only the contents of a source directory into an existing destination, including hidden files, use:

```bash
cp -av documents/. backups/documents-archive/
```

This alternative command is documented for future practice.

#### Conclusion

An ordinary copy to a new destination creates a separate filesystem object with its own inode.

Archive copying preserves metadata where supported and permitted.

Understanding destination directory behavior is important when developing repeatable backup scripts and deployment automation.

**Status:** Passed.

### Lab D — Moving and Renaming Resources

#### Objective

Rename and relocate filesystem resources while observing inode behavior.

#### Implementation

```bash
touch temp/draft.txt

mv -v temp/draft.txt temp/final.txt

ls -li temp/final.txt

mv -v temp/final.txt documents/

ls -li documents/final.txt
```

Rename a directory:

```bash
mkdir temp/old-directory

mv -v temp/old-directory temp/new-directory

ls -l temp
```

#### Observed Results

| File Location | Inode |
|---|---|
| temp/final.txt | 9737600 |
| documents/final.txt | 9737600 |

The inode remained unchanged after moving the file.

The directory was also successfully renamed:

```text
renamed 'temp/old-directory' -> 'temp/new-directory'
```

#### Conclusion

Moving a file within the same filesystem normally changes its directory entry without creating a new inode.

Moving across different filesystems generally requires copying the resource and removing the original after a successful copy.

**Status:** Passed.

### Lab E — Interactive Overwrite Protection

#### Objective

Understand how interactive confirmation protects existing files against accidental overwrites.

#### Implementation

```bash
printf 'Original content\n' > temp/source.txt

printf 'Destination content\n' > temp/destination.txt

cat temp/source.txt
cat temp/destination.txt
```

Attempt an interactive copy:

```bash
cp -iv temp/source.txt temp/destination.txt
```

Answer n and inspect the destination:

```bash
cat temp/destination.txt
```

Repeat the copy:

```bash
cp -iv temp/source.txt temp/destination.txt
```

Answer y and inspect the destination:

```bash
cat temp/destination.txt
```

#### Observed Results

| Confirmation | Destination Contents |
|---|---|
| Before copying | Destination content |
| n | Destination content |
| y | Original content |

Both confirmation responses were successfully tested.

#### Conclusion

The -i option provides interactive overwrite protection.

Administrators should inspect source and destination paths before replacing important configuration files or application data.

**Status:** Passed.

### Lab F — Safe Resource Removal

#### Objective

Safely remove regular files, empty directories and nested directory hierarchies.

#### Implementation

Create disposable resources:

```bash
touch temp/delete-me.txt

mkdir temp/empty-directory

mkdir -p temp/remove-demo/nested

touch temp/remove-demo/nested/example.txt
```

Remove a regular file:

```bash
rm -iv temp/delete-me.txt
```

Remove an empty directory:

```bash
rmdir -v temp/empty-directory
```

Attempt to remove a nonempty directory:

```bash
rmdir temp/remove-demo
```

#### Observed Error

```text
rmdir: failed to remove 'temp/remove-demo': Directory not empty
```

The error occurred because rmdir only removes empty directories.

Inspect the directory:

```bash
ls -R temp/remove-demo
```

Attempt recursive removal:

```bash
rm -riv temp/remove-demo
```

#### Initial Implementation Result

The initial recursive removal was incomplete because not all interactive prompts were confirmed.

The directory and its nested file remained present.

#### Corrective Action and Final Verification

```bash
cd ~/rhcsa-labs/file-management

ls -R temp/remove-demo

rm -riv temp/remove-demo
```

Observed output:

```text
rm: descend into directory 'temp/remove-demo'? y
rm: descend into directory 'temp/remove-demo/nested'? y
rm: remove regular empty file 'temp/remove-demo/nested/example.txt'? y
removed 'temp/remove-demo/nested/example.txt'
rm: remove directory 'temp/remove-demo/nested'? y
removed directory 'temp/remove-demo/nested'
rm: remove directory 'temp/remove-demo'? y
removed directory 'temp/remove-demo'
```

Verify the final state:

```bash
ls -l temp

test ! -e temp/remove-demo && echo "Removal verified"
```

Observed result:

```text
Removal verified
```

#### Conclusion

The rmdir command removes only empty directories.

The rm command supports recursive removal when the -r option is provided.

Interactive removal requires confirmation of the applicable prompts.

Successful deletion should always be verified by inspecting the resulting filesystem state.

**Status:** Passed after corrective action.

### Lab G — File Types and Metadata

#### Objective

Identify filesystem object types and understand the relationship between permissions and file timestamps.

#### Implementation

```bash
file documents/report.txt
file documents/notes.txt
file config
file /usr/bin/bash
file /dev/null
```

Inspect metadata:

```bash
stat documents/report.txt
stat config

ls -lih documents
```

Create a metadata experiment:

```bash
touch temp/metadata-demo.txt

stat temp/metadata-demo.txt

sleep 2

chmod 600 temp/metadata-demo.txt

stat temp/metadata-demo.txt
```

#### Observed File Types

| Resource | File Type |
|---|---|
| documents/report.txt | ASCII text |
| documents/notes.txt | Empty file |
| config | Directory |
| /usr/bin/bash | ELF 64-bit executable |
| /dev/null | Character special device |

#### Observed Metadata Changes

| Property | Before chmod | After chmod |
|---|---|---|
| Permissions | 0644 | 0600 |
| Inode | 9737603 | 9737603 |
| File size | 0 bytes | 0 bytes |
| Access time | 20:13:58 | 20:13:58 |
| Modification time | 20:13:58 | 20:13:58 |
| Change time | 20:13:58 | 20:14:51 |
| Birth time | 20:13:58 | 20:13:58 |

#### Conclusion

Changing file permissions modifies inode metadata without modifying the file contents.

Consequently, ctime changed while mtime remained unchanged.

The file command identifies filesystem objects without relying exclusively on filename extensions.

**Status:** Passed.

### Lab H — Filesystem Searching

#### Objective

Locate filesystem resources using filename patterns, object types, size, modification time and search depth.

#### Implementation

Search for text files:

```bash
find . -name "*.txt"
```

Search for log files:

```bash
find . -type f -name "*.log"
```

Search for directories:

```bash
find . -type d
```

Search for empty regular files:

```bash
find . -type f -size 0
```

Search for recently modified files:

```bash
find . -type f -mmin -60
```

Limit search depth:

```bash
find . -maxdepth 1 -type d
```

Execute a command separately for each matching resource:

```bash
find . -type f -name "*.txt" -exec ls -lh {} \;
```

Execute grouped commands:

```bash
find . -type f -name "*.txt" -exec ls -lh {} +
```

#### Observed Results

| Search Condition | Result |
|---|---|
| Filename pattern | Matching text files identified |
| Regular file and log pattern | Three log files identified |
| Directory type | Directory hierarchy identified |
| Empty regular files | Zero-byte files identified |
| Modification time | Recently modified files identified |
| Maximum depth | Search restricted to immediate directory level |
| Individual command execution | File information displayed for matching resources |
| Grouped command execution | Matching file paths processed successfully |

#### Individual Versus Grouped Execution

```bash
find . -type f -name "*.txt" -exec ls -lh {} \;
```

Executes the specified command separately for each matching path.

```bash
find . -type f -name "*.txt" -exec ls -lh {} +
```

Passes multiple matching paths to command invocations when possible.

Grouped execution can reduce process creation overhead.

#### Conclusion

The find command supports flexible filesystem searches and administrative operations based on multiple conditions.

Wildcard expressions should be quoted when they are intended to be interpreted by find rather than expanded by Bash.

**Status:** Passed.

### Lab I — File Comparison

#### Objective

Compare identical and modified configuration files and interpret comparison exit statuses.

#### Implementation

Create a configuration file:

```bash
printf 'PORT=8080\nENV=development\n' > config/original.conf
```

Create a copy:

```bash
cp config/original.conf config/modified.conf
```

Compare identical files:

```bash
diff config/original.conf config/modified.conf

echo $?
```

Modify the second file:

```bash
printf 'PORT=9090\nENV=production\n' > config/modified.conf
```

Display differences:

```bash
diff -u config/original.conf config/modified.conf

echo $?
```

Perform byte-level comparison:

```bash
cmp config/original.conf config/modified.conf
```

#### Observed Results

| Comparison | Result |
|---|---|
| Identical files | Exit status 0 |
| Different files | Exit status 1 |
| Byte-level comparison | Difference at byte 6, line 1 |

Unified diff output:

```diff
-PORT=8080
-ENV=development
+PORT=9090
+ENV=production
```

Byte-level comparison output:

```text
config/original.conf config/modified.conf differ: byte 6, line 1
```

#### Conclusion

The diff command identifies textual differences between files.

The cmp command compares files byte by byte.

Both commands are useful for configuration management, backup verification and deployment troubleshooting.

**Status:** Passed.

### Final Directory Structure

The final practice environment was inspected using:

```bash
cd ~/rhcsa-labs/file-management

tree
```

Observed result:

```text
.
├── backups
│   ├── config-copy
│   │   └── settings.conf
│   ├── documents-archive
│   │   ├── documents
│   │   │   ├── final.txt
│   │   │   ├── notes.txt
│   │   │   └── report.txt
│   │   ├── notes.txt
│   │   └── report.txt
│   ├── notes.txt
│   ├── report-copy.txt
│   └── report.txt
├── config
│   ├── modified.conf
│   ├── original.conf
│   └── settings.conf
├── documents
│   ├── final.txt
│   ├── notes.txt
│   └── report.txt
├── logs
│   ├── app1.log
│   ├── app2.log
│   └── app3.log
└── temp
    ├── destination.txt
    ├── metadata-demo.txt
    ├── new-directory
    └── source.txt

10 directories, 21 files
```

The nested documents directory was retained as evidence of copying into an existing destination directory.

The disposable remove-demo directory was successfully removed.

### Practical Evidence

Screenshots will be collected later and stored in the module images directory.

| Evidence | Filename |
|---|---|
| Practice directory hierarchy | images/17-file-management-structure.png |
| File size and metadata inspection | images/18-file-metadata.png |
| Separate inodes after copying | images/19-copy-inode-comparison.png |
| Preserved inode after moving | images/20-move-inode-verification.png |
| Interactive overwrite protection | images/21-interactive-overwrite.png |
| Verified recursive removal | images/22-safe-file-removal.png |
| Filesystem searching | images/23-filesystem-search.png |
| Configuration file comparison | images/24-file-comparison.png |

### Guided Lab Results

| Lab | Topic | Result |
|---|---|---|
| A | Practice environment preparation | Passed |
| B | File creation and metadata | Passed |
| C | Copying files and directories | Passed |
| D | Moving and renaming resources | Passed |
| E | Interactive overwrite protection | Passed |
| F | Safe resource removal | Passed after correction |
| G | File types and metadata | Passed |
| H | Filesystem searching | Passed |
| I | File comparison | Passed |

**Total guided labs:** 9

**Passed:** 9

**Failed:** 0

**Guided lab completion:** 100%

### Completion Checklist

- [x] Create an isolated practice directory hierarchy.
- [x] Create individual and multiple files.
- [x] Inspect file metadata.
- [x] Verify touch behavior.
- [x] Copy individual and multiple files.
- [x] Perform recursive directory copying.
- [x] Perform archive-style copying.
- [x] Verify inode differences after copying.
- [x] Move and rename files and directories.
- [x] Verify inode preservation after moving.
- [x] Practice interactive overwrite protection.
- [x] Remove regular files safely.
- [x] Remove empty directories.
- [x] Diagnose nonempty directory removal errors.
- [x] Complete recursive removal verification.
- [x] Identify filesystem object types.
- [x] Inspect file timestamps.
- [x] Verify metadata changes after permission modification.
- [x] Search for files using different conditions.
- [x] Execute individual commands using find.
- [x] Execute grouped commands using find.
- [x] Compare identical and modified files.
- [x] Interpret file comparison exit statuses.
- [x] Inspect the final directory hierarchy.
- [ ] Complete independent practical assessment.
- [ ] Complete formal troubleshooting assessment.
- [ ] Complete conceptual knowledge assessment.
- [ ] Add practical screenshots.

### Mastery Status

**Current mastery:** L2 — Guided implementation.

**Guided practical implementation:** Complete.

**Guided lab result:** 9 of 9 passed.

**Outstanding guided lab corrections:** None.

**Independent implementation:** Pending.

**Formal troubleshooting assessment:** Pending.

**Conceptual assessment:** Pending.

**Screenshot evidence:** Deferred.

The guided implementation results demonstrate foundational file and directory management capabilities. Independent implementation and troubleshooting mastery will be evaluated during the Day 01 assessment.
## Lesson 01.2.6 — Standard Input, Output and Error

### Lab Environment

- Operating system: RHEL 10.
- Host: servera.lab.example.com.
- User: lab-servera.
- Shell: Bash.
- Working directory: `~/rhcsa-labs/standard-streams`.
- Administrative privileges: Not required.

### Lab A — Inspect Standard File Descriptors

#### Objective

Identify the resources connected to the shell's standard streams.

#### Implementation

```bash
whoami
echo $$
tty
ls -l /proc/$$/fd
```

```bash
readlink /proc/$$/fd/0
readlink /proc/$$/fd/1
readlink /proc/$$/fd/2
```

#### Observed Results

```text
User: lab-servera
Bash PID: 3965
Terminal: /dev/pts/0
```

```text
0   -> /dev/pts/0
1   -> /dev/pts/0
2   -> /dev/pts/0
255 -> /dev/pts/0
```

#### Verification

All three standard descriptors referenced the same pseudo-terminal device.

**Result:** Passed.

### Lab B — Receive Interactive Input

#### Objective

Understand how commands receive information through standard input.

#### Implementation

```bash
cat
```

Enter sample text and press `Ctrl+D` on an empty line.

```bash
read -r -p "Enter your name: " STUDENT
```

Enter a value when prompted.

After the shell prompt returns:

```bash
printf 'Student: %s\n' "$STUDENT"
```

#### Observations

The initial `cat` experiment displayed duplicated and joined text.

This behavior was explained by terminal echo, `cat` output, and pasted multiline input.

During the initial `read` experiment, a shell command was entered while `read` was waiting for input.

The entered command was interpreted as data rather than executed.

#### Correction

Enter the intended variable value when prompted. Execute the verification command only after the shell prompt returns.

**Result:** Passed following self-reported final verification.

### Lab C — Generate Standard Output

#### Objective

Observe commands producing normal output.

#### Implementation

```bash
echo "RHCSA Essential Tools"
printf 'Operating system: RHEL 10\n'
whoami
hostname
pwd
```

```bash
echo "Writing directly to stdout" > /dev/stdout
```

#### Observed Results

```text
RHCSA Essential Tools
Operating system: RHEL 10
lab-servera
servera.lab.example.com
/home/lab-servera
Writing directly to stdout
```

**Result:** Passed.

### Lab D — Generate Standard Error

#### Objective

Distinguish diagnostic output from command completion status.

#### Implementation

```bash
ls /nonexistent-directory
echo $?
```

```bash
echo "This is a diagnostic message" > /dev/stderr
```

#### Observed Results

```text
ls: cannot access '/nonexistent-directory': No such file or directory
```

Exit status:

```text
2
```

#### Additional Verification

```bash
echo "Diagnostic message" >&2
echo $?
```

Expected exit status:

```text
0
```

This demonstrates that writing to stderr does not necessarily indicate command failure.

**Result:** Passed.

### Lab E — Separate Standard Output and Standard Error

#### Objective

Redirect normal results and diagnostic messages to separate files.

#### Implementation

```bash
mkdir -p ~/rhcsa-labs/standard-streams
cd ~/rhcsa-labs/standard-streams
```

```bash
ls /etc/hostname /nonexistent-directory > output.txt 2> errors.txt
echo $?
```

```bash
ls -l
cat output.txt
cat errors.txt
```

#### Observed Results

| File | Size | Contents |
|---|---:|---|
| output.txt | 14 bytes | Valid filename |
| errors.txt | 70 bytes | Diagnostic message |

Standard output:

```text
/etc/hostname
```

Standard error:

```text
ls: cannot access '/nonexistent-directory': No such file or directory
```

Exit status: 2.

#### Verification

The normal result and diagnostic message were stored independently.

**Result:** Passed.

### Lab F — Receive Input From a File

#### Objective

Connect a regular file to standard input.

#### Implementation

```bash
printf 'Linux\nBash\nRHCSA\n' > input.txt
```

```bash
cat input.txt
cat < input.txt
wc -l < input.txt
```

#### Observed Results

```text
Linux
Bash
RHCSA
```

Line count:

```text
3
```

#### Verification

Both `cat` commands produced identical results through different input mechanisms.

**Result:** Passed.

### Lab G — Discard Unwanted Output

#### Objective

Understand output suppression and command execution status.

#### Implementation

```bash
ls /etc > /dev/null
echo $?
```

```bash
ls /nonexistent-directory 2> /dev/null
echo $?
```

```bash
cat /dev/null
echo $?
```

#### Observed Results

| Command | Visible Output | Exit Status |
|---|---|---:|
| `ls /etc > /dev/null` | None | 0 |
| `ls /nonexistent-directory 2> /dev/null` | None | 2 |
| `cat /dev/null` | None | 0 |

#### Verification

Suppressing diagnostic output did not change the failed command's exit status.

**Result:** Passed.

### Final Verification

#### Interactive Input

```bash
read -r -p "Enter your name: " STUDENT
```

Enter a value, then execute:

```bash
printf 'Student: %s\n' "$STUDENT"
```

#### Standard Error Independence

```bash
echo "Diagnostic message" >&2
echo $?
```

#### File Truncation

```bash
cd ~/rhcsa-labs/standard-streams
ls -l output.txt errors.txt
wc -c output.txt
```

#### Restore Lab E Results

```bash
ls /etc/hostname /nonexistent-directory > output.txt 2> errors.txt
echo $?
cat output.txt
cat errors.txt
```

#### Verify Final Lab Structure

```bash
ls -lh ~/rhcsa-labs/standard-streams
cd ~
```

Final verification completion was reported by the learner.

### Expected Lab Directory Structure

```text
standard-streams/
├── errors.txt
├── input.txt
└── output.txt
```

### Practical Evidence

| Evidence | Screenshot Filename |
|---|---|
| Standard file descriptors | 25-standard-file-descriptors.png |
| Interactive standard input | 26-standard-input.png |
| Output and error separation | 27-output-error-separation.png |
| Input from a file | 28-file-standard-input.png |
| Output suppression | 29-dev-null-verification.png |

Screenshot collection remains pending.

### Guided Lab Summary

| Lab | Result |
|---|---|
| A — File descriptor inspection | Passed |
| B — Interactive input | Passed after correction |
| C — Standard output | Passed |
| D — Standard error | Passed |
| E — Stream separation | Passed |
| F — File-based input | Passed |
| G — Output suppression | Passed |

**Total:** 7 of 7 guided labs complete.

**Mastery:** L2.

Independent implementation and formal assessments remain pending.

## Lesson 01.2.7 — Redirection and Pipes

**Environment:** Server A — RHEL 10.3.

**Lab directory:** `~/rhcsa-labs/redirection-pipes`.

**Status:** Guided implementation complete — self-reported.

**Starting mastery:** L0.

**Current mastery:** L2 — Provisional.

### Lab Objectives

- Configure standard input and output redirection.
- Distinguish overwrite and append operations.
- Redirect standard error independently.
- Combine standard output and standard error.
- Understand redirection execution order.
- Construct multistage pipelines.
- Save and display command output using `tee`.
- Detect pipeline failures.
- Prevent accidental file overwrites.

### Lab A — Prepare the Practice Environment

#### Objective

Create an isolated directory structure for redirection and pipeline exercises.

#### Implementation

```bash
mkdir -p ~/rhcsa-labs/redirection-pipes/{reports,logs,data}

cd ~/rhcsa-labs/redirection-pipes

pwd

ls -R
```

#### Expected Directory Structure

```text
redirection-pipes/
├── data/
├── logs/
└── reports/
```

#### Conclusion

An isolated practice environment allows experimentation without modifying important system files.

**Status:** Complete — self-reported.

### Lab B — Overwrite and Append Redirection

#### Objective

Understand how overwrite and append operators affect existing file contents.

#### Implementation

```bash
echo "First report" > reports/report.txt

cat reports/report.txt

echo "Second report" > reports/report.txt

cat reports/report.txt

echo "Third report" >> reports/report.txt

echo "Fourth report" >> reports/report.txt

cat reports/report.txt

wc -l reports/report.txt
```

#### Expected Result

```text
Second report
Third report
Fourth report
```

Expected line count:

```text
3 reports/report.txt
```

#### Verification

| Operation | Expected Behavior |
|---|---|
| Initial `>` | Create destination file |
| Second `>` | Replace existing contents |
| First `>>` | Append information |
| Second `>>` | Preserve and append information |
| `wc -l` | Confirm three lines |

#### Conclusion

Overwrite redirection truncates existing file contents, while append redirection preserves existing information.

**Status:** Complete — self-reported.

### Lab C — Standard Input Redirection

#### Objective

Redirect file contents into a command through standard input.

#### Implementation

```bash
printf 'Linux\nBash\nRHCSA\nDocker\nAWS\n' > data/tools.txt

cat data/tools.txt

sort < data/tools.txt

sort < data/tools.txt > reports/sorted-tools.txt

cat reports/sorted-tools.txt

wc -l < data/tools.txt
```

#### Expected Sorted Output

```text
AWS
Bash
Docker
Linux
RHCSA
```

Expected line count:

```text
5
```

#### Verify Original Input

```bash
cat data/tools.txt
```

Expected contents:

```text
Linux
Bash
RHCSA
Docker
AWS
```

#### Conclusion

Input redirection connects an existing file to standard input without modifying the original file when a separate output destination is used.

**Status:** Complete — self-reported.

### Lab D — Separate and Combine Output Streams

#### Objective

Redirect standard output and standard error independently and combine both streams when required.

#### Separate Output Streams

```bash
ls /etc/hostname /missing-directory > reports/results.txt 2> logs/errors.log

echo $?

cat reports/results.txt

cat logs/errors.log
```

#### Expected Standard Output

```text
/etc/hostname
```

#### Expected Standard Error

```text
ls: cannot access '/missing-directory': No such file or directory
```

Expected exit status:

```text
2
```

#### Append Diagnostic Messages

```bash
ls /another-missing-directory 2>> logs/errors.log

cat logs/errors.log
```

The error log should contain both diagnostic messages.

#### Combine Standard Output and Standard Error

```bash
ls /etc/hostname /missing-directory > logs/combined.log 2>&1

cat logs/combined.log
```

#### Bash Shorthand

```bash
ls /etc/hostname /missing-directory &> logs/combined-short.log

cat logs/combined-short.log
```

#### Verification

```bash
wc -l reports/results.txt

wc -l logs/errors.log

wc -l logs/combined.log

diff logs/combined.log logs/combined-short.log
```

Expected results:

| File | Expected Lines |
|---|---:|
| `results.txt` | 1 |
| `errors.log` | 2 |
| `combined.log` | 2 |
| `combined-short.log` | 2 |

The combined log files should contain equivalent output.

#### Conclusion

Standard output and standard error can be managed independently or combined through file descriptor duplication.

**Status:** Complete — self-reported.

### Lab E — Redirection Execution Order

#### Objective

Demonstrate how the order of redirection operators affects final output destinations.

#### Implementation A

```bash
ls /etc/hostname /missing-directory > reports/order-a.txt 2>&1

cat reports/order-a.txt
```

Expected behavior:

- Standard output is redirected to the file.
- Standard error is duplicated onto the redirected stdout destination.
- Both streams are stored in the file.

#### Implementation B

```bash
ls /etc/hostname /missing-directory 2>&1 > reports/order-b.txt

cat reports/order-b.txt
```

Expected behavior:

- Standard error is duplicated onto the original stdout destination.
- Standard output is subsequently redirected to the file.
- The diagnostic message remains visible in the terminal.

#### Verification

```bash
wc -l reports/order-a.txt reports/order-b.txt

diff -u reports/order-a.txt reports/order-b.txt
```

#### Expected Results

| File | Expected Lines |
|---|---:|
| `order-a.txt` | 2 |
| `order-b.txt` | 1 |

#### Conclusion

Bash processes redirections from left to right. File descriptor duplication uses the current destination rather than establishing a permanent relationship.

**Status:** Complete — self-reported.

### Lab F — Construct Linux Pipelines

#### Objective

Connect multiple Linux commands into data-processing workflows.

#### Basic Pipelines

```bash
ls /etc | wc -l

head -n 5 /etc/passwd | wc -l
```

The second pipeline should produce:

```text
5
```

#### Multistage Pipeline

```bash
printf 'Linux\nBash\nLinux\nRHCSA\nBash\n' | sort | uniq -c
```

Expected output:

```text
      2 Bash
      2 Linux
      1 RHCSA
```

#### Create a Practice Dataset

```bash
printf 'Linux\nBash\nLinux\nRHCSA\nBash\nDocker\n' > data/skills.txt
```

#### Process the Dataset

```bash
sort data/skills.txt | uniq -c
```

#### Save the Results

```bash
sort data/skills.txt | uniq -c > reports/skill-counts.txt

cat reports/skill-counts.txt
```

Expected output:

```text
      2 Bash
      1 Docker
      2 Linux
      1 RHCSA
```

#### Compare Pipeline Stream Behavior

```bash
ls /etc/hostname /missing-directory | wc -l

ls /etc/hostname /missing-directory |& wc -l
```

| Pipeline | Expected Count |
|---|---:|
| Standard output only | 1 |
| Standard output and error | 2 |

The first pipeline displays the diagnostic message separately in the terminal.

#### Conclusion

Pipelines allow independent utilities to cooperate through standard streams and kernel-managed communication channels.

**Status:** Complete — self-reported.

### Lab G — Display and Save Output Using tee

#### Objective

Use `tee` to display command output while simultaneously saving it to files.

#### Implementation

```bash
hostname | tee reports/hostname.txt

cat reports/hostname.txt

date | tee -a reports/hostname.txt

cat reports/hostname.txt
```

#### Generate System Resource Reports

```bash
df -h | tee reports/disk-usage.txt

free -h | tee reports/memory-usage.txt
```

#### Multistage Pipeline with tee

```bash
sort data/skills.txt | uniq -c | tee reports/skills-summary.txt
```

#### Verification

```bash
ls -lh reports/

cat reports/hostname.txt

cat reports/disk-usage.txt

cat reports/memory-usage.txt

cat reports/skills-summary.txt

diff reports/skill-counts.txt reports/skills-summary.txt
```

The two skill summary files should contain identical results.

#### Conclusion

The `tee` command supports simultaneous terminal monitoring and persistent report generation.

**Status:** Complete — self-reported.

### Lab H — Pipeline Failure Detection

#### Objective

Understand default pipeline exit statuses, inspect individual command results and enable improved failure detection.

#### Start a Temporary Shell

```bash
bash

set +o pipefail
```

#### Default Pipeline Behavior

```bash
ls /missing-directory | wc -l

echo $?
```

Expected pipeline exit status:

```text
0
```

The first command fails, but the final command succeeds.

#### Inspect Individual Exit Statuses

```bash
ls /missing-directory | wc -l

echo "${PIPESTATUS[@]}"
```

Expected result:

```text
2 0
```

#### Enable Pipefail

```bash
set -o pipefail

ls /missing-directory | wc -l

echo $?
```

Expected pipeline exit status:

```text
2
```

#### Verify Successful Pipeline Execution

```bash
printf 'Linux\nBash\n' | wc -l

echo $?
```

Expected line count:

```text
2
```

Expected exit status:

```text
0
```

#### Exit Temporary Shell

```bash
exit
```

#### Expected Results Summary

| Verification | Expected Result |
|---|---|
| Failed `ls` command | 2 |
| Successful `wc` command | 0 |
| Default pipeline status | 0 |
| PIPESTATUS array | 2 0 |
| Pipeline status with pipefail | 2 |
| Successful pipeline status | 0 |

#### Conclusion

The default pipeline exit status can conceal earlier failures. Bash provides `PIPESTATUS` and `pipefail` to improve failure detection.

**Status:** Complete — self-reported.

### Lab I — Prevent Accidental File Overwriting

#### Objective

Use Bash noclobber protection to prevent unintended file truncation.

#### Start a Temporary Shell

```bash
bash

echo "Important information" > reports/protected.txt

set -o noclobber
```

#### Attempt an Overwrite

```bash
echo "Replacement information" > reports/protected.txt
```

Expected behavior:

Bash refuses to overwrite the existing regular file.

#### Verify Original Contents

```bash
cat reports/protected.txt
```

Expected output:

```text
Important information
```

#### Append Additional Information

```bash
echo "Additional information" >> reports/protected.txt

cat reports/protected.txt
```

Expected output:

```text
Important information
Additional information
```

#### Explicitly Override Protection

```bash
echo "Authorized replacement" >| reports/protected.txt

cat reports/protected.txt
```

Expected output:

```text
Authorized replacement
```

#### Exit Temporary Shell

```bash
exit
```

#### Conclusion

Noclobber reduces accidental overwriting of existing regular files through shell output redirection while allowing append operations and intentional overrides.

**Status:** Complete — self-reported.

### Final Verification

Execute the following commands to inspect the completed practice environment:

```bash
cd ~/rhcsa-labs/redirection-pipes

ls -R

cat reports/report.txt

cat reports/sorted-tools.txt

cat reports/skill-counts.txt

cat reports/skills-summary.txt

wc -l reports/order-a.txt reports/order-b.txt

diff reports/skill-counts.txt reports/skills-summary.txt

cat reports/protected.txt

set -o | grep -E 'pipefail|noclobber'

cd ~
```

The temporary shell option changes should not affect the original shell configuration.

### Expected Core Practice Directory Structure

```text
redirection-pipes/
├── data/
│   ├── skills.txt
│   └── tools.txt
├── logs/
│   ├── combined-short.log
│   ├── combined.log
│   └── errors.log
└── reports/
    ├── disk-usage.txt
    ├── hostname.txt
    ├── memory-usage.txt
    ├── order-a.txt
    ├── order-b.txt
    ├── protected.txt
    ├── report.txt
    ├── results.txt
    ├── skill-counts.txt
    ├── skills-summary.txt
    └── sorted-tools.txt
```

Additional files may exist following the troubleshooting exercises.

### Guided Lab Results

| Lab | Objective | Status |
|---|---|---|
| A | Prepare practice environment | Complete — Self-reported |
| B | Overwrite and append redirection | Complete — Self-reported |
| C | Standard input redirection | Complete — Self-reported |
| D | Separate and combine streams | Complete — Self-reported |
| E | Redirection execution order | Complete — Self-reported |
| F | Construct Linux pipelines | Complete — Self-reported |
| G | Use tee | Complete — Self-reported |
| H | Pipeline failure detection | Complete — Self-reported |
| I | Noclobber protection | Complete — Self-reported |

**Guided lab completion:** 9 of 9 reported complete.

**Terminal output verification:** Pending.

### Practical Evidence

The following screenshots are planned for the practical evidence directory.

| Screenshot | Description | Status |
|---|---|---|
| `30-overwrite-append-redirection.png` | Overwrite and append operations | Deferred |
| `31-standard-input-redirection.png` | File-based standard input | Deferred |
| `32-output-stream-separation.png` | Separate and combined streams | Deferred |
| `33-redirection-execution-order.png` | Left-to-right redirection behavior | Deferred |
| `34-multistage-pipelines.png` | Multistage command processing | Deferred |
| `35-tee-system-reports.png` | Simultaneous output and report generation | Deferred |
| `36-pipeline-failure-detection.png` | PIPESTATUS and pipefail verification | Deferred |
| `37-noclobber-protection.png` | Overwrite protection and explicit override | Deferred |

### Completion Checklist

- [x] Prepare isolated practice environment.
- [x] Practice overwrite redirection.
- [x] Practice append redirection.
- [x] Practice standard input redirection.
- [x] Separate standard output and standard error.
- [x] Combine output streams.
- [x] Practice redirection execution order.
- [x] Construct multistage pipelines.
- [x] Generate reports using tee.
- [x] Practice individual pipeline status inspection.
- [x] Practice pipefail.
- [x] Practice noclobber protection.
- [ ] Review terminal output.
- [ ] Complete independent implementation assessment.
- [ ] Complete formal troubleshooting assessment.
- [ ] Collect practical screenshots.

### Mastery Status

**Current mastery:** L2 — Guided implementation reported complete.

**Target mastery:** L4.

Independent implementation, terminal evidence review and formal troubleshooting assessments remain pending.