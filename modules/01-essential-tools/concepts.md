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

## Lesson 01.2.3 — Command Structure and Execution

### Learning Objectives

- Understand command structure, options, and arguments.
- Understand how Bash processes command input.
- Apply quoting and escaping correctly.
- Understand shell expansion mechanisms.
- Execute commands conditionally.
- Handle filenames containing special characters.
- Discover command syntax using local documentation.

### Command Structure

The general Linux command syntax is:

```bash
command [options] [arguments]
```

Example:

```bash
ls -lh /var/log
```

The command identifies the operation, options modify its behavior, and arguments provide input or identify target resources.

### Command Options

Short options generally begin with a single hyphen. Long options commonly begin with two hyphens.

```bash
ls -lah
ls -l --all --human-readable
```

Some options require additional values.

```bash
head -n 5 /etc/passwd
head --lines=5 /etc/passwd
```

The executable determines the meaning and validity of its options and arguments.

### Shell Command Processing

Bash performs several operations before executing a command:

1. Parse command input.
2. Process quoting and expansions.
3. Prepare command arguments and redirections.
4. Resolve the command.
5. Execute the command.
6. Receive its exit status.

External programs receive command-line arguments through an argument vector.

### Quoting and Escaping

| Syntax | Behavior |
|---|---|
| `$VARIABLE` | Variable expansion, potentially followed by word splitting and pathname expansion |
| `"$VARIABLE"` | Variable expansion without word splitting or pathname expansion |
| `'$VARIABLE'` | Literal text |
| `\$VARIABLE` | Escaped dollar sign |

Example:

```bash
PROJECT="Expense Tracker API"

printf '<%s>\n' $PROJECT
printf '<%s>\n' "$PROJECT"
```

The unquoted expansion produces three arguments, while the quoted expansion produces one argument.

### Shell Expansion

| Expansion | Example | Purpose |
|---|---|---|
| Parameter | `$HOME` | Retrieve a variable value |
| Tilde | `~` | Resolve a home directory |
| Pathname | `file*.txt` | Match existing filesystem paths |
| Brace | `file{1..5}.txt` | Generate multiple strings |
| Command substitution | `$(whoami)` | Substitute command output |
| Arithmetic | `$((25 + 15))` | Evaluate arithmetic expressions |

### Pathname Expansion

Bash supports wildcard patterns for matching filesystem paths.

| Pattern | Meaning |
|---|---|
| `*` | Zero or more characters |
| `?` | Exactly one character |
| `[abc]` | One character from the specified set |
| `[1-3]` | One character from the specified range |

Pathname expansion differs from regular expressions.

Quoting a pathname pattern prevents Bash from expanding it.

### Brace Expansion

Brace expansion generates multiple strings independently of whether matching files exist.

```bash
echo file{1,2,3}
echo server{1..5}
```

Whitespace affects the words to which brace expansion applies.

```bash
echo file {1,2,3}
echo file{1,2,3}
```

These commands produce different results.

### Command Substitution

Command substitution executes a command and substitutes its standard output, with trailing newlines removed.

```bash
echo "Current user: $(whoami)"
echo "Current directory: $(pwd)"
```

### Arithmetic Expansion

Bash supports integer arithmetic through arithmetic expansion.

```bash
echo $((25 + 15))
```

Expected result:

```text
40
```

### Conditional Command Execution

| Operator | Behavior |
|---|---|
| `;` | Execute commands sequentially regardless of exit status |
| `&&` | Execute the next command if the previous command succeeds |
| `\|\|` | Execute the next command if the previous command fails |

Examples:

```bash
whoami; hostname; pwd
ls /etc > /dev/null && echo "Success"
ls /nonexistent-directory || echo "Operation failed"
```

Conditional execution depends on command exit statuses.

### Special Filenames

Filenames containing spaces must be handled using appropriate quoting or escaping.

```bash
ls "monthly report.txt"
ls monthly\ report.txt
```

Filenames beginning with a hyphen can be handled using the option terminator or an explicit relative path.

```bash
ls -- -report.txt
ls ./-report.txt
```

### Secondary Shell Prompt

Bash displays its secondary prompt when additional input is required to complete a command.

The prompt is controlled by the PS2 variable.

Common causes include unclosed quotes, incomplete command substitutions, and unfinished shell statements.

Ctrl+C can cancel incomplete interactive input.

### Local Documentation

| Command | Purpose |
|---|---|
| `ls --help` | Display command usage and options |
| `man ls` | Display the manual page |
| `help cd` | Display Bash built-in documentation |
| `whatis ls` | Display a short command description |
| `info` | Access detailed GNU documentation |

### Key Takeaways

- Bash prepares command arguments, while programs interpret their meaning.
- Quoting controls expansion and argument boundaries.
- Shell expansion supports efficient command construction.
- Conditional operators depend on exit statuses.
- Filename spelling and quoting are separate concerns.
- Local documentation reduces reliance on memorization.
- Correct command syntax is fundamental to reliable system administration and automation.

## Lesson 01.2.4 — Absolute and Relative Paths

### Learning Objectives

- Understand filesystem paths and path resolution.
- Distinguish absolute and relative paths.
- Navigate the Linux directory hierarchy.
- Understand logical and physical paths.
- Use path inspection utilities.
- Troubleshoot path-related errors.

### Filesystem Paths

A filesystem path identifies the location of a resource within the Linux directory hierarchy.

### Current Working Directory

Every process has a current working directory that provides the starting point for relative path resolution.

```bash
pwd
echo "$PWD"
```

The cd built-in changes the current shell's working directory.

### Absolute Paths

An absolute path begins at the root directory and does not depend on the current working directory.

```bash
cat /etc/hostname
ls /var/log
```

Absolute paths are useful for system administration, scheduled tasks, service configuration, and automation.

### Relative Paths

A relative path is resolved from the current working directory.

```bash
cd /etc
cat hostname
cat ./hostname
```

### Special Path Components

| Component | Purpose |
|---|---|
| / | Root directory or path separator |
| . | Current directory |
| .. | Parent directory |
| ~ | Bash home directory expansion |
| cd - | Return to the previous working directory |

### Working Directory Variables

| Variable | Purpose |
|---|---|
| HOME | User's home directory |
| PWD | Current logical working directory |
| OLDPWD | Previous working directory |

### Path Inspection Utilities

| Command | Purpose |
|---|---|
| pwd | Display the working directory |
| cd | Change the working directory |
| realpath | Resolve a canonical absolute path |
| basename | Extract the final path component |
| dirname | Extract the directory portion |
| readlink -f | Canonicalize a path |

### Logical and Physical Paths

Logical paths preserve symbolic link components used during navigation. Physical paths resolve symbolic links.

