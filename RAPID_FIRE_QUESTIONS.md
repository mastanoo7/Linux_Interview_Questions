# ⚡ Linux Administrator Rapid Fire Interview Questions

> Quick-fire questions for fast revision. These are concise, single-answer questions designed for rapid review before interviews. Covers all major Linux administration domains.

---

## 🐧 Linux Fundamentals

1. What PID does the init/systemd process always have?
2. Which command shows the current kernel version?
3. What is the purpose of the `/proc` filesystem?
4. Which directory contains user home directories by default?
5. What does `runlevel 3` correspond to in systemd targets?
6. Which file defines the default systemd boot target?
7. What command changes the default systemd target permanently?
8. Which directory contains systemd unit files for installed services?
9. What does `uname -r` display?
10. Which command shows all loaded kernel modules?
11. What is the purpose of `initramfs`?
12. Which file is the first script executed by the shell on login?
13. What does `dmesg` display?
14. Which command reloads systemd daemon configuration after editing a unit file?
15. What is the purpose of `/etc/sysctl.conf`?

---

## 📁 File & Directory Management

1. What permission does `chmod 644` set?
2. What does the sticky bit do on a directory?
3. Which command changes file ownership?
4. What does `umask 022` result in for new files?
5. What is the difference between `>` and `>>` redirection?
6. Which command finds files modified in the last 24 hours?
7. What does `ln -s` create?
8. Which command displays file attributes set by `chattr`?
9. What does `tar -czf archive.tar.gz dir/` do?
10. Which command searches for a pattern recursively in files?
11. What does `chmod +t /tmp` do?
12. Which command shows inode usage per filesystem?
13. What does `find / -perm -4000` find?
14. Which command extracts a `.tar.bz2` archive?
15. What does `wc -l file.txt` count?

---

## 👤 User & Group Administration

1. Which file stores encrypted user passwords?
2. What command creates a new user with a home directory?
3. Which command locks a user account?
4. What does `chage -l username` display?
5. Which file controls sudo access?
6. What command should always be used to edit sudoers?
7. Which command adds a user to a supplementary group?
8. What does `id username` display?
9. Which file defines default values for new user accounts?
10. What command forces a user to change password on next login?
11. What is the purpose of `/etc/skel`?
12. Which PAM module enforces password complexity?
13. What does `getfacl` display?
14. Which command shows all groups a user belongs to?
15. What is the default shell for system accounts that should not log in?

---

## ⚙️ Process Management

1. What does process state `D` mean in `ps` output?
2. Which signal number is SIGKILL?
3. Which signal number is SIGTERM?
4. What command sends a process to the background?
5. What does `nice -n 10 command` do?
6. Which command changes the priority of a running process?
7. What does `nohup` do?
8. Which command shows the process tree?
9. What does `jobs` command display?
10. Which command brings a background job to the foreground?
11. What does `kill -9 PID` do?
12. Which command lists all processes with their CPU and memory usage?
13. What does `strace` do?
14. Which file in `/proc` shows a process's open file descriptors?
15. What does `systemctl mask <service>` do?

---

## 📦 Package Management

1. Which command installs a package with DNF?
2. Which command lists all installed packages?
3. What does `rpm -V package` do?
4. Which command shows what package provides a specific file?
5. What does `dnf history undo last` do?
6. Which directory contains YUM/DNF repository configuration files?
7. What does `rpm -qpl package.rpm` do?
8. Which command rebuilds the RPM database?
9. What does `dnf autoremove` do?
10. Which command downloads a package without installing it?
11. What does `rpm -e package` do?
12. Which command lists available updates for installed packages?
13. What does `dnf module list` show?
14. Which command imports a GPG key for a repository?
15. What does `rpm -qa --last | head -10` show?

---

## 💾 Storage Administration

1. What command creates a new partition table on a disk?
2. Which command creates an XFS filesystem?
3. What does `lsblk` display?
4. Which command shows disk UUID values?
5. What does `pvs` display?
6. Which command extends a logical volume?
7. What does `df -i` show?
8. Which command checks and repairs an ext4 filesystem?
9. What does `mount -o remount,rw /` do?
10. Which file configures automatic filesystem mounting at boot?
11. What does `vgextend` do?
12. Which command creates a logical volume snapshot?
13. What does `mdadm --detail /dev/md0` show?
14. Which command activates all volume groups?
15. What does `tune2fs -l /dev/sda1` display?

