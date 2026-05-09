# 🐧 Linux Administrator Interview Questions Repository

> A professional, enterprise-grade collection of Linux Administrator interview questions for System Administrators, Linux Engineers, Infrastructure Engineers, DevOps Engineers, and Site Reliability Engineers (SREs).

---

## 📋 Table of Contents

| # | Domain | Topics Covered |
|---|--------|----------------|
| 01 | [Linux Fundamentals](./01_Linux_Fundamentals/README.md) | Architecture, Kernel, Shell, Boot Process, systemd, File Hierarchy |
| 02 | [File & Directory Management](./02_File_Directory_Management/README.md) | Permissions, Links, Attributes, Compression, Searching, Editing |
| 03 | [User & Group Administration](./03_User_Group_Administration/README.md) | Users, Groups, Passwords, Sudo, PAM, ACLs, Authentication |
| 04 | [Process Management](./04_Process_Management/README.md) | Monitoring, Jobs, Priorities, Signals, Services, System Tools |
| 05 | [Package Management](./05_Package_Management/README.md) | RPM, YUM/DNF, Repositories, Dependencies, Troubleshooting |
| 06 | [Storage Administration](./06_Storage_Administration/README.md) | Partitioning, Filesystems, LVM, RAID, Stratis, VDO, Swap |
| 07 | [Linux Networking](./07_Linux_Networking/README.md) | OSI/TCP-IP, IPv4/IPv6, CIDR, Routing, DNS, DHCP, Interfaces |
| 08 | [Network Tools](./08_Network_Tools/README.md) | ping, traceroute, ip, ss, tcpdump, nmap, dig, curl, nmcli |
| 09 | [SSH & Remote Administration](./09_SSH_Remote_Administration/README.md) | SSH Config, Key Auth, SCP, SFTP, Rsync, Remote Admin |
| 10 | [Security Administration](./10_Security_Administration/README.md) | SELinux, Firewalld, IPTables, Hardening, Audit, Fail2ban |
| 11 | [Service & Server Administration](./11_Service_Server_Administration/README.md) | Apache, Nginx, FTP, NFS, Samba, DNS, DHCP, Mail, Proxy |
| 12 | [System Monitoring & Performance](./12_System_Monitoring_Performance/README.md) | CPU, Memory, Disk, Network Monitoring, Performance Tuning |
| 13 | [Log Management](./13_Log_Management/README.md) | rsyslog, journalctl, logrotate, System & Application Logs |
| 14 | [Task Automation](./14_Task_Automation/README.md) | Cron, At Jobs, Shell Scripting, Bash Scripting, Automation |
| 15 | [Backup & Recovery](./15_Backup_Recovery/README.md) | Strategies, rsync, tar, Snapshots, Disaster Recovery, Rescue Mode |
| 16 | [Virtualization & Containers](./16_Virtualization_Containers/README.md) | KVM, VMs, Podman, Docker, Container Networking & Storage |
| 17 | [Cloud & DevOps Basics](./17_Cloud_DevOps_Basics/README.md) | AWS/Azure Linux, Git, CI/CD, Infrastructure Basics |
| 18 | [Troubleshooting](./18_Troubleshooting/README.md) | Boot, Network, Service, Disk, Performance, Kernel Issues |
| 19 | [Linux Network Administrator](./19_Linux_Network_Administrator/README.md) | Routing, VLANs, Bonding, DNS/DHCP Admin, VPN, Load Balancing |
| 20 | [Linux Server Administrator](./20_Linux_Server_Administrator/README.md) | Web/DB/File/Mail Servers, HA, Storage, Security, Patching |

---

## 📚 Additional Resources

| Resource | Description |
|----------|-------------|
| [🗺️ Learning Roadmap](./ROADMAP.md) | Structured Linux Administrator learning path |
| [🔧 Troubleshooting Checklist](./TROUBLESHOOTING_CHECKLIST.md) | Systematic Linux troubleshooting guide |
| [🌐 Networking Checklist](./NETWORKING_CHECKLIST.md) | Linux networking configuration & troubleshooting checklist |
| [🔒 Security Hardening Checklist](./SECURITY_HARDENING_CHECKLIST.md) | Linux security hardening best practices |
| [⚡ Performance Tuning Checklist](./PERFORMANCE_TUNING_CHECKLIST.md) | Linux performance optimization checklist |
| [🖥️ Server Administration Checklist](./SERVER_ADMINISTRATION_CHECKLIST.md) | Linux server administration best practices |
| [⚡ Rapid Fire Questions](./RAPID_FIRE_QUESTIONS.md) | Quick-fire interview questions for fast revision |