```bash
cd /bin
pwd -L
pwd -P
```

Expected results on Server A:

```text
/bin
/usr/bin
```

### Virtual Filesystem

The Linux Virtual Filesystem provides a common kernel interface for accessing different filesystem implementations.

During path resolution, the kernel traverses directory components, resolves symbolic links, follows mount points, and checks access permissions.

### Common Path Errors

| Error | Possible cause |
|---|---|
| No such file or directory | Missing or incorrectly specified path |
| Permission denied | Insufficient access permissions |
| Not a directory | A required directory component is a file |
| Too many levels of symbolic links | Circular or excessive symbolic link resolution |

### Key Takeaways

- Absolute paths begin at the root directory.
- Relative paths depend on the current working directory.
- Child processes inherit their parent's working directory.
- Bash performs tilde expansion before command execution.
- Logical and physical paths can differ because of symbolic links.
- Path inspection commands support reliable automation and troubleshooting.

## Lesson 01.2.5 — File and Directory Management

### Learning Objectives

- Understand the relationship between file data, metadata, and inodes.
- Create files and directory hierarchies.
- Copy, move, and rename filesystem resources.
- Understand recursive operations and archive copying.
- Protect files against accidental overwrites.
- Safely remove files and directories.
- Inspect file metadata and timestamps.
- Identify filesystem object types.
- Search directory hierarchies using different conditions.
- Compare files and configuration changes.
- Verify filesystem operations and troubleshoot common errors.

### File and Directory Management

File and directory management refers to the operations used to create, organize, inspect, copy, move, locate, and remove filesystem resources.

These operations are fundamental to Linux system administration, application deployment, configuration management, backup management, and infrastructure automation.

### File Data and Metadata

A regular file consists of two important categories of information.

| Category | Description |
|---|---|
| File data | Actual contents stored within the file |
| Metadata | Information describing the filesystem object |

File metadata includes:

- File type.
- File size.
- Allocated storage blocks.
- Ownership.
- Permissions.
- Inode number.
- Hard link count.
- Access timestamp.
- Modification timestamp.
- Change timestamp.
- Birth timestamp, when supported.
- Security attributes.

### Inodes and Directory Entries

An inode is a filesystem data structure containing metadata and information required to locate file data.

A directory entry associates a filename with an inode.

```text
Directory Entry
    |
    | Filename: report.txt
    |
    v
Inode
    |
    +-- Owner
    +-- Group
    +-- Permissions
    +-- File Size
    +-- Timestamps
    +-- Link Count
    +-- References to File Data
                 |
                 v
              File Data
```

The filename is maintained through a directory entry rather than being stored as the ordinary filename within the inode itself.

Inode numbers identify filesystem objects within a particular filesystem.

Different filesystems can contain identical inode numbers.

### File Management Commands

| Command | Purpose |
|---|---|
| `touch` | Create empty files or update timestamps |
| `mkdir` | Create directories |
| `ls` | List filesystem resources |
| `cp` | Copy files and directories |
| `mv` | Move or rename resources |
| `rm` | Remove files and directories |
| `rmdir` | Remove empty directories |
| `stat` | Display detailed file metadata |
| `file` | Identify filesystem object types |
| `find` | Search directory hierarchies |
| `diff` | Compare textual differences |
| `cmp` | Compare files byte by byte |
| `tree` | Display directory hierarchies |

### File Creation Using touch

The touch command updates file access and modification timestamps.

If the specified file does not exist, touch normally creates an empty regular file.

General syntax:

```bash
touch [OPTIONS] FILE
```

Create an individual file:

```bash
touch report.txt
```

Create multiple files:

```bash
touch report.txt notes.txt backup.txt
```

Create numbered files using brace expansion:

```bash
touch report{1..5}.txt
```

#### Important Options

| Option | Purpose |
|---|---|
| `-a` | Update access time |
| `-m` | Update modification time |
| `-c` | Do not create missing files |
| `-t` | Set a specified timestamp |
| `-r` | Use timestamps from another file |

#### Internal Behavior

When a missing file is created, the filesystem allocates an inode and creates a directory entry.

When touch operates on an existing file, it updates the applicable timestamps without replacing the file contents.

#### Server A Observations

| Property | Initial File | After Writing Content | After touch |
|---|---|---|---|
| File size | 0 bytes | 22 bytes | 22 bytes |
| Inode | 9737470 | 9737470 | 9737470 |
| Permissions | 0644 | 0644 | 0644 |
| Modification time | 19:55:29 | 19:58:23 | 19:59:25 |
| Birth time | 19:55:29 | 19:55:29 | 19:55:29 |

The experiment demonstrated that touch updates timestamps without removing existing data or replacing the inode.

### Directory Creation Using mkdir

The mkdir command creates directories.

General syntax:

```bash
mkdir [OPTIONS] DIRECTORY
```

Create a directory:

```bash
mkdir documents
```

Create multiple directories:

```bash
mkdir documents backups scripts
```

Create nested directories:

```bash
mkdir -p application/config/database
```

The -p option creates missing parent directories and does not report an error when the specified directory already exists as a directory.

Create a directory hierarchy using brace expansion:

```bash
mkdir -pv application/{config,data,logs}
```

Result:

```text
application/
├── config/
├── data/
└── logs/
```

#### Important Options

| Option | Purpose |
|---|---|
| `-p` | Create missing parent directories |
| `-v` | Display created directories |
| `-m` | Set directory permissions |

Directory creation is frequently used when provisioning application environments, backup locations, and service directories.

### Copying Resources Using cp

The cp command creates copies of files and directories.

General syntax:

```bash
cp [OPTIONS] SOURCE DESTINATION
```

Copy an individual file:

```bash
cp report.txt report-backup.txt
```

Copy a file into an existing directory:

```bash
cp report.txt backups/
```

Copy multiple files:

```bash
cp report.txt notes.txt backups/
```

When multiple source files are provided, the destination must be a directory.

### Recursive Copying

Directories contain other filesystem objects.

Recursive copying processes a directory and its nested contents.

```bash
cp -r application application-copy
```

Without an appropriate recursive option, cp normally refuses to copy directories.

### Archive Copying

Archive copying preserves directory structure and file metadata where supported and permitted.

```bash
cp -a application application-backup
```

The archive option is useful when creating backups or transferring application directory structures.

It attempts to preserve attributes including:

- Permissions.
- Ownership.
- Timestamps.
- Symbolic links.
- Hard link relationships.
- Extended attributes.
- Security contexts.

Successful preservation depends on filesystem capabilities and user privileges.

Archive copying is not a replacement for a complete backup strategy.

### Important cp Options

