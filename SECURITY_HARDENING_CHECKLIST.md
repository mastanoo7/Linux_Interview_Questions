# 🔒 Linux Security Hardening Checklist

> A comprehensive security hardening checklist for production Linux servers based on CIS Benchmark, NIST, and enterprise security best practices.

---

## 🖥️ OS & System Hardening

### Initial System Configuration
- [ ] Apply all available security patches: `dnf update --security`
- [ ] Remove unnecessary packages: `dnf remove <package>`
- [ ] Disable unused kernel modules: add to `/etc/modprobe.d/blacklist.conf`
- [ ] Set correct system timezone: `timedatectl set-timezone <timezone>`
- [ ] Configure NTP time synchronization: `timedatectl set-ntp true`
- [ ] Set hostname correctly: `hostnamectl set-hostname <hostname>`
- [ ] Restrict `/etc/motd` and `/etc/issue` to not reveal OS version
- [ ] Disable core dumps: add `* hard core 0` to `/etc/security/limits.conf`
- [ ] Set sticky bit on world-writable directories: `chmod +t /tmp /var/tmp`

### Kernel Security Parameters (`/etc/sysctl.d/99-hardening.conf`)
- [ ] Disable IP source routing: `net.ipv4.conf.all.accept_source_route = 0`
- [ ] Disable ICMP redirects: `net.ipv4.conf.all.accept_redirects = 0`
- [ ] Enable reverse path filtering: `net.ipv4.conf.all.rp_filter = 1`
- [ ] Disable IPv6 if not required: `net.ipv6.conf.all.disable_ipv6 = 1`
- [ ] Enable SYN cookies: `net.ipv4.tcp_syncookies = 1`
- [ ] Disable IP forwarding (if not a router): `net.ipv4.ip_forward = 0`
- [ ] Restrict dmesg access: `kernel.dmesg_restrict = 1`
- [ ] Restrict ptrace: `kernel.yama.ptrace_scope = 1`
- [ ] Disable magic SysRq key: `kernel.sysrq = 0`
- [ ] Apply changes: `sysctl --system`

---

## 👤 User & Authentication Hardening

### Account Security
- [ ] Disable root login via SSH: `PermitRootLogin no` in `sshd_config`
- [ ] Lock inactive accounts: `useradd -f 30` or `chage -I 30 <user>`
- [ ] Remove or lock unused system accounts
- [ ] Verify no accounts have empty passwords: `awk -F: '($2 == "") {print $1}' /etc/shadow`
- [ ] Verify no accounts have UID 0 except root: `awk -F: '($3 == 0) {print $1}' /etc/passwd`
- [ ] Set default `umask` to 027 in `/etc/profile` and `/etc/bashrc`
- [ ] Set `TMOUT=900` for automatic session timeout in `/etc/profile`
- [ ] Restrict `su` to wheel group: `auth required pam_wheel.so use_uid` in `/etc/pam.d/su`

### Password Policy
- [ ] Set minimum password length: `minlen=14` in `/etc/security/pwquality.conf`
- [ ] Require password complexity: `minclass=4` in `/etc/security/pwquality.conf`
- [ ] Set password history: `remember=24` in `/etc/pam.d/system-auth`
- [ ] Set maximum password age: `chage -M 90 <user>` or set in `/etc/login.defs`
- [ ] Set minimum password age: `chage -m 7 <user>`
- [ ] Set password warning period: `chage -W 14 <user>`
- [ ] Configure account lockout: `deny=5 unlock_time=900` in `pam_faillock`

### Sudo Hardening
- [ ] Restrict sudo to specific users/groups only
- [ ] Require password for sudo: remove `NOPASSWD` from sudoers
- [ ] Enable sudo logging: `Defaults logfile=/var/log/sudo.log`
- [ ] Set sudo timeout: `Defaults timestamp_timeout=5`
- [ ] Disable sudo shell escapes where possible
- [ ] Audit sudoers file: `visudo -c`

---

## 🔑 SSH Hardening

- [ ] Change default SSH port (optional, defense in depth)
- [ ] Disable root login: `PermitRootLogin no`
- [ ] Disable password authentication: `PasswordAuthentication no`
- [ ] Enable public key authentication only: `PubkeyAuthentication yes`
- [ ] Disable empty passwords: `PermitEmptyPasswords no`
- [ ] Set allowed users/groups: `AllowUsers` or `AllowGroups`
- [ ] Set login grace time: `LoginGraceTime 60`
- [ ] Set max authentication tries: `MaxAuthTries 3`
- [ ] Set max sessions: `MaxSessions 4`
- [ ] Disable X11 forwarding: `X11Forwarding no`
- [ ] Disable TCP forwarding if not needed: `AllowTcpForwarding no`
- [ ] Set idle timeout: `ClientAliveInterval 300` and `ClientAliveCountMax 2`
- [ ] Use strong ciphers only: configure `Ciphers`, `MACs`, `KexAlgorithms`
- [ ] Disable SSH protocol 1 (already default in modern OpenSSH)
- [ ] Restart SSH after changes: `systemctl restart sshd`
- [ ] Test SSH config before restarting: `sshd -t`

