# 🗺️ Linux Administrator Learning Roadmap

> A structured, progressive learning path for aspiring and practicing Linux System Administrators, Infrastructure Engineers, DevOps Engineers, and SREs.

---

## 📌 How to Use This Roadmap

1. Follow the phases in order — each phase builds on the previous
2. Do not skip foundational topics even if you have some experience
3. Practice every concept hands-on in a lab environment
4. Use the interview question folders to test your knowledge after each phase
5. Revisit advanced topics regularly as your experience grows

---

## 🟢 Phase 1 — Linux Foundations (Weeks 1–3)

> Goal: Understand the Linux operating system, file system, and basic command-line usage.

### Topics
- Linux architecture and distributions
- Linux kernel basics
- Shell basics (bash, sh)
- Linux file system hierarchy (FHS)
- Boot process (BIOS/UEFI → GRUB2 → initramfs → systemd)
- systemd fundamentals (units, targets, services)
- Runlevels and systemd targets
- Basic command-line usage

### Key Commands to Master
- `ls`, `cd`, `pwd`, `mkdir`, `rm`, `cp`, `mv`, `touch`
- `cat`, `less`, `more`, `head`, `tail`
- `man`, `info`, `help`, `whatis`
- `uname`, `hostname`, `date`, `uptime`
- `systemctl`, `journalctl`

### Practice Resources
- [01 — Linux Fundamentals](./01_Linux_Fundamentals/README.md)

---

## 🟢 Phase 2 — File & User Management (Weeks 4–5)

> Goal: Master file operations, permissions, and user/group administration.

### Topics
- File and directory operations
- File permissions (chmod, chown, chgrp)
- Special permissions (setuid, setgid, sticky bit)
- Hard links and symbolic links
- File attributes (chattr, lsattr)
- File compression and archiving (tar, gzip, bzip2, xz)
- Searching files (find, locate, grep)
- File editing (vim, nano, sed, awk)
- User management (useradd, usermod, userdel)
- Group management (groupadd, groupmod, groupdel)
- Password policies and aging
- Sudo configuration
- PAM basics
- ACLs (setfacl, getfacl)

### Key Commands to Master
- `chmod`, `chown`, `chgrp`, `umask`
- `find`, `locate`, `grep`, `awk`, `sed`
- `tar`, `gzip`, `bzip2`, `xz`, `zip`
- `useradd`, `usermod`, `userdel`, `passwd`, `chage`
- `groupadd`, `groupmod`, `groupdel`
- `visudo`, `su`, `sudo`
- `setfacl`, `getfacl`

### Practice Resources
- [02 — File & Directory Management](./02_File_Directory_Management/README.md)
- [03 — User & Group Administration](./03_User_Group_Administration/README.md)

---

## 🟡 Phase 3 — Process & Package Management (Weeks 6–7)

> Goal: Manage running processes, services, and software packages effectively.

### Topics
- Process states and monitoring
- Background and foreground jobs
- Process priorities (nice, renice, ionice)
- Signals (kill, killall, pkill)
- Service management with systemd
- System monitoring tools (top, htop, ps, vmstat)
- RPM package management
- YUM/DNF package management
- Repository configuration and management
- Dependency management
- Package troubleshooting

### Key Commands to Master
- `ps`, `top`, `htop`, `pstree`, `pgrep`
- `kill`, `killall`, `pkill`, `nice`, `renice`
- `jobs`, `bg`, `fg`, `nohup`
- `systemctl`, `service`
- `rpm`, `dnf`, `yum`
- `dnf repoquery`, `rpm -V`, `rpm2cpio`

### Practice Resources
- [04 — Process Management](./04_Process_Management/README.md)
- [05 — Package Management](./05_Package_Management/README.md)

---

## 🟡 Phase 4 — Storage Administration (Weeks 8–9)

> Goal: Manage disks, partitions, filesystems, LVM, RAID, and storage technologies.