| Option | Purpose |
|---|---|
| `-r` | Recursively copy directories |
| `-R` | Recursively copy directories |
| `-a` | Archive copying |
| `-p` | Preserve mode, ownership, and timestamps |
| `-i` | Prompt before overwriting |
| `-v` | Display copying operations |
| `-f` | Force certain overwrite operations |

### Destination Directory Behavior

The behavior of cp depends on whether the destination directory already exists.

Consider:

```bash
cp -av documents backups/documents-archive
```

If the destination does not exist, cp creates it as a copy of the source directory.

```text
backups/
└── documents-archive/
    ├── notes.txt
    └── report.txt
```

If the destination already exists, cp copies the source directory inside it.

```text
backups/
└── documents-archive/
    ├── documents/
    │   ├── notes.txt
    │   └── report.txt
    ├── notes.txt
    └── report.txt
```

This behavior was observed during the Server A guided implementation when the archive copy command was executed a second time.

To copy only the contents of a source directory into an existing destination, including hidden files, use:

```bash
cp -av documents/. backups/documents-archive/
```

This approach avoids creating an additional source-directory level.

It does not remove obsolete files already present in the destination.

Understanding destination behavior is important when developing repeatable backup scripts and deployment automation.

### Copying and Inode Behavior

An ordinary copy to a new destination creates a separate filesystem object with its own inode.

Observed Server A results:

| Resource | Inode |
|---|---|
| documents/report.txt | 9737470 |
| backups/report-copy.txt | 18338211 |

Conceptual representation:

```text
Original File
report.txt
    |
    v
Inode 9737470
    |
    v
Original File Data


Copied File
report-copy.txt
    |
    v
Inode 18338211
    |
    v
Copied File Data
```

The original file remains available after the copy operation.

### Archive Metadata Preservation

The following modification times were observed during guided implementation.

| Resource | Modification Time |
|---|---|
| Original report | 19:59 |
| Regular copy | 20:00 |
| Archive copy | 19:59 |

The archive copy preserved the original modification time, while the ordinary copy received a newer modification time.

### Moving and Renaming Resources Using mv

The mv command moves or renames files and directories.

General syntax:

```bash
mv [OPTIONS] SOURCE DESTINATION
```

Rename a file:

```bash
mv old.txt new.txt
```

Move a file into a directory:

```bash
mv new.txt documents/
```

Rename a directory:

```bash
mv old-directory new-directory
```

#### Important Options

| Option | Purpose |
|---|---|
| `-i` | Prompt before overwriting |
| `-v` | Display movement operations |
| `-f` | Do not prompt before overwriting |
| `-n` | Do not overwrite existing destinations |

### Moving Within the Same Filesystem

Moving a file within the same filesystem normally changes its directory entry without copying its contents or allocating a new inode.

Observed Server A results:

| File Location | Inode |
|---|---|
| temp/final.txt | 9737600 |
| documents/final.txt | 9737600 |

Conceptual representation:

```text
Before:

temp/final.txt
      |
      v
Inode 9737600


After:

documents/final.txt
      |
      v
Inode 9737600
```

The inode remained unchanged because the operation occurred within the same filesystem.

### Moving Across Filesystems

When the source and destination are located on different filesystems, mv generally performs the equivalent of copying the resource and removing the original after a successful copy.

The destination receives an inode belonging to its own filesystem.

Cross-filesystem movement can require more time and storage activity than movement within a single filesystem.

### Copying Versus Moving

| Characteristic | cp | mv |
|---|---|---|
| Original resource remains | Yes | No |
| Creates a new inode at a new destination | Normally yes | Depends on filesystem |
| Copies file contents | Normally yes | Not required within the same filesystem |
| Renames an existing resource | No | Yes |
| Supports directories | Yes, recursively | Yes |
| Typical purpose | Duplication and backup | Organization and relocation |

### Overwrite Protection

Both cp and mv can replace existing destination files.

Interactive confirmation reduces the risk of accidental overwrites.

```bash
cp -iv source.txt destination.txt
```

```bash
mv -iv source.txt destination.txt
```

Observed Server A behavior:

| Confirmation | Result |
|---|---|
| n | Existing destination preserved |
| y | Destination contents replaced |

Administrators should verify source and destination paths before overwriting configuration files, application data, or backups.

### Removing Resources Using rm

The rm command removes filesystem directory entries.

General syntax:

```bash
rm [OPTIONS] FILE
```

Remove a regular file:

```bash
rm report.txt
```

Remove a file interactively:

```bash
rm -iv report.txt
```

Command-line removal does not normally move files into a graphical recycle bin.

Removing a directory entry does not necessarily release the underlying file storage immediately.

For example, storage may remain allocated while another hard link or an open file descriptor references the file.

### Recursive Removal

The -r option allows rm to remove directories and their nested contents.

```bash
rm -r disposable-directory
```

Interactive recursive removal:

```bash
rm -riv disposable-directory
```

The interactive option requires confirmation of applicable removal prompts.

Declining a prompt or providing an empty response can leave part of the directory hierarchy present.

This behavior was observed and corrected during the Server A guided implementation.

### Important rm Options

| Option | Purpose |
|---|---|
| `-i` | Prompt before removal |
| `-I` | Prompt once for recursive or larger removal operations |
| `-r` | Recursively remove directories |
| `-R` | Recursively remove directories |
| `-v` | Display removed resources |
| `-f` | Ignore nonexistent files and suppress confirmation prompts |

### Safe Removal Workflow

Before removing a resource:

1. Verify the current working directory.
2. Inspect the target path.
3. Identify the resource type.
4. Inspect nested contents when removing directories.
5. Use interactive removal when appropriate.
6. Verify the final filesystem state.

Example:

```bash
pwd

ls -ld temp/remove-demo

ls -R temp/remove-demo

rm -riv temp/remove-demo

test ! -e temp/remove-demo && echo "Removal verified"
```

The final verification command succeeded during the Server A guided implementation.

### Risks of Forced Recursive Removal

The following command performs recursive removal without interactive confirmation:

```bash
rm -rf directory
```

This operation can permanently remove large directory hierarchies.

Incorrect paths, unexpected wildcard expansion, and administrative privileges can significantly increase the consequences of a mistake.

Forced recursive removal should not be used as a default solution to filesystem problems.

### Removing Empty Directories Using rmdir

The rmdir command removes empty directories.

```bash
rmdir empty-directory
```

If the directory contains files or nested directories, the operation fails.

Observed Server A error:

```text
rmdir: failed to remove 'temp/remove-demo': Directory not empty
```

This is expected behavior rather than a filesystem failure.

| Command | Behavior |
|---|---|
| `rmdir directory` | Removes only empty directories |
| `rm -r directory` | Removes directories and their contents |

### File Inspection Using ls

The ls command displays filesystem resources and selected metadata.

