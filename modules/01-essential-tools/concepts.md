# Module 01 — Essential Tools: Technical Concepts

## Lesson 01.1 — Introduction to Linux and System Administration

### Operating System

An operating system manages hardware resources and provides an execution environment for applications.

Its primary responsibilities include process management, memory management, storage management, networking, device management, and security enforcement.

### Linux Kernel

The Linux kernel is the central component responsible for managing hardware resources and providing system services.

Applications request kernel services through system calls.

### Linux Distribution

A Linux distribution combines the Linux kernel with system libraries, utilities, services, package management tools, and configuration mechanisms.

Red Hat Enterprise Linux is an enterprise Linux distribution designed for reliable and secure infrastructure.

### User Space and Kernel Space

User space is the execution environment for ordinary applications and system utilities.

Kernel space is the privileged execution environment responsible for hardware management, resource allocation, and security enforcement.

System calls provide a controlled interface between applications and the kernel.

### Linux System Administration

Linux system administration involves configuring, operating, maintaining, securing, and troubleshooting Linux systems.

Core responsibilities include:

- User and group management.
- Software management.
- Storage and filesystem management.
- Network configuration.
- Service management.
- Security enforcement.
- Automation and monitoring.
- Troubleshooting and recovery.

### Process Management

A process is a running instance of a program.

Each process has a process identifier (PID) and normally has a parent process identified by its parent process identifier (PPID).

Systemd operates as PID 1 during normal RHEL boot and manages system initialization and services.

### Memory Management

Linux manages physical memory, application memory allocation, filesystem caching, and swap space.

Swap provides disk-backed storage for memory pages when required.

Available memory is a useful indicator of how much memory can be allocated to additional applications without swapping.

### User Identity

Linux identifies users and groups through numerical identifiers:

- UID: User identifier.
- GID: Group identifier.
- Supplementary groups: Additional group memberships.

The wheel group normally provides administrative access through sudo on RHEL.

### System Inspection Commands

| Command | Purpose |
|---|---|
| `cat /etc/redhat-release` | Identify distribution version |
| `uname -r` | Identify kernel release |
| `hostnamectl` | Inspect system identity |
| `whoami` | Identify effective username |
| `id` | Inspect user and group identifiers |
| `lscpu` | Inspect CPU architecture |
| `free -h` | Inspect memory and swap |
| `lsblk` | Inspect block storage devices |
| `ps -ef` | Inspect running processes |
| `command -v` | Identify command resolution |

### Lab Environment Observations

| Component | Observed configuration |
|---|---|
| Operating system | RHEL 10.3 |
| Kernel | 6.12.0-264.14.1.el10_3.x86_64 |
| Hostname | servera.lab.example.com |
| Virtual CPUs | 2 |
| Usable memory | 1.6 GiB |
| Operating system disk | 20 GB |
| Additional storage | 2 GB |
| Swap | 2 GiB |
| Storage management | LVM |
| Desktop environment | GNOME |
| Virtualization | VMware |

### Troubleshooting Observations

Incorrect command spelling caused Bash to report command-not-found errors.

The commands were corrected and successfully executed.

### Key Takeaways

- The Linux kernel and Linux distribution are different components.
- Applications communicate with the kernel through system calls.
- Linux uses numerical identifiers for users, groups, and processes.
- System resources can be inspected using standard Linux utilities.
- Understanding command output is essential for effective system administration.
- Storage devices must be identified before modifying their configuration.

## Lesson 01.2.1 — Kernel, Shell, Terminal and Command Execution

### Learning Objectives

- Understand the relationship between the terminal, shell, and kernel.
- Understand Linux command structure and execution.
- Distinguish built-in commands, external commands, and aliases.
- Understand environment variables and PATH.
- Interpret command exit statuses.
- Understand parent and child process relationships.
- Troubleshoot command resolution failures.

### Terminal

A terminal provides a text-based interface through which users interact with command-line programs.

The terminal accepts user input and displays program output. It does not interpret shell commands itself.

### Shell

