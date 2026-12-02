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