```bash
ls -l documents
```

Example output:

```text
-rw-r--r--. 1 lab-servera lab-servera 22 Dec 3 19:59 report.txt
```

| Component | Meaning |
|---|---|
| `-` | Regular file |
| `rw-r--r--` | File permissions |
| `.` | SELinux security context indicator on RHEL |
| `1` | Hard link count |
| lab-servera | File owner |
| lab-servera | File group |
| 22 | File size in bytes |
| Dec 3 19:59 | Modification time |
| report.txt | Filename |

#### Useful ls Options

| Option | Purpose |
|---|---|
| `-l` | Display detailed information |
| `-a` | Include hidden entries |
| `-h` | Display human-readable sizes |
| `-i` | Display inode numbers |
| `-d` | Inspect directory entries instead of their contents |
| `-R` | Recursively list directory contents |

### Filesystem Object Types

Linux supports multiple filesystem object types.

| Indicator | Object Type |
|---|---|
| `-` | Regular file |
| `d` | Directory |
| `l` | Symbolic link |
| `b` | Block device |
| `c` | Character device |
| `s` | Socket |
| `p` | Named pipe |

Different object types provide interfaces to stored data, devices, and interprocess communication mechanisms.

### Detailed Metadata Inspection Using stat

The stat command displays detailed filesystem metadata.

```bash
stat documents/report.txt
```

Information includes:

- File size.
- Allocated blocks.
- Preferred I/O block size.
- Device identifier.
- Inode number.
- Hard link count.
- Ownership.
- Permissions.
- Security context.
- File timestamps.

### File Size Versus Allocated Storage

The following values were observed on Server A:

```text
Size: 22
Blocks: 8
IO Block: 4096
```

| Property | Meaning |
|---|---|
| Size | Logical file content size in bytes |
| Blocks | Allocated storage measured in 512-byte units |
| IO Block | Preferred block size for efficient filesystem I/O |

Allocated storage calculation:

```text
8 × 512 bytes = 4096 bytes
```

The file contained 22 bytes of data while reporting 4096 bytes of allocated storage.

Logical file size and allocated storage are not necessarily identical.

This distinction is important when investigating filesystem utilization.

### File Timestamps

Linux maintains multiple timestamps for filesystem objects.

| Timestamp | Description |
|---|---|
| atime | Last access time |
| mtime | Last content modification time |
| ctime | Last inode status change time |
| btime | File creation time, when supported |

The ctime timestamp represents inode status changes rather than file creation time.

Access timestamp updates can depend on filesystem mount options.

### Metadata Modification Experiment

The following commands were executed on Server A:

```bash
touch temp/metadata-demo.txt

stat temp/metadata-demo.txt

sleep 2

chmod 600 temp/metadata-demo.txt

stat temp/metadata-demo.txt
```

Observed results:

| Property | Before chmod | After chmod |
|---|---|---|
| Permissions | 0644 | 0600 |
| Inode | 9737603 | 9737603 |
| File size | 0 bytes | 0 bytes |
| Modification time | 20:13:58 | 20:13:58 |
| Change time | 20:13:58 | 20:14:51 |
| Birth time | Unchanged | Unchanged |

Changing permissions updated inode metadata without changing file contents.

Consequently, ctime changed while mtime remained unchanged.

### File Identification Using file

Linux does not rely exclusively on filename extensions to identify file contents.

The file command examines filesystem information and file contents to determine their type.

```bash
file documents/report.txt
file documents/notes.txt
file config
file /usr/bin/bash
file /dev/null
```

Observed Server A results:

| Resource | Identified Type |
|---|---|
| documents/report.txt | ASCII text |
| documents/notes.txt | Empty file |
| config | Directory |
| /usr/bin/bash | ELF 64-bit executable |
| /dev/null | Character special device |

The file command is useful when investigating unknown files, executable programs, and application resources.

### Filesystem Searching Using find

The find command recursively searches directory hierarchies using specified conditions.

General syntax:

```bash
find STARTING_PATH EXPRESSION
```

Search the current directory hierarchy:

```bash
find .
```

Search a specified directory hierarchy:

```bash
find ~/rhcsa-labs
```

The starting path determines where filesystem traversal begins.

### Searching by Filename

```bash
find . -name "*.txt"
```

Perform case-insensitive matching:

```bash
find . -iname "*.txt"
```

Wildcard patterns should be quoted so that find interprets them rather than allowing Bash to expand them before execution.

### Searching by File Type

Find regular files:

```bash
find . -type f
```

Find directories:

```bash
find . -type d
```

Find symbolic links:

```bash
find . -type l
```

Combine file type and filename conditions:

```bash
find . -type f -name "*.log"
```

Multiple adjacent search conditions normally represent a logical AND operation.

### Searching by File Size

Find empty regular files:

```bash
find . -type f -size 0
```

Find files larger than 1 MiB:

```bash
find . -type f -size +1M
```

Find files smaller than 1024 bytes:

```bash
find . -type f -size -1024c
```

The c suffix specifies byte-based measurement.

### Searching by Modification Time

Find files modified less than 24 hours ago:

```bash
find . -type f -mtime -1
```

Find files modified within the last 60 minutes:

```bash
find . -type f -mmin -60
```

The mtime expression uses 24-hour periods, while mmin uses minutes.

### Controlling Search Depth

Limit traversal to the starting directory and its immediate children:

```bash
find . -maxdepth 1
```

Find immediate child directories:

```bash
find . -mindepth 1 -maxdepth 1 -type d
```

| Option | Purpose |
|---|---|
| `-maxdepth` | Limit maximum traversal depth |
| `-mindepth` | Exclude results above the specified depth |

### Common find Expressions

| Expression | Purpose |
|---|---|
| `-name` | Case-sensitive filename matching |
| `-iname` | Case-insensitive filename matching |
| `-type f` | Match regular files |
| `-type d` | Match directories |
| `-type l` | Match symbolic links |
| `-size` | Match file sizes |
| `-mtime` | Match modification time in 24-hour periods |
| `-mmin` | Match modification time in minutes |
| `-maxdepth` | Limit maximum search depth |
| `-mindepth` | Set minimum search depth |
| `-exec` | Execute commands against matching resources |

### Executing Commands on Search Results

The find command can execute another command against matching filesystem objects.

```bash
find . -type f -name "*.txt" -exec ls -lh {} \;
```

| Component | Purpose |
|---|---|
| `-exec` | Begin command execution expression |
| `ls -lh` | Command to execute |
| `{}` | Placeholder for a matching path |
| `\;` | End the command expression |

The escaped semicolon prevents Bash from interpreting it as a shell command separator.

### Grouped Command Execution

Multiple matching paths can be grouped into command invocations.