### Topics
- Disk partitioning (MBR vs GPT, fdisk, gdisk, parted)
- Filesystem types (ext4, XFS, Btrfs)
- Mounting and unmounting filesystems
- `/etc/fstab` configuration
- LVM (PV, VG, LV management)
- Swap management
- Software RAID with mdadm
- Stratis storage
- VDO (Virtual Data Optimizer)
- Disk troubleshooting

### Key Commands to Master
- `fdisk`, `gdisk`, `parted`, `lsblk`, `blkid`
- `mkfs`, `fsck`, `tune2fs`, `xfs_repair`
- `mount`, `umount`, `df`, `du`
- `pvcreate`, `vgcreate`, `lvcreate`, `lvextend`, `lvreduce`
- `mdadm`, `pvdisplay`, `vgdisplay`, `lvdisplay`
- `stratis`, `vdo`

### Practice Resources
- [06 — Storage Administration](./06_Storage_Administration/README.md)

---

## 🟡 Phase 5 — Linux Networking (Weeks 10–11)

> Goal: Configure and troubleshoot Linux networking including interfaces, routing, DNS, and DHCP.

### Topics
- OSI and TCP/IP models
- IPv4/IPv6 addressing and CIDR
- Network interface configuration
- Static and dynamic IP configuration
- Routing configuration
- DNS client configuration
- DHCP client configuration
- Hostname configuration
- Network troubleshooting tools

### Key Commands to Master
- `ip addr`, `ip link`, `ip route`, `ip neigh`
- `nmcli`, `nmtui`
- `ping`, `traceroute`, `mtr`
- `ss`, `netstat`
- `dig`, `nslookup`, `host`
- `curl`, `wget`
- `tcpdump`, `nmap`
- `ethtool`

### Practice Resources
- [07 — Linux Networking](./07_Linux_Networking/README.md)
- [08 — Network Tools](./08_Network_Tools/README.md)

---

## 🟡 Phase 6 — SSH & Security Administration (Weeks 12–13)

> Goal: Secure remote access, implement SELinux, firewall rules, and system hardening.

### Topics
- SSH configuration and key-based authentication
- SCP, SFTP, rsync
- SSH tunneling and port forwarding
- SELinux (enforcing, permissive, contexts, policies)
- Firewalld zones and rules
- IPTables basics
- Security hardening
- Audit logging (auditd)
- Fail2ban

### Key Commands to Master
- `ssh`, `ssh-keygen`, `ssh-copy-id`, `scp`, `sftp`, `rsync`
- `getenforce`, `setenforce`, `sestatus`
- `semanage`, `restorecon`, `chcon`, `audit2allow`
- `firewall-cmd`
- `iptables`, `nftables`
- `auditctl`, `ausearch`, `aureport`
- `fail2ban-client`

### Practice Resources
- [09 — SSH & Remote Administration](./09_SSH_Remote_Administration/README.md)
- [10 — Security Administration](./10_Security_Administration/README.md)

---

## 🔴 Phase 7 — Service & Server Administration (Weeks 14–16)

> Goal: Deploy, configure, and manage enterprise Linux services.

### Topics
- Apache HTTPD and Nginx web servers
- FTP server (vsftpd)
- NFS server and client
- Samba file sharing
- BIND DNS server
- DHCP server (dhcpd)
- Postfix mail server basics
- Squid proxy server

### Key Commands to Master
- `httpd`, `nginx`, `apachectl`
- `vsftpd`
- `exportfs`, `showmount`, `mount.nfs`
- `smbclient`, `testparm`
- `named`, `named-checkconf`, `named-checkzone`
- `dhcpd`
- `postfix`, `postqueue`, `mailq`
- `squid`

### Practice Resources
- [11 — Service & Server Administration](./11_Service_Server_Administration/README.md)

---

## 🔴 Phase 8 — Monitoring, Logging & Automation (Weeks 17–19)

> Goal: Implement comprehensive monitoring, log management, and task automation.

### Topics
- CPU, memory, disk, and network monitoring
- Performance tuning
- rsyslog configuration
- journalctl and systemd-journald
- logrotate
- Cron jobs and at jobs
- Shell scripting and bash automation
- systemd timer units

