# RHCSA EX200 — 15-Day Study and Practice Plan

## 1. Mission

Develop the conceptual understanding, practical implementation skills, and troubleshooting abilities required to pass the RHCSA EX200 examination based on RHEL 10.

The preparation emphasizes independent Linux administration, conceptual mastery, configuration persistence, and performance-based assessment rather than command memorization.

## 2. Preparation Strategy

| Parameter | Value |
|---|---|
| Duration | 15 days |
| Daily commitment | 5 hours |
| Total training | 75 hours |
| Operating system | RHEL 10 |
| Training environment | Virtual machines |
| Learning approach | Conceptual and performance-based |
| Mock examinations | 3 |
| Dedicated remediation | 1 day |

## 3. Objective Priorities

| Exam Domain | Priority | Target Mastery |
|---|---|---|
| Essential tools | High | L4 |
| Software management | Medium | L3 |
| Shell scripting | Critical | L4 |
| Running systems | High | L4 |
| Local storage | Critical | L4 |
| File systems | Critical | L4 |
| System deployment | High | L4 |
| Networking | Critical | L4 |
| Users and groups | Maintenance | L3 |
| Security | Critical | L4 |

## 4. Learning Framework

Every technical objective follows the same learning cycle:

1. Identify the problem the technology solves.
2. Understand the underlying concepts.
3. Understand the architecture and components.
4. Perform guided implementation.
5. Complete independent practice.
6. Verify the configuration.
7. Troubleshoot common failures.
8. Validate persistence after reboot where applicable.
9. Document the implementation.
10. Assess mastery.

## 5. Daily Training Schedule

| Activity | Duration |
|---|---|
| Review and knowledge recall | 15 minutes |
| Conceptual learning | 60 minutes |
| Guided implementation | 60 minutes |
| Independent practice | 90 minutes |
| Troubleshooting | 45 minutes |
| Assessment and documentation | 30 minutes |
| Total | 300 minutes |

Mock examination days follow a separate schedule consisting of a three-hour assessment and two hours of review and remediation.

## 6. Training Roadmap

### Day 01 — Linux Foundations and Essential Tools

**Mission:** Develop a strong understanding of Linux architecture and essential administration tools.

#### Conceptual Learning

- [ ] Linux system architecture
- [ ] Kernel, shell, and user space
- [ ] Linux file system hierarchy
- [ ] Command execution
- [ ] Standard input, output, and error
- [ ] Pipes and redirection
- [ ] Inodes and file links
- [ ] Regular expressions
- [ ] File ownership and permissions
- [ ] Local system documentation

#### Practical Labs

- [ ] Navigate and manipulate files and directories.
- [ ] Create and edit text files.
- [ ] Search files using find.
- [ ] Process text using grep and regular expressions.
- [ ] Redirect standard output and standard error.
- [ ] Create and extract compressed archives.
- [ ] Create hard and symbolic links.
- [ ] Configure file permissions and ownership.
- [ ] Access remote systems using SSH.
- [ ] Transfer files using SCP.
- [ ] Use man pages and local documentation.

#### Mission Challenge

Locate files matching specific requirements, process their contents, create an archive, and configure appropriate access permissions.

#### Completion Criteria

- Explain Linux architecture and command execution.
- Complete independent tasks with at least 90% accuracy.

---

### Day 02 — Bash Shell Scripting

**Mission:** Develop the ability to automate Linux administration tasks independently.

#### Conceptual Learning

- [ ] Bash script execution
- [ ] Shebang
- [ ] Variables and environment variables
- [ ] Variable expansion and quoting
- [ ] Positional arguments
- [ ] Conditional statements
- [ ] Test expressions
- [ ] Loops
- [ ] Command substitution
- [ ] Exit statuses

#### Practical Labs

- [ ] Create executable Bash scripts.
- [ ] Process command-line arguments.
- [ ] Validate script inputs.
- [ ] Implement conditional statements.
- [ ] Implement for and while loops.
- [ ] Capture command output.
- [ ] Process files using loops.
- [ ] Handle errors using exit statuses.
- [ ] Automate administrative tasks.

#### Mission Challenge

Create an automated backup script that accepts arguments, validates input, creates an archive, and returns appropriate exit statuses.

#### Completion Criteria

- Write functional scripts without copying solutions.
- Explain how Bash evaluates conditions and arguments.
- Troubleshoot script execution failures.

---

### Day 03 — Software Management

**Mission:** Understand Linux software distribution and package management.

#### Conceptual Learning

- [ ] RPM package architecture
- [ ] Package metadata
- [ ] Software dependencies
- [ ] DNF dependency resolution
- [ ] Software repositories
- [ ] Repository configuration
- [ ] Flatpak applications
- [ ] Flatpak remotes