```bash
find . -type f -name "*.txt" -exec ls -lh {} +
```

| Execution Form | Behavior |
|---|---|
| `-exec command {} \;` | Executes the command separately for each matching path |
| `-exec command {} +` | Groups multiple matching paths into command invocations |

Grouped execution can reduce process creation overhead.

Both execution forms were successfully demonstrated during the Server A guided implementation.

### Safe Filesystem Searching

Search results should be inspected before performing destructive operations against them.

For example:

```bash
find . -type f -name "*.log"
```

Verify that the returned paths match the intended resources before considering additional actions.

The find command is particularly useful for locating configuration files, log files, application resources, and files requiring administrative attention.

### Comparing Files Using diff

The diff command compares files and displays textual differences.

```bash
diff original.conf modified.conf
```

Display differences in unified format:

```bash
diff -u original.conf modified.conf
```

Unified output is useful when reviewing configuration changes.

Observed Server A differences:

```diff
-PORT=8080
-ENV=development
+PORT=9090
+ENV=production
```

Lines beginning with a minus sign represent removed or replaced content.

Lines beginning with a plus sign represent added or replacement content.

### Comparing Files Using cmp

The cmp command compares files byte by byte.

```bash
cmp original.conf modified.conf
```

Observed Server A output:

```text
config/original.conf config/modified.conf differ: byte 6, line 1
```

The command identified the location of the first difference.

### File Comparison Exit Statuses

Both diff and cmp use exit statuses to communicate comparison results.

| Exit Status | Meaning |
|---|---|
| 0 | Files are identical |
| 1 | Files differ |
| Greater than 1 | Comparison error |

Example:

```bash
diff original.conf modified.conf

echo $?
```

An exit status of 1 indicates that differences were found and does not necessarily represent an operational failure.

### diff Versus cmp

| Characteristic | diff | cmp |
|---|---|---|
| Comparison method | Primarily line-based for text | Byte-based |
| Main purpose | Understand content changes | Verify byte-level equality |
| Typical output | Changed lines | First differing byte |
| Configuration review | Suitable | Limited detail |
| Backup verification | Supported | Suitable |

### Directory Hierarchy Inspection Using tree

The tree command displays a directory hierarchy in a structured format.

```bash
tree
```

Inspect a specific directory:

```bash
tree ~/rhcsa-labs/file-management
```

Limit the displayed depth:

```bash
tree -L 2
```

The tree command is useful for verifying directory creation, application layouts, and backup structures.

The final Server A practice environment contained 10 directories and 21 files.

### Common File Management Errors

| Error or Symptom | Possible Cause |
|---|---|
| No such file or directory | Incorrect path or missing resource |
| Permission denied | Insufficient access permissions |
| Directory not empty | Attempted rmdir on a nonempty directory |
| Omitting directory | Missing recursive copying option |
| File exists | Destination resource already exists |
| Unexpected nested directory | Copying a directory into an existing destination |
| Incomplete recursive removal | Interactive prompts were not fully confirmed |
| Unexpected overwrite | Existing destination was replaced without confirmation |
| Command not found | Incorrect command spelling or malformed terminal input |

### Troubleshooting Workflow

When a file management operation fails:

1. Inspect the command syntax.
2. Verify the current working directory.
3. Verify source and destination paths.
4. Identify the filesystem object type.
5. Inspect ownership and permissions.
6. Review the required command options.
7. Inspect the command output and exit status.
8. Apply the appropriate correction.
9. Verify the final filesystem state.

Useful diagnostic commands:

```bash
pwd
ls -ld target
stat target
file target
realpath target
```

### Real-World Application Deployment

A Linux administrator deploying an application may use the following directory organization:

```text
/opt/expense-tracker/
├── application/
├── config/
├── scripts/
└── backups/
```

File management operations support different deployment responsibilities.

| Administrative Responsibility | Relevant Command |
|---|---|
| Provision application directories | mkdir -p |
| Create configuration files | touch |
| Back up application resources | cp -a |
| Organize deployment files | mv |
| Remove obsolete resources | rm |
| Investigate file metadata | stat |
| Locate configuration files | find |
| Review configuration changes | diff -u |
| Verify copied file contents | cmp |
| Identify unknown files | file |
| Inspect directory structure | tree |

These operations provide foundational capabilities for backend deployment, infrastructure automation, DevOps, and Linux system administration.

### Server A Practical Observations

| Experiment | Observed Result |
|---|---|
| Empty file creation | Initial file size was 0 bytes |
| Writing report content | File size increased to 22 bytes |
| Allocated storage inspection | File reported 4096 bytes of allocated storage |
| Updating timestamps with touch | Contents and inode remained unchanged |
| Copying a report | Original and copy had different inode numbers |
| Moving a file | Inode remained unchanged |
| Archive copying | Original modification time was preserved |
| Repeated archive copying | Existing destination caused nested directory creation |
| Interactive overwrite | Destination behavior depended on confirmation |
| Removing a nonempty directory | rmdir failed as expected |
| Recursive interactive removal | Successfully completed after correcting confirmation behavior |
| Changing file permissions | ctime changed while mtime remained unchanged |
| File identification | Multiple filesystem object types were identified |
| Filesystem searching | All guided search conditions returned expected results |
| Individual command execution | find executed commands against individual paths |
| Grouped command execution | find grouped matching paths successfully |
| Comparing identical files | Exit status 0 |
| Comparing different files | Exit status 1 |
| Byte-level comparison | First difference identified at byte 6, line 1 |
| Final directory inspection | 10 directories and 21 files |

### RHCSA Relevance

The concepts covered in this lesson support essential Linux administration skills, including:

- Creating, deleting, copying, and moving files and directories.
- Inspecting filesystem objects.
- Using command-line tools safely.
- Locating files using search expressions.
- Understanding file metadata.
- Interpreting command output.
- Verifying administrative operations.
- Troubleshooting filesystem-related errors.

These concepts also provide a foundation for later lessons involving:

- Shell scripting.
- File permissions.
- Hard links and symbolic links.
- Storage management.
- Filesystem management.
- Backup operations.
- System security.

### Key Takeaways

- File data and metadata represent different properties of filesystem objects.
- Directory entries associate filenames with inodes.
- The touch command creates missing files or updates timestamps.
- The mkdir -p option creates missing parent directories.
- Ordinary copying creates separate filesystem objects at new destinations.
- Moving within the same filesystem normally preserves the inode.
- Archive copying attempts to preserve file metadata.
- Existing destination directories affect recursive copying behavior.
- Interactive confirmation reduces accidental overwrites and removals.
- Recursive deletion must be performed carefully.
- The rmdir command removes only empty directories.
- Logical file size and allocated storage can differ.
- The ctime timestamp represents inode status changes, not creation time.
- The file command identifies resources without relying exclusively on filename extensions.
- The find command supports flexible filesystem searches.
- Grouped find execution can reduce process creation overhead.
- The diff and cmp commands support configuration comparison and backup verification.
- Administrative operations should always be followed by verification.