---

## 🎯 Who Is This For?

- **Junior Linux Administrators** — Preparing for entry-level sysadmin roles
- **Senior Linux Engineers** — Refreshing knowledge for senior/lead positions
- **Infrastructure Engineers** — Covering storage, networking, and server topics
- **DevOps Engineers** — Linux fundamentals, containers, cloud, and automation
- **Site Reliability Engineers (SREs)** — Monitoring, performance, and incident response
- **Network Administrators** — Linux-based networking and firewall management
- **Security Engineers** — SELinux, hardening, audit, and access control

---

## 🏗️ Repository Structure

```
Linux_Interview_Questions/
├── README.md                          ← You are here
├── ROADMAP.md                         ← Learning roadmap
├── RAPID_FIRE_QUESTIONS.md            ← Quick revision questions
├── TROUBLESHOOTING_CHECKLIST.md       ← Troubleshooting guide
├── NETWORKING_CHECKLIST.md            ← Networking checklist
├── SECURITY_HARDENING_CHECKLIST.md    ← Security checklist
├── PERFORMANCE_TUNING_CHECKLIST.md    ← Performance checklist
├── SERVER_ADMINISTRATION_CHECKLIST.md ← Server admin checklist
├── 01_Linux_Fundamentals/
│   └── README.md
├── 02_File_Directory_Management/
│   └── README.md
├── 03_User_Group_Administration/
│   └── README.md
├── 04_Process_Management/
│   └── README.md
├── 05_Package_Management/
│   └── README.md
├── 06_Storage_Administration/
│   └── README.md
├── 07_Linux_Networking/
│   └── README.md
├── 08_Network_Tools/
│   └── README.md
├── 09_SSH_Remote_Administration/
│   └── README.md
├── 10_Security_Administration/
│   └── README.md
├── 11_Service_Server_Administration/
│   └── README.md
├── 12_System_Monitoring_Performance/
│   └── README.md
├── 13_Log_Management/
│   └── README.md
├── 14_Task_Automation/
│   └── README.md
├── 15_Backup_Recovery/
│   └── README.md
├── 16_Virtualization_Containers/
│   └── README.md
├── 17_Cloud_DevOps_Basics/
│   └── README.md
├── 18_Troubleshooting/
│   └── README.md
├── 19_Linux_Network_Administrator/
│   └── README.md
└── 20_Linux_Server_Administrator/
    └── README.md
```

---

## 📊 Question Statistics

| Category | Questions |
|----------|-----------|
| Core Concepts | ~15–20 per topic |
| Scenario-Based | ~3–5 per topic |
| Troubleshooting | ~3–5 per topic |
| Security | ~2–3 per topic |
| Automation | ~2–3 per topic |
| **Total Estimated** | **~400+ unique questions** |

---

## 🚀 How to Use This Repository

1. **Start with the Roadmap** — Follow [`ROADMAP.md`](./ROADMAP.md) to understand the learning sequence
2. **Study by Domain** — Work through each numbered folder in order
3. **Practice Rapid Fire** — Use [`RAPID_FIRE_QUESTIONS.md`](./RAPID_FIRE_QUESTIONS.md) for quick revision
4. **Use Checklists** — Reference checklists during mock interviews and real-world tasks
5. **Focus on Scenarios** — Pay special attention to Scenario-Based and Troubleshooting sections

---

## 🏷️ Difficulty Levels

| Level | Description |
|-------|-------------|
| 🟢 **Core Concepts** | Foundational knowledge expected from all candidates |
| 🟡 **Intermediate** | Mid-level operational and configuration knowledge |
| 🔴 **Advanced** | Deep technical expertise and architectural understanding |
| 🔵 **Scenario-Based** | Real-world problem-solving and decision-making |
| ⚫ **Production Issues** | Enterprise-grade incident response and recovery |

---

## 📌 Interview Preparation Tips

- Focus on **hands-on command-line** knowledge
- Practice **log analysis** and **service recovery** scenarios
- Understand **SELinux** context and **firewall** rule management
- Be comfortable with **LVM**, **RAID**, and **storage troubleshooting**
- Know **systemd** unit files, targets, and service management
- Practice **shell scripting** and **cron job** automation
- Understand **container** basics with Podman and Docker
- Be familiar with **cloud Linux** administration concepts

---

*Maintained for Linux System Administrators, Infrastructure Engineers, DevOps Engineers, and SREs preparing for technical interviews.*