#### Practical Labs

- [ ] Query installed RPM packages.
- [ ] Install and remove RPM packages.
- [ ] Identify packages providing specific files.
- [ ] Configure RPM repositories.
- [ ] Install software from configured repositories.
- [ ] Configure Flatpak repositories.
- [ ] Install and remove Flatpak applications.
- [ ] Troubleshoot repository configuration failures.

#### Mission Challenge

Configure a software repository and install required applications using RPM-based and Flatpak package management.

#### Completion Criteria

- Explain the relationship between RPM, DNF, and repositories.
- Configure repositories independently.
- Verify installed and removed packages.

---

### Day 04 — Disk Partitioning and LVM

**Mission:** Understand Linux storage architecture and configure logical storage independently.

#### Conceptual Learning

- [ ] Physical disks
- [ ] Block devices
- [ ] GPT partition tables
- [ ] Physical volumes
- [ ] Volume groups
- [ ] Logical volumes
- [ ] Physical and logical extents
- [ ] Device mapper
- [ ] UUIDs and persistent identification

#### Practical Labs

- [ ] Identify available storage devices.
- [ ] Create and delete GPT partitions.
- [ ] Create and remove physical volumes.
- [ ] Create and extend volume groups.
- [ ] Create and remove logical volumes.
- [ ] Extend logical volumes.
- [ ] Verify storage capacity and allocation.

#### Mission Challenge

Build a complete LVM storage configuration using previously unused virtual disks.

#### Completion Criteria

- Explain the relationship between disks, partitions, PVs, VGs, and LVs.
- Configure LVM independently.
- Complete the storage challenge within 25 minutes.

---

### Day 05 — File Systems, Persistent Mounts and Swap

**Mission:** Understand how Linux organizes and accesses local storage.

#### Conceptual Learning

- [ ] File system architecture
- [ ] XFS
- [ ] ext4
- [ ] VFAT
- [ ] Mount points
- [ ] Persistent mounting
- [ ] The fstab configuration
- [ ] File system UUIDs and labels
- [ ] Swap and virtual memory
- [ ] File system expansion

#### Practical Labs

- [ ] Create XFS file systems.
- [ ] Create ext4 file systems.
- [ ] Create VFAT file systems.
- [ ] Mount and unmount file systems.
- [ ] Configure persistent mounts using UUIDs and labels.
- [ ] Extend logical volumes and file systems.
- [ ] Preserve existing data during expansion.
- [ ] Configure additional swap.
- [ ] Configure persistent swap.
- [ ] Troubleshoot incorrect fstab configurations.

#### Mission Challenge

Configure multiple persistent file systems and swap using unused virtual storage.

#### Completion Criteria

- Explain the relationship between storage devices and file systems.
- Verify all mounts and swap configurations.
- Confirm configuration persistence after reboot.

---

### Day 06 — NFS, Autofs and Storage Integration

**Mission:** Configure remote storage and reinforce local storage administration.

#### Conceptual Learning

- [ ] Network file systems
- [ ] NFS client-server architecture
- [ ] NFS exports
- [ ] Persistent remote mounts
- [ ] Autofs architecture
- [ ] Direct and indirect maps
- [ ] On-demand mounting
- [ ] Storage troubleshooting

#### Practical Labs

- [ ] Access an NFS share from a second server.
- [ ] Configure persistent NFS mounts.
- [ ] Configure direct Autofs maps.
- [ ] Configure indirect Autofs maps.
- [ ] Verify automatic mounting.
- [ ] Troubleshoot remote mount failures.
- [ ] Repeat LVM configuration from unused disks.
- [ ] Repeat file system expansion.
- [ ] Configure shared storage directories.

#### Mission Challenge

Configure a server with local LVM storage, persistent swap, and automatically mounted remote directories.

#### Completion Criteria

- Explain the difference between persistent mounts and on-demand mounts.
- Configure NFS and Autofs independently.
- Verify all storage configurations after reboot.

---

### Day 07 — Linux Networking

**Mission:** Configure and troubleshoot Linux network connectivity.

#### Conceptual Learning

- [ ] Network interfaces
- [ ] IPv4 and IPv6
- [ ] Subnets and prefixes
- [ ] Default gateways
- [ ] Routing tables
- [ ] DNS and hostname resolution
- [ ] TCP and UDP
- [ ] Ports and listening services
- [ ] NetworkManager architecture

#### Practical Labs

- [ ] Configure static IPv4 addresses.
- [ ] Configure static IPv6 addresses.
- [ ] Configure gateways and DNS servers.
- [ ] Configure system hostnames.
- [ ] Configure local hostname resolution.
- [ ] Configure persistent network connections.
- [ ] Enable network services at boot.
- [ ] Inspect listening ports.
- [ ] Troubleshoot connectivity failures.