### Mastery Status

**Current mastery:** L2 — Conceptual understanding and guided implementation.

**Conceptual coverage:** Complete.

**Guided practical implementation:** Complete.

**Guided lab results:** 9 of 9 passed.

**Independent practical assessment:** Pending.

**Formal troubleshooting assessment:** Pending.

**Conceptual knowledge assessment:** Pending.

Further independent implementation and troubleshooting exercises are required to achieve L3 and L4 mastery.


## Lesson 01.2.6 — Standard Input, Output and Error

### 1. Overview

Linux processes use standardized input and output streams to receive information, produce results, and communicate diagnostic messages.

These streams allow programs to interact with terminals, files, devices, and other processes through a consistent interface.

Understanding standard streams establishes the foundation for shell redirection, pipelines, automation, and application logging.

### 2. Standard Streams

| Stream | Abbreviation | File Descriptor | Purpose |
|---|---|---:|---|
| Standard input | stdin | 0 | Receive input |
| Standard output | stdout | 1 | Produce normal results |
| Standard error | stderr | 2 | Produce diagnostic messages |

In an interactive shell, all three streams are normally connected to the terminal.

```text
Input --> stdin --> Process --> stdout --> Results
                       |
                       +-----> stderr --> Diagnostics
```

The streams are independent even when connected to the same terminal.

### 3. Standard Input

Standard input is the default channel through which a process receives data.

Possible input sources include:

- Terminal keyboard input.
- Regular files.
- Other processes through pipes.
- Devices.

Example:

```bash
cat
```

Without a filename argument, `cat` reads from standard input and writes the received data to standard output.

Pressing `Ctrl+D` on an empty input line indicates end-of-file in a conventional interactive terminal session.

Pressing `Ctrl+C` interrupts the running command.

### 4. Interactive Input Using Bash

The Bash `read` builtin reads input and stores it in a shell variable.

```bash
read -r -p "Enter your name: " STUDENT
printf 'Student: %s\n' "$STUDENT"
```

| Component | Purpose |
|---|---|
| `read` | Reads a line of input |
| `-r` | Prevents special interpretation of backslashes |
| `-p` | Displays an interactive prompt |
| `STUDENT` | Variable receiving the input |
| `$STUDENT` | Expands the stored value |

While `read` is waiting for input, entered text is treated as data rather than a shell command.

### 5. Standard Output

Standard output is used to communicate normal program results.

Examples:

```bash
whoami
hostname
pwd
echo "RHCSA Training"
printf 'Operating system: RHEL 10\n'
```

By default, standard output is displayed in the terminal.

It can also be redirected to a file, device, or another process.

### 6. Standard Error

Standard error is a separate stream intended for diagnostic messages, warnings, and errors.

```bash
ls /nonexistent-directory
```

A command can generate both normal output and diagnostic messages:

```bash
ls /etc/hostname /nonexistent-directory
```

The valid filename is written to stdout, while the diagnostic message is written to stderr.

Separating these streams allows normal results to be processed independently from diagnostic information.

### 7. File Descriptors

A file descriptor is a non-negative integer identifying an open input/output resource within a process.

Resources represented by file descriptors may include:

- Regular files.
- Terminal devices.
- Pipes.
- Network sockets.
- Character devices.

File descriptors are local to each process.

Descriptor 3 in one process does not necessarily identify the same resource as descriptor 3 in another process.

```text
Process
  |
  +-- FD 0: stdin
  +-- FD 1: stdout
  +-- FD 2: stderr
  +-- FD 3: Additional open resource
  |
Linux Kernel
  |
Files, devices, terminals, pipes and sockets
```

### 8. File Descriptor Inheritance

When Bash launches an external command, the new process normally inherits the shell's open standard file descriptors.

Bash can modify these descriptors before executing a command.

This mechanism allows the shell to redirect input and output without requiring the application to implement its own redirection logic.

### 9. Kernel Input and Output Operations

Programs interact with file descriptors through system calls.

| System Call | Purpose |
|---|---|
| `open()` | Open a resource |
| `openat()` | Open a resource relative to a directory descriptor or path |
| `read()` | Read data |
| `write()` | Write data |
| `close()` | Close a descriptor |
| `dup2()` | Duplicate a descriptor onto a specified descriptor number |

Conceptual examples:

```c
read(0, buffer, size);
write(1, message, length);
write(2, error_message, length);
```

These operations demonstrate the relationship between standard streams and kernel-managed input/output resources.

### 10. Inspecting Process File Descriptors

The `/proc` virtual filesystem exposes open file descriptors.

```bash
echo $$
tty
ls -l /proc/$$/fd
```

During the guided lab, the Bash process had PID 3965.

Observed descriptors:

```text
0   -> /dev/pts/0
1   -> /dev/pts/0
2   -> /dev/pts/0
255 -> /dev/pts/0
```

Descriptors 0, 1, and 2 referenced the same pseudo-terminal device.

Descriptor 255 was an additional descriptor used by Bash.

Individual descriptors can be inspected using:

```bash
readlink /proc/$$/fd/0
readlink /proc/$$/fd/1
readlink /proc/$$/fd/2
```

Process IDs and terminal device numbers may differ between sessions.

### 11. Standard Stream Device Paths

| Path | Purpose |
|---|---|
| `/dev/stdin` | Access standard input |
| `/dev/stdout` | Access standard output |
| `/dev/stderr` | Access standard error |
| `/dev/null` | Discard written data and return EOF when read |

On typical Linux systems, the standard stream paths reference descriptors through `/proc/self/fd/`.

The `self` component refers to the process accessing the path.

### 12. Input From Files

Consider:

```bash
cat input.txt
cat < input.txt
```

Both commands can produce identical output.

However, their internal behavior differs.

| Command | Mechanism |
|---|---|
| `cat input.txt` | The application opens the named file |
| `cat < input.txt` | Bash opens the file and connects it to stdin |

Another example:

```bash
wc -l < input.txt
```

The command counts newline characters received through standard input.

### 13. Separating Output Streams

Basic redirection allows stdout and stderr to be directed independently.

```bash
ls /etc/hostname /nonexistent-directory > output.txt 2> errors.txt
```

| Operator | Purpose |
|---|---|
| `>` | Redirect stdout |
| `2>` | Redirect stderr |
| `<` | Redirect stdin |

The normal result is stored in `output.txt`, while the diagnostic message is stored in `errors.txt`.

Advanced redirection is covered in Lesson 01.2.7.