---

## 🌐 Linux Networking

1. Which command shows all IP addresses on all interfaces?
2. What does `ip route show default` display?
3. Which command adds a static route?
4. What does `ss -tulnp` show?
5. Which file configures DNS resolver settings?
6. What does `nmcli con show` display?
7. Which command tests DNS resolution?
8. What does `ip link set eth0 up` do?
9. Which command shows the ARP cache?
10. What does `ethtool eth0` display?
11. Which command shows network interface statistics including errors?
12. What does `traceroute` use to map network hops?
13. Which file maps hostnames to IP addresses locally?
14. What does `nmcli con reload` do?
15. Which command captures network packets on an interface?

---

## 🔑 SSH & Remote Administration

1. Which file contains the SSH server configuration?
2. What does `ssh-keygen -t ed25519` generate?
3. Which file stores authorized public keys for a user?
4. What does `ssh -L 8080:localhost:80 user@host` do?
5. Which command copies a file securely to a remote server?
6. What does `ssh-copy-id user@host` do?
7. Which directive disables root SSH login?
8. What does `sshd -t` do?
9. Which command synchronizes directories over SSH?
10. What does `ssh -J jumphost user@target` do?
11. Which file stores known SSH host keys?
12. What does `ssh-agent` do?
13. Which directive limits SSH access to specific users?
14. What does `sftp user@host` provide?
15. Which command tests SSH connectivity verbosely?

---

## 🔒 Security Administration

1. Which command shows the current SELinux mode?
2. What does `setenforce 0` do?
3. Which command restores default SELinux file contexts?
4. What does `getsebool -a` display?
5. Which command adds a permanent firewall rule?
6. What does `firewall-cmd --reload` do?
7. Which command shows all active firewall rules?
8. What does `ausearch -m avc` search for?
9. Which command generates a SELinux policy from audit denials?
10. What does `firewall-cmd --get-active-zones` show?
11. Which command adds a port to firewalld permanently?
12. What does `sestatus` display?
13. Which command checks the SELinux context of a file?
14. What does `chcon -t httpd_sys_content_t /var/www/html/file` do?
15. Which command lists all SELinux booleans?

---

## 🖥️ Service & Server Administration

1. Which command tests Apache configuration syntax?
2. What does `nginx -t` do?
3. Which command shows NFS exports on a server?
4. What does `smbclient -L //server` do?
5. Which command checks BIND DNS configuration?
6. What does `postqueue -p` display?
7. Which command shows active NFS mounts on a client?
8. What does `testparm` do for Samba?
9. Which command reloads Apache without dropping connections?
10. What does `named-checkzone zone file` do?
11. Which command shows the Postfix mail queue?
12. What does `exportfs -ra` do?
13. Which command tests SMTP connectivity?
14. What does `apachectl status` show?
15. Which command shows active DHCP leases?

---

## 📊 System Monitoring & Performance

1. What does the `wa` column in `top` represent?
2. Which command shows per-CPU utilization?
3. What does `vmstat 1 5` display?
4. Which command shows per-process I/O statistics?
5. What does `sar -u 1 5` collect?
6. Which command shows real-time disk I/O per device?
7. What does `free -m` display?
8. Which command shows memory usage per process including shared memory?
9. What does load average `1.0` mean on a single-core system?
10. Which command profiles CPU usage of a specific process?
11. What does `iostat -x` show?
12. Which column in `vmstat` shows processes waiting for I/O?
13. What does `pidstat -d 1` display?
14. Which command shows network bandwidth usage per interface?
15. What does `uptime` display?

---

## 📋 Log Management