#### Mission Challenge

Configure two Linux servers to communicate using IP addresses and hostnames, then diagnose deliberately broken network configurations.

#### Completion Criteria

- Explain how network traffic reaches an application.
- Configure networking independently.
- Troubleshoot connectivity within 15 minutes.

---

### Day 08 — Users, Permissions, SSH and Firewall

**Mission:** Understand and implement traditional Linux access control and network security.

#### Conceptual Learning

- [ ] Linux users and groups
- [ ] User and group identifiers
- [ ] Discretionary access control
- [ ] Standard file permissions
- [ ] Special permissions
- [ ] Default permissions and umask
- [ ] Password aging
- [ ] Privileged access and sudo
- [ ] SSH public-key authentication
- [ ] Firewalld zones
- [ ] Runtime and permanent firewall rules

#### Practical Labs

- [ ] Create and modify users and groups.
- [ ] Configure password aging.
- [ ] Configure group membership.
- [ ] Configure shared group directories.
- [ ] Configure default file permissions.
- [ ] Configure restricted sudo access.
- [ ] Configure SSH key-based authentication.
- [ ] Configure firewall services and ports.
- [ ] Configure permanent firewall rules.
- [ ] Troubleshoot permission and connectivity failures.

#### Mission Challenge

Configure a secure multi-user server with shared directories, delegated administrative privileges, SSH authentication, and restricted network access.

#### Completion Criteria

- Explain how Linux determines access permissions.
- Verify user access and SSH authentication.
- Verify firewall configuration persistence.

---

### Day 09 — SELinux Administration

**Mission:** Develop a strong understanding of mandatory access control and SELinux troubleshooting.

#### Conceptual Learning

- [ ] Mandatory access control
- [ ] SELinux architecture
- [ ] SELinux operating modes
- [ ] Security contexts
- [ ] Process and file labels
- [ ] SELinux policies
- [ ] SELinux booleans
- [ ] SELinux port labels
- [ ] Access denial troubleshooting

#### Practical Labs

- [ ] Configure SELinux enforcing and permissive modes.
- [ ] Identify file and process contexts.
- [ ] Configure persistent file contexts.
- [ ] Restore default file contexts.
- [ ] Configure SELinux port labels.
- [ ] Manage SELinux booleans.
- [ ] Analyze SELinux access denials.
- [ ] Troubleshoot service restrictions.
- [ ] Verify SELinux configuration persistence.

#### Mission Challenge

Configure an Apache web server using a nonstandard document directory and TCP port while maintaining SELinux enforcing mode.

#### Completion Criteria

- Explain the relationship between DAC and MAC.
- Resolve SELinux restrictions without disabling SELinux.
- Verify remote access and persistence after reboot.

---

### Day 10 — Systemd, Scheduling and Maintenance

**Mission:** Manage Linux services, scheduling, and persistent system configurations.

#### Conceptual Learning

- [ ] Systemd architecture
- [ ] Systemd units
- [ ] Service dependencies
- [ ] Systemd targets
- [ ] Systemd timers
- [ ] Cron scheduling
- [ ] One-time scheduling with at
- [ ] Time synchronization
- [ ] Bootloader configuration

#### Practical Labs

- [ ] Start, stop, enable, and disable services.
- [ ] Create a custom systemd service.
- [ ] Configure systemd timers.
- [ ] Configure user cron jobs.
- [ ] Configure system-wide cron jobs.
- [ ] Schedule one-time tasks.
- [ ] Configure Chrony time synchronization.
- [ ] Configure default boot targets.
- [ ] Modify bootloader settings.
- [ ] Troubleshoot failed services.

#### Mission Challenge

Create an automated backup service using a Bash script and systemd timer.

#### Completion Criteria

- Explain the difference between starting and enabling a service.
- Verify scheduled tasks actually execute.
- Verify service persistence after reboot.

---

### Day 11 — System Operations, Boot and Recovery

**Mission:** Develop system operation, troubleshooting, and recovery skills.

#### Conceptual Learning

- [ ] Linux boot process
- [ ] GRUB bootloader
- [ ] Initramfs
- [ ] Process management
- [ ] Process signals
- [ ] Process priorities
- [ ] System logging
- [ ] Persistent journals
- [ ] Performance tuning
- [ ] Rescue and emergency environments

#### Practical Labs