### 14. Standard Error and Exit Status

Standard error and exit status are independent mechanisms.

Standard error communicates diagnostic information.

Exit status communicates the completion status of a command.

```bash
ls /nonexistent-directory
echo $?
```

Observed exit status:

```text
2
```

A successful command can also write to stderr:

```bash
echo "Diagnostic message" >&2
echo $?
```

Expected exit status:

```text
0
```

Writing to stderr does not automatically indicate command failure.

### 15. The `/dev/null` Device

`/dev/null` is a special character device.

Data written to it is discarded.

Reading from it immediately returns end-of-file.

```bash
ls /etc > /dev/null
echo $?
```

Expected exit status: 0.

```bash
ls /nonexistent-directory 2> /dev/null
echo $?
```

Expected exit status: 2.

Suppressing diagnostic output does not resolve the underlying failure.

### 16. File Truncation

Under normal Bash settings, the `>` operator opens an existing regular file and truncates its contents before command execution.

```bash
ls /nonexistent-directory > output.txt
```

Even though the command fails, the destination file may already have been truncated.

If the command produces no standard output, the file remains empty.

Append redirection and overwrite protection are covered in the next lesson.

### 17. Real-World Application

Standard streams are important in:

- Bash automation.
- System administration.
- Scheduled jobs.
- Containerized applications.
- Application logging.
- Continuous integration pipelines.
- System monitoring.

For example, a FastAPI application running inside a Docker container can write operational information to stdout and stderr.

Docker can collect these streams through its configured logging mechanism.

```bash
docker logs expense-api
```

This allows application logging to be managed by infrastructure rather than requiring the application to manage every log destination.

### 18. Key Takeaways

- Standard input uses file descriptor 0.
- Standard output uses file descriptor 1.
- Standard error uses file descriptor 2.
- Standard streams are independent communication channels.
- Child processes normally inherit standard file descriptors.
- Bash can modify stream connections before executing commands.
- `/proc` provides visibility into process file descriptors.
- Diagnostic output and exit status are independent.
- Suppressing output does not prevent command execution.
- Output redirection can truncate existing files.

### 19. Lesson Status

| Activity | Status |
|---|---|
| Conceptual understanding | Complete |
| Guided implementation | Complete |
| Final verification | Complete — self-reported |
| Guided troubleshooting | Complete |
| Independent implementation | Pending |
| Mastery level | L2 |

## Lesson 01.2.7 — Redirection and Pipes

### Learning Objectives

- Understand Linux input and output redirection.
- Control standard input, output and error destinations.
- Distinguish overwrite and append operations.
- Understand file descriptor duplication.
- Explain redirection execution order.
- Understand kernel-managed pipes.
- Construct multistage command pipelines.
- Save and display output using `tee`.
- Detect failures within pipelines.
- Prevent accidental file truncation.
- Apply redirection and pipelines to system administration and automation.

### 1. Redirection Fundamentals

Redirection is a shell mechanism that changes the input and output destinations associated with a command's file descriptors.

By default, interactive processes receive input from the terminal and send normal output and diagnostic messages to the terminal.

Bash can modify these connections before executing a command.

| File Descriptor | Stream | Default Destination |
|---|---|---|
| 0 | Standard input | Terminal |
| 1 | Standard output | Terminal |
| 2 | Standard error | Terminal |

Redirection allows processes to communicate with files, devices and other processes without requiring changes to the application itself.

### 2. Redirection Architecture

```text
Input File
    |
    v
stdin (FD 0)
    |
 Process
    |
    +-- stdout (FD 1) --> Output File
    |
    +-- stderr (FD 2) --> Error File
```

The shell prepares the file descriptors before command execution.

The Linux kernel provides the underlying file access and input/output mechanisms.

Relevant system calls include:

- `open()`
- `openat()`
- `read()`
- `write()`
- `dup2()`
- `close()`

### 3. Redirection Operators

| Operator | Purpose |
|---|---|
| `>` | Overwrite standard output destination |
| `1>` | Explicit standard output redirection |
| `>>` | Append standard output |
| `<` | Redirect standard input |
| `2>` | Overwrite standard error destination |
| `2>>` | Append standard error |
| `2>&1` | Duplicate stdout destination onto stderr |
| `>&2` | Duplicate stderr destination onto stdout |
| `&>` | Redirect stdout and stderr |
| `&>>` | Append stdout and stderr |
| `>\|` | Override noclobber protection |
| `\|` | Connect stdout to another process |
| `\|&` | Connect stdout and stderr to another process |

Some operators, including `&>` and `|&`, are Bash-supported extensions.

### 4. Overwrite Redirection

The `>` operator redirects standard output into a destination file.

```bash
echo "First report" > report.txt

echo "Second report" > report.txt
```

The second command replaces the previous contents.

Bash normally opens the destination using flags equivalent to:

```text
O_WRONLY | O_CREAT | O_TRUNC
```

| Flag | Purpose |
|---|---|
| O_WRONLY | Open for writing |
| O_CREAT | Create a missing file |
| O_TRUNC | Truncate an existing file |

Truncation occurs during redirection setup, before the command executes.

Consequently, a failed command can still leave an existing output file empty.

### 5. Append Redirection

The `>>` operator appends new information while preserving existing contents.

```bash
echo "First event" > events.log

echo "Second event" >> events.log
```

The destination is normally opened using flags equivalent to:

```text
O_WRONLY | O_CREAT | O_APPEND
```

Append redirection is useful for:

- Operational logs.
- Backup histories.
- Scheduled task reports.
- Application diagnostics.
- System administration records.

### 6. Standard Input Redirection

The `<` operator connects a file to standard input.

```bash
wc -l < data.txt
```

Bash opens the file and makes it available through file descriptor 0.

Input and output redirection can be combined.

```bash
sort < names.txt > sorted-names.txt
```

The original input file remains unchanged when a separate output destination is used.

### 7. Standard Error Redirection

Standard error can be redirected independently from standard output.

```bash
ls /etc/hostname /missing-directory > results.txt 2> errors.txt
```

Normal output is written to `results.txt`.

Diagnostic messages are written to `errors.txt`.

Additional diagnostic messages can be appended:

```bash
ls /another-missing-directory 2>> errors.txt
```

### 8. File Descriptor Duplication

The expression `2>&1` duplicates the current standard output destination onto standard error.

```bash
ls /etc/hostname /missing-directory > combined.log 2>&1
```

Resulting architecture:

```text
stdout (FD 1) --+
                +--> combined.log
stderr (FD 2) --+
```

Bash also supports:

```bash
ls /etc/hostname /missing-directory &> combined.log
```

File descriptor duplication copies the current descriptor association. It does not create a permanent relationship between descriptors.