A shell is a command interpreter that allows users to interact with the operating system.

Bash (Bourne Again Shell) provides capabilities including:

- Command interpretation.
- Variable management.
- Command execution.
- Input and output redirection.
- Command history.
- Scripting and automation.
- Conditional execution.

### Kernel

The Linux kernel manages hardware resources and provides services to applications through system calls.

The kernel is responsible for process scheduling, memory management, filesystem access, networking, device management, and security enforcement.

### Command Execution Architecture

```text
User
  |
Terminal
  |
Shell (Bash)
  |
Executable Program
  |
System Calls
  |
Linux Kernel
  |
Hardware
```

For shell built-in commands, Bash performs the operation internally without launching a separate executable.

### Shell Prompt

The Server A shell prompt is:

```text
lab-servera@servera:~$
```

| Component | Meaning |
|---|---|
| lab-servera | Current username |
| servera | Short hostname |
| ~ | Current user's home directory |
| $ | Conventional regular-user prompt |
| # | Conventional root-user prompt |

The prompt is customizable and should not be treated as authoritative proof of user privileges.

### Linux Command Structure

The general command syntax is:

```bash
command [options] [arguments]
```

Example:

```bash
ls -l /etc
```

- Command: `ls`
- Option: `-l`
- Argument: `/etc`

Options modify command behavior, while arguments specify the resources or values on which the command operates.

### Command Types

| Type | Description | Example |
|---|---|---|
| Built-in | Implemented internally by the shell | `cd` |
| External | Executable program stored on the filesystem | `ls` |
| Alias | Alternative name or command expansion | `ls --color=auto` |
| Function | Named collection of shell instructions | Custom function |
| Reserved word | Component of shell language syntax | `if` |

Some commands, including `echo`, `pwd`, and `cd`, may have both built-in and external implementations.

### Built-in vs. External Commands

A built-in command executes directly within the shell.

An external command normally executes as a separate child process.

The `cd` command is implemented as a shell built-in because an external process cannot directly change its parent shell's working directory.

Each process maintains its own working directory and execution environment.

### Command Resolution

Bash resolves commands through mechanisms including:

1. Alias expansion.
2. Shell function lookup.
3. Built-in command lookup.
4. Cached executable locations.
5. PATH directory searching.

If an explicit executable path is provided, PATH searching is unnecessary.

For example:

```bash
ls /tmp
/usr/bin/ls /tmp
```

Both commands can execute the same program, although the first may also involve alias expansion.

### Command Inspection Utilities

| Command | Purpose |
|---|---|
| `type ls` | Identify how Bash interprets a command |
| `type -a ls` | Display all available command definitions |
| `command -v ls` | Identify command resolution |
| `type -P ls` | Search PATH for an external executable |

Observed Server A configuration:

```text
ls is aliased to `ls --color=auto'
ls is /usr/bin/ls
```

### Environment Variables

Environment variables are exported named values that provide configuration information to processes.

Child processes inherit exported environment variables from their parent process.

| Variable | Purpose |
|---|---|
| HOME | User home directory |
| USER | Username |
| SHELL | Configured login shell |
| PATH | Executable search directories |
| LANG | Locale configuration |
| TERM | Terminal capabilities |

Observed Server A values:

| Variable | Value |
|---|---|
| HOME | /home/lab-servera |
| USER | lab-servera |
| SHELL | /bin/bash |
| LANG | en_US.UTF-8 |
| TERM | xterm-256color |

Environment variables can be inspected using:

```bash
echo "$HOME"
printenv HOME
```

### PATH Environment Variable

PATH contains a colon-separated list of directories searched when resolving external commands.

Server A PATH configuration:

```text
/home/lab-servera/.local/bin:/home/lab-servera/bin:/usr/local/bin:/usr/local/sbin:/usr/bin:/usr/sbin
```

Directories are normally searched from left to right.

An incorrect PATH configuration can prevent Bash from locating installed executable programs.

An absolute executable path bypasses PATH searching.

### Parent and Child Processes

Each process has a process identifier (PID) and a parent process identifier (PPID).

Observed Bash process:

| Attribute | Value |
|---|---|
| PID | 4049 |
| PPID | 3992 |
| Executable | /usr/bin/bash |
| Terminal | /dev/pts/0 |

Useful inspection commands:

```bash
echo $$
echo $PPID
echo $SHLVL
tty
ps -p $$ -o pid,ppid,comm,args
```

Process identifiers are specific to the current running session and may change.

### Subshell Environment Isolation

Starting another Bash instance creates a child shell.

Changes to environment variables inside the child shell do not directly modify the parent shell's environment.

Exiting the child shell returns control to the parent shell.

This provides a safe environment for temporary configuration experiments.

### Aliases

An alias provides a convenient alternative name or expansion for a command.

```bash
alias labinfo='hostnamectl'
labinfo
type labinfo
unalias labinfo
```

An interactively created alias is temporary unless it is defined in a persistent shell configuration file.

### Exit Status

A completed command returns an exit status indicating its result.

Bash exposes the most recent exit status through the special parameter `$?`.

```bash
ls /etc
echo $?
```

| Exit status | Meaning |
|---|---|
| 0 | Successful execution |
| 1 | General failure or command-specific condition |
| 2 | Serious error reported by GNU ls |
| 126 | Command found but could not be executed |
| 127 | Command not found |
| 130 | Conventional status for interruption by SIGINT |

Nonzero exit statuses must be interpreted according to the specific command.

When a process terminates because of a signal, Bash conventionally reports 128 plus the signal number.

SIGINT has signal number 2:

```text
128 + 2 = 130
```

### Key Takeaways

- The terminal provides an interface, while Bash interprets commands.
- External commands are executable programs stored on the filesystem.
- Built-in commands execute internally within the shell.
- PATH controls external executable searching.
- Aliases modify command interpretation.
- Child processes inherit exported environment variables.
- Child shell environment changes do not directly affect parent shells.
- Exit statuses support troubleshooting and automation.
- Understanding command resolution is essential for Linux system administration.

## Lesson 01.2.2 — Linux Filesystem Hierarchy

### Learning Objectives

- Understand the relationship between storage devices, filesystems, directories, and mount points.
- Understand the Linux Filesystem Hierarchy Standard.
- Identify the responsibilities of major Linux directories.
- Distinguish persistent and virtual filesystems.
- Inspect storage devices and mounted filesystems.
- Understand the organization of system configuration, application data, and executable programs.

### Filesystem Definition

A filesystem provides a mechanism for organizing, storing, managing, and retrieving data.

A storage device provides storage capacity, while a filesystem defines how files, directories, metadata, and storage allocation are managed.

### Storage Architecture

```text
Storage Device
    |
Partition
    |
Optional Logical Volume
    |
Filesystem
    |
Mount Point
    |