1. Which command shows logs from the current boot?
2. What does `journalctl -u sshd` display?
3. Which command follows the system journal in real time?
4. What does `journalctl -p err` filter?
5. Which file configures rsyslog?
6. What does `logger "test message"` do?
7. Which command shows logs from the previous boot?
8. What does `journalctl --vacuum-size=500M` do?
9. Which command forces log rotation immediately?
10. What does `journalctl --since "1 hour ago"` display?
11. Which directory contains logrotate configuration files?
12. What does `rsyslog` facility `auth` capture?
13. Which command shows disk space used by the journal?
14. What does `journalctl -b -1` display?
15. Which syslog severity level is most critical?

---

## 🤖 Task Automation

1. What does `* * * * *` in a crontab entry mean?
2. Which command edits the current user's crontab?
3. What does `0 2 * * 0` schedule?
4. Which directory contains system-wide cron jobs?
5. What does `at now + 1 hour` do?
6. Which command lists pending `at` jobs?
7. What does `set -e` do in a bash script?
8. Which variable holds the exit status of the last command?
9. What does `$@` represent in a bash script?
10. Which command prevents multiple cron job instances from running simultaneously?
11. What does `2>&1` do in shell redirection?
12. Which command schedules a one-time task?
13. What does `trap 'cleanup' EXIT` do in a script?
14. Which systemd unit type replaces cron jobs?
15. What does `$(command)` do in bash?

---

## 💾 Backup & Recovery

1. Which command creates a compressed tar archive?
2. What does `rsync -avz` do?
3. Which `rsync` option deletes files at the destination not present at the source?
4. What does `dd if=/dev/sda of=/dev/sdb` do?
5. Which command boots a RHEL server into rescue mode?
6. What does `chroot /mnt/sysimage` do in rescue mode?
7. Which command creates an LVM snapshot?
8. What does `tar -tzf archive.tar.gz` do?
9. Which `rsync` option preserves all file attributes?
10. What does `grub2-install /dev/sda` do?
11. Which command verifies a tar archive without extracting?
12. What does `systemctl rescue` do?
13. Which command regenerates the GRUB2 configuration file?
14. What does `dracut --force` do?
15. Which command mounts an NFS share in rescue mode?

---

## 🐳 Virtualization & Containers

1. Which command lists all KVM virtual machines?
2. What does `virsh start <vm>` do?
3. Which command shows running containers in Podman?
4. What does `podman pull image:tag` do?
5. Which command builds a container image from a Containerfile?
6. What does `podman exec -it container bash` do?
7. Which command shows container logs?
8. What does `podman stop container` do?
9. Which command maps a host port to a container port?
10. What does `virsh snapshot-create-as vm snap1` do?
11. Which command shows container resource usage?
12. What does `podman generate systemd --name container` do?
13. Which command removes all stopped containers?
14. What does `virsh console vm` do?
15. Which command shows all container images?

---

## ☁️ Cloud & DevOps

1. What does `git clone` do?
2. Which command stages all changes for a git commit?
3. What does `git diff HEAD` show?
4. Which command creates a new git branch?
5. What does `ansible-playbook -i inventory playbook.yml` do?
6. Which command checks Ansible playbook syntax?
7. What does `terraform init` do?
8. Which command shows the current AWS EC2 instance metadata?
9. What does `cloud-init status` show?
10. Which command lists AWS EC2 instances using the CLI?
11. What does `git stash` do?
12. Which Ansible module manages services?
13. What does `terraform plan` do?
14. Which command shows git commit history?
15. What does `ansible -m ping all` do?

---

## 🔧 Troubleshooting Quick Reference

1. Server is slow — first command to run?
2. Disk shows full but `du` shows less — what to check?
3. Service fails to start — first log to check?
4. Cannot SSH to server — first thing to verify?
5. High load average but low CPU — what does it indicate?
6. `Permission denied` despite correct permissions — what else to check?
7. Process in `D` state — what does it mean?
8. Network interface UP but no traffic — what to check?
9. DNS resolution failing — first diagnostic step?
10. OOM killer activated — which log shows this?
11. Cron job not running — first thing to verify?
12. SELinux blocking application — which command shows denials?
13. Filesystem read-only unexpectedly — what to check?
14. Port not listening after service start — what to check?
15. Server rebooted unexpectedly — which log to check first?

---

*Use these rapid-fire questions for last-minute revision before interviews. For detailed questions and scenario-based practice, refer to the individual topic folders.*