### 9. Redirection Execution Order

Bash processes redirections from left to right.

Example A:

```bash
ls /etc/hostname /missing-directory > output.txt 2>&1
```

Both streams are redirected to `output.txt`.

Example B:

```bash
ls /etc/hostname /missing-directory 2>&1 > output.txt
```

Standard error is duplicated onto the original standard output destination before stdout is redirected.

In an interactive terminal, the resulting behavior is:

| Stream | Destination |
|---|---|
| stdout | output.txt |
| stderr | Terminal |

The order of redirection operators determines the final descriptor configuration.

### 10. Output Suppression

The `/dev/null` device discards written information.

Suppress stdout:

```bash
command > /dev/null
```

Suppress stderr:

```bash
command 2> /dev/null
```

Suppress both streams:

```bash
command > /dev/null 2>&1
```

Suppressing output does not change the command's underlying success or failure.

The exit status must still be inspected.

### 11. Linux Pipes

A pipe is a kernel-managed interprocess communication mechanism.

The shell connects the standard output of one process to the standard input of another.

```bash
command1 | command2
```

Architecture:

```text
Process A
    |
stdout (FD 1)
    |
Kernel Pipe Buffer
    |
stdin (FD 0)
    |
Process B
    |
Final Output
```

The kernel temporarily buffers information between processes.

Pipeline processes can execute concurrently.

When the pipe buffer becomes full, a blocking writer waits until space becomes available.

When no data is available, a blocking reader waits until data arrives or the write ends are closed.

### 12. Multistage Pipelines

Multiple commands can be combined into a processing workflow.

```bash
printf 'Linux\nBash\nLinux\nRHCSA\nBash\n' | sort | uniq -c
```

| Stage | Responsibility |
|---|---|
| printf | Generate input |
| sort | Organize matching values |
| uniq -c | Count adjacent matching lines |

Expected output:

```text
2 Bash
2 Linux
1 RHCSA
```

Pipelines support modular command composition and efficient text processing.

### 13. Standard Error and Pipes

A normal pipe transfers stdout.

```bash
ls /etc/hostname /missing-directory | wc -l
```

Standard error remains connected to its existing destination.

Both streams can be transferred using:

```bash
ls /etc/hostname /missing-directory 2>&1 | wc -l
```

Bash shorthand:

```bash
ls /etc/hostname /missing-directory |& wc -l
```

### 14. The tee Command

The `tee` command reads standard input and writes information to standard output and one or more files.

```bash
hostname | tee hostname.txt
```

Architecture:

```text
Input Process
     |
    tee
     |
     +--> Standard Output
     |
     +--> Destination File
```

Append instead of overwrite:

```bash
date | tee -a hostname.txt
```

Generate a system report:

```bash
df -h | tee disk-report.txt
```

The command supports simultaneous monitoring and report generation.

### 15. Pipeline Exit Status

By default, Bash returns the exit status of the last command in a pipeline.

```bash
ls /missing-directory | wc -l

echo $?
```

The expected pipeline status is zero because `wc` successfully processes the empty input, even though `ls` fails.

This behavior can conceal earlier command failures.

### 16. PIPESTATUS

Bash provides the `PIPESTATUS` array to inspect individual pipeline command statuses.

```bash
ls /missing-directory | wc -l

echo "${PIPESTATUS[@]}"
```

Expected result:

```text
2 0
```

The first value represents the failed `ls` command.

The second represents the successful `wc` command.

The array must be inspected immediately because subsequent commands replace its contents.

### 17. Pipefail

The `pipefail` shell option improves pipeline failure detection.

```bash
(
    set -o pipefail

    ls /missing-directory | wc -l

    echo $?
)
```

Expected exit status:

```text
2
```

With `pipefail` enabled, the pipeline returns the status of the rightmost command that failed, or zero if all commands succeed.

Using a subshell limits the configuration change to the temporary execution environment.

This is particularly useful in:

- Bash automation.
- Backup scripts.
- CI/CD pipelines.
- Infrastructure deployment.
- System monitoring.

### 18. Noclobber Protection

Bash provides the `noclobber` option to prevent accidental overwriting of existing regular files.

```bash
(
    set -o noclobber

    echo "Replacement" > existing-file.txt
)
```

If the regular file already exists, Bash normally refuses the overwrite.

Append operations remain available:

```bash
echo "Additional information" >> existing-file.txt
```

An intentional overwrite can be performed using:

```bash
echo "Authorized replacement" >| existing-file.txt
```

### 19. Input and Output File Conflicts

Redirecting input and output to the same regular file can destroy existing information.

Unsafe operation:

```bash
sort < data.txt > data.txt
```

Bash truncates the destination before the command reads its input.

Safer approach for a disposable lab file:

```bash
sort < data.txt > sorted-temp.txt && mv sorted-temp.txt data.txt
```

The replacement occurs only if sorting succeeds.

Production implementations may also need to preserve ownership, permissions and other metadata.

### 20. Real-World System Administration Applications

Generate system resource reports:

```bash
df -h | tee disk-usage.txt

free -h | tee memory-usage.txt
```

Count local account records:

```bash
wc -l < /etc/passwd
```

Search application logs:

```bash
grep -i error application.log | tee errors-report.txt
```

Collect container diagnostics:

```bash
docker logs expense-api 2>&1 | grep -i error | tee api-errors.log
```

The container example illustrates how Linux pipelines can support backend engineering and application operations.

### 21. Troubleshooting Principles

| Problem | Possible Cause |
|---|---|
| Output file unexpectedly empty | Overwrite redirection truncated the file |
| Errors still appear on the terminal | Only stdout was redirected |
| Pipeline reports success despite an error | Default last-command exit status |
| Existing file cannot be overwritten | Noclobber enabled |
| Command does not execute | Shell cannot open the redirection destination |
| Input file becomes empty | Input and output reference the same file |
| Incorrect individual pipeline statuses | PIPESTATUS inspected too late |

### 22. Key Takeaways

- Bash configures redirection before executing commands.
- Standard input, output and error are independently configurable.
- Overwrite redirection can truncate existing files.
- Append redirection preserves existing contents.
- File descriptor duplication depends on execution order.
- Pipes provide kernel-managed communication between processes.
- Normal pipelines transfer stdout.
- The tee command supports simultaneous display and file output.
- PIPESTATUS exposes individual pipeline results.
- Pipefail improves automation failure detection.
- Safe redirection practices protect existing information.

### 23. Mastery Status

**Current mastery:** L2 — Guided implementation reported complete.

**Guided labs:** 9 of 9 reported complete.

**Terminal output verification:** Pending.

**Independent assessment:** Pending.

**Formal troubleshooting assessment:** Pending.

**Target mastery:** L4.