Files and Directories
```

### Linux Filesystem Hierarchy

Linux organizes accessible files and directories into a unified tree beginning at the root directory `/`.

The Filesystem Hierarchy Standard provides conventions for organizing system resources according to their responsibilities.

### Essential Directories

| Directory | Responsibility |
|---|---|
| / | Root of the directory hierarchy |
| /etc | System-wide configuration |
| /usr/bin | General executable programs |
| /usr/sbin | System administration programs |
| /usr/lib | Libraries and supporting files |
| /usr/share | Shared resources |
| /usr/local | Locally installed software |
| /home | Regular user home directories |
| /root | Root user's home directory |
| /var/log | System and application logs |
| /var/lib | Persistent application state |
| /var/cache | Cached application data |
| /var/spool | Queued work |
| /boot | Boot resources |
| /dev | Device interfaces |
| /proc | Process and kernel information |
| /sys | Kernel objects and device information |
| /run | Runtime service data |
| /tmp | Temporary files |
| /var/tmp | Temporary files generally retained across reboots |
| /opt | Optional application software |
| /mnt | Temporary mount locations |
| /media | Conventional removable media locations |
| /srv | Data provided by system services |

### System Configuration

Important configuration files include:

| File | Purpose |
|---|---|
| /etc/hostname | Persistent hostname configuration |
| /etc/hosts | Local hostname resolution |
| /etc/passwd | User account information |
| /etc/group | Group information |
| /etc/shadow | Protected password information |
| /etc/fstab | Persistent mount and swap configuration |

### Merged /usr Architecture

Modern RHEL uses symbolic links for several traditional system directories.

```text
/bin   -> usr/bin
/sbin  -> usr/sbin
/lib   -> usr/lib
/lib64 -> usr/lib64
```

This maintains compatibility with traditional executable and library paths.

Verification:

```bash
ls -ld /bin /sbin /lib /lib64
readlink -f /bin/bash
readlink -f /usr/bin/bash
```

Both Bash paths resolve to `/usr/bin/bash` on Server A.

### Device Files

Linux exposes many device interfaces through special files under `/dev`.

Block devices provide access to addressable storage blocks. Character devices provide device-specific interfaces, commonly involving streams of data.

| File type indicator | Meaning |
|---|---|
| - | Regular file |
| d | Directory |
| l | Symbolic link |
| b | Block device |
| c | Character device |
| s | Socket |
| p | Named pipe |

### Virtual Filesystems

Virtual filesystems expose kernel and runtime information through filesystem interfaces.

| Filesystem | Mount point | Responsibility |
|---|---|---|
| proc | /proc | Process and kernel information |
| sysfs | /sys | Kernel objects and device information |
| tmpfs | /run | Volatile runtime storage |
| devtmpfs | /dev | Runtime device interfaces |

### Process Information

The `/proc` filesystem provides information about running processes.

```bash
echo $$
cat /proc/$$/status
```

Process information includes identifiers, process state, user identities, group identities, and permission creation masks.

### Memory Information

The kernel exposes memory information through `/proc/meminfo`.

```bash
head -n 10 /proc/meminfo
```

MemFree represents completely unused memory, while MemAvailable estimates memory available for new applications without requiring swapping.

### Mount Points

A mount point is a directory through which a filesystem becomes accessible within the Linux directory hierarchy.

Multiple storage devices and virtual filesystems can be accessed through a unified directory tree.

### Persistent Mount Configuration

The `/etc/fstab` file defines persistent filesystem mount and swap configuration.

Filesystem UUIDs provide stable identifiers that are generally independent of device naming changes.

### Server A Storage Architecture

```text
/dev/nvme0n1
├── nvme0n1p1 -> VFAT -> /boot/efi
├── nvme0n1p2 -> XFS  -> /boot
└── nvme0n1p3 -> LVM
    ├── rhel-root -> XFS -> /
    └── rhel-swap -> Swap

/dev/sda -> No filesystem reported
/dev/sr0 -> ISO9660 -> Installation media
```

### Storage Inspection Commands

| Command | Purpose |
|---|---|
| lsblk | Inspect block devices |
| lsblk -f | Inspect filesystem information |
| df -hT | Inspect mounted filesystem capacity and type |
| findmnt | Inspect mount relationships |
| du -sh | Estimate directory storage usage |

### Application Deployment Example

An application deployed on Linux may use the following directory organization:

| Resource | Example location |
|---|---|
| Application code | /opt/expense-tracker |
| Configuration | /etc/expense-tracker |
| Persistent data | /var/lib/expense-tracker |
| Logs | /var/log/expense-tracker |
| Runtime resources | /run/expense-tracker |
| Service configuration | /etc/systemd/system/expense-tracker.service |

This is an example convention rather than a mandatory application layout.

### Key Takeaways

- Linux presents multiple filesystems through one unified directory hierarchy.
- System configuration and application data have separate conventional locations.
- Device files provide interfaces to physical and virtual devices.
- Virtual filesystems expose information maintained by the kernel.
- Mount points connect filesystems to the directory hierarchy.
- Persistent mount configuration is maintained in `/etc/fstab`.
- Understanding filesystem organization is essential for system administration, application deployment, and troubleshooting.