### Key Commands to Master
- `top`, `htop`, `vmstat`, `iostat`, `sar`, `mpstat`
- `free`, `lsof`, `strace`, `perf`
- `journalctl`, `logger`
- `logrotate`
- `crontab`, `at`, `anacron`
- `bash`, `sh`, `awk`, `sed`, `grep`

### Practice Resources
- [12 — System Monitoring & Performance](./12_System_Monitoring_Performance/README.md)
- [13 — Log Management](./13_Log_Management/README.md)
- [14 — Task Automation](./14_Task_Automation/README.md)

---

## 🔴 Phase 9 — Backup, Recovery & Virtualization (Weeks 20–21)

> Goal: Implement backup strategies, disaster recovery, and manage virtual machines and containers.

### Topics
- Backup strategies (full, incremental, differential)
- rsync and tar backups
- LVM snapshots for backup
- Rescue mode and emergency mode
- GRUB2 recovery
- KVM virtualization
- Podman and Docker containers
- Container networking and storage

### Key Commands to Master
- `rsync`, `tar`, `dd`
- `lvmsnapshot`
- `virsh`, `virt-install`, `virt-manager`
- `podman`, `docker`
- `buildah`, `skopeo`

### Practice Resources
- [15 — Backup & Recovery](./15_Backup_Recovery/README.md)
- [16 — Virtualization & Containers](./16_Virtualization_Containers/README.md)

---

## 🔴 Phase 10 — Cloud, DevOps & Advanced Topics (Weeks 22–24)

> Goal: Apply Linux skills in cloud environments and DevOps workflows.

### Topics
- AWS and Azure Linux administration
- Cloud-init and instance configuration
- Git version control
- CI/CD pipeline basics
- Ansible configuration management
- Terraform infrastructure as code
- Kubernetes basics
- Advanced troubleshooting
- Network administration (bonding, VLANs, routing)
- Server administration (HA, clustering, capacity planning)

### Key Commands to Master
- `aws`, `az` (CLI tools)
- `git`
- `ansible`, `ansible-playbook`
- `terraform`
- `kubectl`

### Practice Resources
- [17 — Cloud & DevOps Basics](./17_Cloud_DevOps_Basics/README.md)
- [18 — Troubleshooting](./18_Troubleshooting/README.md)
- [19 — Linux Network Administrator](./19_Linux_Network_Administrator/README.md)
- [20 — Linux Server Administrator](./20_Linux_Server_Administrator/README.md)

---

## 📊 Skill Level Progression

| Phase | Level | Focus |
|-------|-------|-------|
| 1–2 | 🟢 Junior | Fundamentals, file system, basic administration |
| 3–4 | 🟢 Junior+ | Processes, packages, storage |
| 5–6 | 🟡 Mid-Level | Networking, security, SSH |
| 7–8 | 🟡 Mid-Level+ | Services, monitoring, automation |
| 9–10 | 🔴 Senior | Backup, virtualization, cloud, advanced topics |

---

## 🎯 Certification Alignment

| Certification | Relevant Phases |
|---------------|-----------------|
| RHCSA (Red Hat Certified System Administrator) | Phases 1–6 |
| RHCE (Red Hat Certified Engineer) | Phases 7–9 |
| Linux+ (CompTIA) | Phases 1–7 |
| LFCS (Linux Foundation Certified SysAdmin) | Phases 1–8 |
| CKA (Certified Kubernetes Administrator) | Phase 10 |
| AWS SysOps Administrator | Phase 10 |

---

## 🔁 Continuous Learning

After completing all phases:

1. **Practice daily** — Set up a home lab with VMs or use cloud free tiers
2. **Contribute to open source** — Linux-based projects on GitHub
3. **Follow industry news** — Linux kernel releases, RHEL updates, security advisories
4. **Join communities** — Reddit r/linuxadmin, Linux Foundation forums, Stack Exchange
5. **Build real projects** — Deploy a complete web stack, implement monitoring, automate provisioning
6. **Review checklists regularly** — Use the checklists in this repository for self-assessment

---

*Use this roadmap alongside the interview question folders for maximum preparation effectiveness.*