- [ ] Recover a root password on a lab VM.
- [ ] Boot into alternative system targets.
- [ ] Identify resource-intensive processes.
- [ ] Terminate processes.
- [ ] Modify process priorities.
- [ ] Configure system tuning profiles.
- [ ] Configure persistent system journals.
- [ ] Analyze system and service logs.
- [ ] Troubleshoot boot failures.
- [ ] Recover failed system services.
- [ ] Securely transfer files between systems.

#### Mission Challenge

Recover a broken virtual machine containing storage, service, and boot configuration failures.

#### Completion Criteria

- Explain the Linux boot process.
- Diagnose failures using system logs.
- Recover the lab system within 30 minutes.

---

### Day 12 — Mock Examination 01

**Mission:** Establish a practical performance baseline.

#### Examination Conditions

- [ ] Three-hour time limit.
- [ ] Clean RHEL 10 lab environment.
- [ ] No internet access.
- [ ] No AI assistance.
- [ ] No personal study notes.
- [ ] Local system documentation permitted.
- [ ] Reboot and persistence verification.

#### Post-Exam Activities

- [ ] Calculate practice score.
- [ ] Identify failed objectives.
- [ ] Classify conceptual and implementation gaps.
- [ ] Document time management issues.
- [ ] Update the progress tracker.

**Internal target:** At least 75%.

---

### Day 13 — Targeted Remediation and Integrated Labs

**Mission:** Eliminate weaknesses identified during the first mock examination.

#### Activities

- [ ] Review failed examination objectives.
- [ ] Revisit misunderstood concepts.
- [ ] Repeat failed implementations.
- [ ] Complete additional shell scripting exercises.
- [ ] Repeat storage configuration from unused disks.
- [ ] Repeat networking and security configuration.
- [ ] Troubleshoot deliberately broken configurations.
- [ ] Verify configuration persistence.

#### Integrated Challenge

Deploy a secure Linux service using:

- LVM storage
- Persistent file systems
- NetworkManager
- Systemd
- Firewalld
- SELinux
- Bash automation

#### Completion Criteria

- Successfully repeat previously failed tasks.
- Explain the root cause of each previous failure.
- Complete integrated tasks independently.

---

### Day 14 — Mock Examination 02

**Mission:** Measure improvement after targeted remediation.

#### Activities

- [ ] Complete a new three-hour mock examination.
- [ ] Verify persistent configurations.
- [ ] Compare performance with Mock Examination 01.
- [ ] Identify remaining weaknesses.
- [ ] Repeat failed exercises.
- [ ] Update the progress tracker.

**Internal target:** At least 85%.

---

### Day 15 — Final Mock Examination and Readiness Assessment

**Mission:** Validate independent mastery and determine exam readiness.

#### Activities

- [ ] Complete a third, previously unseen mock examination.
- [ ] Verify configuration persistence.
- [ ] Evaluate conceptual understanding.
- [ ] Evaluate independent implementation.
- [ ] Review time management.
- [ ] Review remaining knowledge gaps.
- [ ] Complete the final mastery assessment.
- [ ] Make the examination readiness decision.

**Internal target:** At least 90%.

## 7. Mastery Levels

| Level | Description |
|---|---|
| L0 | Objective not yet assessed |
| L1 | Can explain the underlying concept |
| L2 | Can implement with guidance |
| L3 | Can implement independently |
| L4 | Can implement, troubleshoot, and verify persistence |

## 8. Readiness Criteria

| Metric | Target |
|---|---|
| Final mock examination score | At least 90% |
| Conceptual assessment | At least 85% |
| Independent implementation | At least 90% |
| Critical objective domains | At least 80% each |
| Required configuration persistence | 100% |
| Mock examination duration | Within 180 minutes |

These are internal preparation benchmarks and do not represent official Red Hat examination scoring criteria.

## 9. Training Rules

- Practice on disposable RHEL 10 virtual machines.
- Understand concepts before memorizing commands.
- Complete independent exercises before reviewing solutions.
- Use local documentation during mock examinations.
- Verify configurations rather than assuming success.
- Validate persistence after reboot where required.
- Document mistakes and troubleshooting procedures.
- Repeat critical objectives until independently mastered.
- Avoid confidential examination content and exam dumps.

## 10. Daily Deliverables

Each completed training day should produce:

- Conceptual notes
- Guided lab documentation
- Independent practice exercises
- Configuration verification evidence
- Troubleshooting notes
- Assessment results
- Updated progress tracker
- Git commit

## 11. References

- [Official RHCSA EX200 Objectives](https://www.redhat.com/en/services/training/ex200-red-hat-certified-system-administrator-rhcsa-exam)
- [RHEL 10 Documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10)

## 12. Final Objective

Develop the ability to understand, configure, maintain, and troubleshoot Linux systems independently while preparing for the RHCSA certification examination.