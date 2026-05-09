# Linux Fundamentals Interview Questions

---

## Core Concepts

1. What are the main components of the Linux operating system architecture?
2. How does the Linux kernel differ from a Linux distribution?
3. What is the role of the init process in Linux, and what PID does it always hold?
4. What is the difference between a monolithic kernel and a microkernel, and which type is Linux?
5. What are the different types of Linux shells, and how do you identify the current shell in use?
6. What is the Linux file system hierarchy standard (FHS), and what is the purpose of each top-level directory?
7. What is the difference between `/bin`, `/sbin`, `/usr/bin`, and `/usr/sbin`?
8. What is the purpose of the `/proc` filesystem, and how is it used for system introspection?
9. What is the difference between a hard link and a symbolic link at the inode level?
10. What are runlevels in SysVinit, and what are their equivalent systemd targets?
11. What is the difference between BIOS-based and UEFI-based boot processes?
12. What is the role of GRUB2 in the Linux boot process?
13. What is the difference between the `/etc/profile`, `/etc/bashrc`, `~/.bash_profile`, and `~/.bashrc` files?
14. What is the purpose of the `/sys` filesystem, and how does it differ from `/proc`?
15. What is the difference between a process, a thread, and a daemon in Linux?
16. What are kernel modules, and how are they loaded and unloaded at runtime?
17. What is the significance of the `/etc/fstab` file, and what happens if it contains an error at boot time?
18. What is the difference between `uname -r` and `uname -a` output?

---

## Intermediate Concepts

1. How does the Linux boot process proceed from power-on to a login prompt, step by step?
2. What is the role of `initramfs` (initial RAM filesystem) during the boot process?
3. How does systemd differ from SysVinit in terms of service startup and dependency management?
4. What is a systemd unit file, and what are the key sections within it?
5. How do you change the default systemd boot target permanently?
6. What is the purpose of `systemd-journald`, and how does it differ from traditional syslog?
7. How does the Linux kernel handle hardware device detection and driver loading at boot?
8. What is `udev`, and what role does it play in device management?
9. What is the difference between `systemctl enable`, `systemctl start`, and `systemctl mask`?
10. How do you configure GRUB2 to pass kernel parameters at boot time?
11. What is the purpose of the `/etc/sysctl.conf` file, and how do you apply changes without rebooting?
12. What is the difference between `dmesg` and `journalctl -k` for kernel message inspection?

---

## Advanced Concepts

1. How does the Linux kernel scheduler determine CPU time allocation for processes?
2. What is NUMA (Non-Uniform Memory Access), and how does it affect Linux performance on multi-socket systems?
3. How does the Linux virtual memory subsystem handle memory overcommitment?
4. What is the OOM (Out-of-Memory) killer, and how do you configure OOM score adjustments for critical processes?
5. What is the difference between kernel space and user space, and how do system calls bridge them?
6. How does cgroups (control groups) work, and how is it used by systemd and containers?
7. What is the Linux namespaces feature, and which namespaces are used by container technologies?
8. How do you compile and install a custom Linux kernel on a production system safely?

---

## Scenario-Based Questions

1. A server boots to an emergency shell instead of the normal login prompt. What are the first steps you take to diagnose and recover the system?
2. After a kernel update, the system fails to boot and drops to the GRUB2 rescue prompt. How do you recover the system?
3. A critical production server is running an old kernel with a known security vulnerability. How do you plan and execute a kernel update with minimal downtime?
4. A new server is provisioned but boots into the wrong systemd target, preventing normal services from starting. How do you identify and correct this?
5. The `/proc/sys/vm/overcommit_memory` setting is causing application crashes on a database server. How do you investigate and tune this parameter?

---

## Troubleshooting Questions

1. A system hangs during boot at the "Starting systemd-udevd" stage. What are the possible causes and how do you troubleshoot?
2. After modifying `/etc/default/grub`, the system fails to find the root filesystem. What steps do you take to recover?
3. A kernel module fails to load with a "module not found" error after a kernel upgrade. How do you resolve this?
4. The system clock is drifting significantly on a production server. How do you diagnose and fix time synchronization issues?
5. A server shows high system CPU usage but no obvious process is responsible. How do you investigate kernel-level CPU consumption?

---

## Security Questions

1. How do you restrict kernel module loading to prevent unauthorized modules from being inserted into a production system?
2. How do you configure GRUB2 with a password to prevent unauthorized boot parameter modification?
3. What kernel parameters in `/proc/sys/kernel` are critical for hardening a production Linux server?

---

## Monitoring & Performance Questions

1. How do you use `vmstat` output to determine if a system is experiencing memory pressure or CPU scheduling issues?
2. What information does `/proc/loadavg` provide, and how do you interpret load average values relative to CPU count?
3. How do you monitor kernel ring buffer messages in real time on a production system?

---

## Automation Questions

1. How do you automate kernel parameter tuning across a fleet of servers using a configuration management tool?
2. How do you write a script to verify that all required kernel modules are loaded after a system reboot?

---

## Real-Time Production Issues

1. A production server running RHEL 8 suddenly reboots without any prior warning. What logs and system files do you examine first to determine the cause?
2. After a power failure, a server boots but systemd reports multiple failed units. How do you systematically identify and recover the failed services?
3. A Linux server's `/boot` partition is 100% full, preventing kernel updates. How do you safely clean up the `/boot` partition without breaking the system?
4. A server is stuck in an infinite reboot loop after a failed OS update. How do you interrupt the loop and recover the system?
5. The system time on a production server jumped forward by several hours, causing application authentication failures. How do you investigate and resolve this without causing further disruption?
