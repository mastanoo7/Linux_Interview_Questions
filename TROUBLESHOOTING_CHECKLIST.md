# 🔧 Linux Troubleshooting Checklist

> A systematic checklist for diagnosing and resolving Linux system issues in production environments.

---

## 🚨 Initial Triage (First 5 Minutes)

### System Accessibility
- [ ] Can you SSH to the server?
- [ ] Is the server responding to ping?
- [ ] Do you have out-of-band/console access if SSH fails?
- [ ] Is the server reachable from multiple network paths?

### Quick System Health Check
- [ ] Run `uptime` — check load average vs CPU count
- [ ] Run `top` or `htop` — identify CPU/memory consumers
- [ ] Run `df -h` — check disk space on all filesystems
- [ ] Run `free -m` — check available memory
- [ ] Run `dmesg | tail -50` — check for recent kernel errors
- [ ] Run `journalctl -xe` — check recent system log errors
- [ ] Run `systemctl --failed` — list failed systemd units

---

## 🖥️ CPU Troubleshooting

- [ ] Check overall CPU utilization: `top`, `mpstat -P ALL 1`
- [ ] Identify top CPU-consuming processes: `ps aux --sort=-%cpu | head -20`
- [ ] Check CPU steal time (virtualized environments): `top` → `%st` column
- [ ] Check for CPU throttling: `dmesg | grep -i throttl`
- [ ] Check CPU softirq/hardirq: `top` → `%si`, `%hi` columns
- [ ] Check per-CPU utilization balance: `mpstat -P ALL`
- [ ] Check CPU frequency scaling: `cpupower frequency-info`
- [ ] Check for runaway processes: `pidstat 1 5`
- [ ] Verify CPU affinity settings: `taskset -p <PID>`
- [ ] Check cgroup CPU limits: `systemctl show <service> | grep CPU`

---

## 💾 Memory Troubleshooting

- [ ] Check memory usage: `free -m`, `vmstat -s`
- [ ] Check swap usage and activity: `vmstat 1 5` → `si`, `so` columns
- [ ] Identify memory-consuming processes: `ps aux --sort=-%mem | head -20`
- [ ] Check for memory leaks: `smem -r | head -20`
- [ ] Check OOM killer activity: `dmesg | grep -i "oom\|killed process"`
- [ ] Check `/proc/meminfo` for detailed memory breakdown
- [ ] Check huge pages configuration: `cat /proc/meminfo | grep Huge`
- [ ] Check NUMA memory distribution: `numastat`
- [ ] Check page fault rates: `vmstat 1 5` → `pgfault` column
- [ ] Check slab memory usage: `slabtop`

---

## 💿 Disk & Storage Troubleshooting

- [ ] Check disk space: `df -h`
- [ ] Check inode usage: `df -i`
- [ ] Find large files: `find / -xdev -size +100M -ls 2>/dev/null`
- [ ] Find deleted files still held open: `lsof | grep deleted`
- [ ] Check disk I/O utilization: `iostat -xz 1 5`
- [ ] Identify I/O-heavy processes: `iotop -o`
- [ ] Check disk errors: `dmesg | grep -iE "error|fail|I/O error"`
- [ ] Check filesystem errors: `dmesg | grep -i "EXT4\|XFS\|filesystem"`
- [ ] Check SMART disk health: `smartctl -a /dev/sdX`
- [ ] Check LVM status: `pvs`, `vgs`, `lvs`
- [ ] Check RAID status: `cat /proc/mdstat`
- [ ] Check mount options: `mount | grep <filesystem>`
- [ ] Verify `/etc/fstab` syntax: `mount -a --fake`

---

## 🌐 Network Troubleshooting