---

## 🛡️ SELinux Configuration

- [ ] Verify SELinux is enforcing: `getenforce`
- [ ] Set SELinux to enforcing: `setenforce 1`
- [ ] Make enforcing persistent: `SELINUX=enforcing` in `/etc/selinux/config`
- [ ] Check for SELinux denials: `ausearch -m avc -ts today`
- [ ] Review and resolve denials before enforcing
- [ ] Use `audit2allow` only after understanding the denial
- [ ] Verify file contexts are correct: `restorecon -Rv /path`
- [ ] Check SELinux booleans: `getsebool -a | grep <service>`
- [ ] Set required booleans: `setsebool -P <boolean> on`
- [ ] Never set `SELINUX=disabled` in production

---

## 🔥 Firewall Hardening

- [ ] Enable firewalld: `systemctl enable --now firewalld`
- [ ] Set default zone to `drop` or `block` for untrusted interfaces
- [ ] Allow only required services and ports
- [ ] Remove all unnecessary services from the default zone
- [ ] Implement rich rules for IP-based restrictions
- [ ] Enable logging for dropped packets: `firewall-cmd --set-log-denied=all`
- [ ] Verify rules: `firewall-cmd --list-all`
- [ ] Test firewall rules with `nmap` from an external host
- [ ] Implement rate limiting for SSH and other exposed services
- [ ] Block ICMP if not required for operations

---

## 📁 Filesystem Security

- [ ] Mount `/tmp` with `noexec,nosuid,nodev` options
- [ ] Mount `/var/tmp` with `noexec,nosuid,nodev` options
- [ ] Mount `/home` with `noexec,nosuid` options
- [ ] Mount `/dev/shm` with `noexec,nosuid,nodev` options
- [ ] Find world-writable files: `find / -xdev -perm -0002 -type f`
- [ ] Find setuid binaries: `find / -xdev -perm -4000 -type f`
- [ ] Find setgid binaries: `find / -xdev -perm -2000 -type f`
- [ ] Verify no unowned files: `find / -xdev -nouser -o -nogroup`
- [ ] Protect critical files with immutable attribute: `chattr +i /etc/passwd /etc/shadow`
- [ ] Verify `/etc/shadow` permissions: `chmod 000 /etc/shadow`

---

## 📋 Audit & Logging

- [ ] Enable and start auditd: `systemctl enable --now auditd`
- [ ] Configure audit rules for privileged commands
- [ ] Audit `/etc/passwd`, `/etc/shadow`, `/etc/sudoers` modifications
- [ ] Audit login/logout events
- [ ] Audit use of `su` and `sudo`
- [ ] Configure remote log forwarding to a SIEM
- [ ] Set audit log retention policy
- [ ] Protect audit logs from deletion: `chattr +a /var/log/audit/audit.log`
- [ ] Configure `auditd` to halt system if log partition is full (for high-security environments)
- [ ] Regularly review audit reports: `aureport --summary`

---

## 🔍 Intrusion Detection

- [ ] Install and configure AIDE for file integrity monitoring
- [ ] Initialize AIDE database: `aide --init`
- [ ] Schedule regular AIDE checks: add to cron
- [ ] Install and configure `rkhunter` or `chkrootkit`
- [ ] Schedule regular rootkit scans
- [ ] Configure Fail2ban for SSH and other exposed services
- [ ] Monitor for new SUID/SGID files regularly
- [ ] Monitor for new listening ports: compare against baseline
- [ ] Configure alerting for critical security events

---

## 🔄 Patch Management

- [ ] Configure automatic security update notifications
- [ ] Apply security patches within defined SLA (e.g., critical within 24 hours)
- [ ] Test patches in non-production before production deployment
- [ ] Maintain a patch compliance report
- [ ] Subscribe to vendor security advisories (RHSA, CVE feeds)
- [ ] Use `dnf updateinfo list security` to identify pending security patches
- [ ] Document all patch activities with change management records

---

## ✅ Compliance Verification

- [ ] Run OpenSCAP scan: `oscap xccdf eval --profile <profile> <guide>`
- [ ] Review and remediate findings
- [ ] Generate compliance report for auditors
- [ ] Verify against CIS Benchmark for the specific OS version
- [ ] Document exceptions with business justification
- [ ] Schedule regular compliance scans (monthly minimum)

---

*Review this checklist after every new server deployment and after any significant configuration change.*