- [ ] Check interface status: `ip link show`
- [ ] Check IP addresses: `ip addr show`
- [ ] Check routing table: `ip route show`
- [ ] Test default gateway: `ping -c 4 <gateway>`
- [ ] Test DNS resolution: `dig google.com`
- [ ] Check listening ports: `ss -tulnp`
- [ ] Check established connections: `ss -tnp state established`
- [ ] Check for packet drops/errors: `ip -s link show`
- [ ] Check firewall rules: `firewall-cmd --list-all`
- [ ] Check iptables rules: `iptables -L -n -v`
- [ ] Trace network path: `traceroute <destination>`
- [ ] Check DNS configuration: `cat /etc/resolv.conf`
- [ ] Check `/etc/hosts` for overrides
- [ ] Check NIC statistics: `ethtool -S <interface>`
- [ ] Check network bonding status: `cat /proc/net/bonding/bondX`

---

## ⚙️ Service Troubleshooting

- [ ] Check service status: `systemctl status <service>`
- [ ] Check service logs: `journalctl -u <service> -n 100`
- [ ] Check service configuration: `systemctl cat <service>`
- [ ] Verify configuration syntax before restart
- [ ] Check service dependencies: `systemctl list-dependencies <service>`
- [ ] Check if port is in use: `ss -tulnp | grep <port>`
- [ ] Check SELinux denials: `ausearch -m avc -ts recent`
- [ ] Check file permissions on service files
- [ ] Check service resource limits: `systemctl show <service> | grep Limit`
- [ ] Attempt manual start with verbose output
- [ ] Check application-specific logs in `/var/log/`

---

## 🔐 Security & Authentication Troubleshooting

- [ ] Check failed login attempts: `grep "Failed password" /var/log/secure`
- [ ] Check locked accounts: `passwd -S <username>`
- [ ] Check account expiry: `chage -l <username>`
- [ ] Check sudo configuration: `visudo -c`
- [ ] Check SELinux status: `sestatus`
- [ ] Check SELinux denials: `sealert -a /var/log/audit/audit.log`
- [ ] Check PAM configuration: `cat /etc/pam.d/<service>`
- [ ] Check SSH configuration: `sshd -T`
- [ ] Check authorized keys permissions: `ls -la ~/.ssh/`
- [ ] Check for unauthorized users: `cat /etc/passwd | grep -v nologin`

---

## 🔄 Boot Troubleshooting

- [ ] Check boot logs: `journalctl -b`
- [ ] Check previous boot logs: `journalctl -b -1`
- [ ] Check GRUB2 configuration: `cat /boot/grub2/grub.cfg`
- [ ] Check initramfs: `lsinitrd`
- [ ] Check failed units at boot: `systemctl --failed`
- [ ] Check filesystem check results: `journalctl -b | grep fsck`
- [ ] Verify kernel version: `uname -r`
- [ ] Check available kernels: `ls /boot/vmlinuz*`
- [ ] Check `/etc/fstab` for errors
- [ ] Verify SELinux relabeling is not pending: `ls /.autorelabel`

---

## 📋 Log Analysis Checklist

- [ ] Check system messages: `journalctl -xe`
- [ ] Check kernel messages: `dmesg | tail -100`
- [ ] Check authentication logs: `tail -100 /var/log/secure`
- [ ] Check cron logs: `grep CRON /var/log/syslog` or `journalctl -u crond`
- [ ] Check mail logs: `tail -100 /var/log/maillog`
- [ ] Check audit logs: `ausearch -ts recent`
- [ ] Check application-specific logs
- [ ] Correlate timestamps across multiple log sources
- [ ] Check for log rotation issues: `ls -la /var/log/`
- [ ] Verify log forwarding is working: `logger "test message" && grep "test message" /var/log/messages`

---

## 🛠️ Recovery Actions Checklist

- [ ] Document the issue and symptoms before making changes
- [ ] Create a snapshot or backup before making changes
- [ ] Test changes in a non-production environment first
- [ ] Make one change at a time and verify the result
- [ ] Keep a record of all commands run during troubleshooting
- [ ] Notify stakeholders of the issue and estimated resolution time
- [ ] Verify the fix resolves the issue completely
- [ ] Implement monitoring to detect recurrence
- [ ] Write a post-incident report with root cause and prevention measures
- [ ] Update runbooks and documentation with findings

---

*Use this checklist systematically — do not skip steps even when the cause seems obvious.*
