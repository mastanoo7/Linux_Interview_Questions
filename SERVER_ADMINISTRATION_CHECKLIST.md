# 🖥️ Linux Server Administration Checklist

> A comprehensive checklist for day-to-day Linux server administration, covering provisioning, maintenance, monitoring, and decommissioning.

---

## 🚀 New Server Provisioning Checklist

### Initial Setup
- [ ] Verify hardware specifications match requirements (CPU, RAM, disk, NIC)
- [ ] Install OS with minimal package set
- [ ] Apply all available security patches immediately after install
- [ ] Configure correct hostname: `hostnamectl set-hostname <hostname>`
- [ ] Configure correct timezone: `timedatectl set-timezone <timezone>`
- [ ] Configure NTP synchronization: `timedatectl set-ntp true`
- [ ] Configure static IP address, gateway, and DNS
- [ ] Verify network connectivity and DNS resolution
- [ ] Register with subscription manager (RHEL): `subscription-manager register`
- [ ] Configure `/etc/hosts` with required entries

### Storage Configuration
- [ ] Partition disks according to storage layout requirements
- [ ] Create filesystems with appropriate types (XFS, ext4)
- [ ] Configure LVM for flexible storage management
- [ ] Configure `/etc/fstab` with correct mount options
- [ ] Mount all filesystems and verify: `mount -a`
- [ ] Configure swap space appropriate to RAM size
- [ ] Verify disk space allocation: `df -h`
- [ ] Configure disk quotas if required

### User & Access Configuration
- [ ] Create required service accounts with minimal privileges
- [ ] Configure sudo access for administrative users
- [ ] Deploy SSH public keys for authorized administrators
- [ ] Disable root SSH login
- [ ] Disable password authentication (use keys only)
- [ ] Configure PAM policies (password complexity, lockout)
- [ ] Set appropriate umask in `/etc/profile`
- [ ] Configure session timeout

### Security Hardening
- [ ] Apply security hardening baseline (see [Security Hardening Checklist](./SECURITY_HARDENING_CHECKLIST.md))
- [ ] Enable and configure SELinux enforcing mode
- [ ] Configure firewalld with minimal required rules
- [ ] Enable and configure auditd
- [ ] Install and configure Fail2ban
- [ ] Configure log forwarding to central syslog server
- [ ] Run initial OpenSCAP compliance scan
- [ ] Document and remediate findings

### Monitoring Integration
- [ ] Install monitoring agent (Zabbix, Prometheus Node Exporter, etc.)
- [ ] Configure SNMP if required
- [ ] Register server in monitoring system
- [ ] Configure host-specific alert thresholds
- [ ] Verify monitoring data is being collected
- [ ] Configure log forwarding to SIEM
- [ ] Test alerting by simulating a threshold breach

### Backup Configuration
- [ ] Register server with backup system
- [ ] Configure backup schedule and retention policy
- [ ] Perform initial full backup
- [ ] Verify backup completion and integrity
- [ ] Document recovery procedure for this server
- [ ] Test restore from backup

---

## 📅 Daily Administration Checklist

### Morning Health Check
- [ ] Check system uptime: `uptime`
- [ ] Check failed systemd units: `systemctl --failed`
- [ ] Check disk space: `df -h`
- [ ] Check memory usage: `free -m`
- [ ] Check load average: `uptime` or `top`
- [ ] Review overnight logs for errors: `journalctl -p err --since yesterday`
- [ ] Check backup job completion status
- [ ] Verify monitoring alerts from overnight

### Service Verification
- [ ] Verify all critical services are running: `systemctl status <service>`
- [ ] Check application-specific health endpoints
- [ ] Verify network connectivity to dependent services
- [ ] Check certificate expiry dates for services with SSL/TLS
- [ ] Review application error logs

---

## 📆 Weekly Administration Checklist

- [ ] Review security logs for anomalies: `ausearch -ts week-ago`
- [ ] Check for available security updates: `dnf updateinfo list security`
- [ ] Review disk usage trends and forecast capacity
- [ ] Check SMART status of physical disks: `smartctl -a /dev/sdX`
- [ ] Verify RAID array health: `cat /proc/mdstat`
- [ ] Review backup success rates for the week
- [ ] Check for zombie processes: `ps aux | grep Z`
- [ ] Review user account activity and disable inactive accounts
- [ ] Check log rotation is working: `ls -la /var/log/`
- [ ] Review firewall logs for suspicious activity
- [ ] Verify NTP synchronization: `timedatectl status`

---

## 📆 Monthly Administration Checklist

- [ ] Apply security patches (if not automated)
- [ ] Review and update sudoers configuration
- [ ] Audit user accounts and remove unnecessary accounts
- [ ] Review SSH authorized keys for all users
- [ ] Run full OpenSCAP compliance scan
- [ ] Review and test backup restoration
- [ ] Review disk capacity trends and plan for growth
- [ ] Check for kernel updates and plan maintenance window
- [ ] Review service account password rotation
- [ ] Update server inventory documentation
- [ ] Review monitoring thresholds and adjust if needed
- [ ] Test disaster recovery procedures

---

## 🔧 Patch Management Checklist

### Pre-Patch
- [ ] Review patch content and potential impact
- [ ] Check for known issues with the patches
- [ ] Notify stakeholders of maintenance window
- [ ] Create system snapshot or backup
- [ ] Verify rollback procedure is documented and tested
- [ ] Test patches in non-production environment first
- [ ] Verify disk space for package downloads: `df -h /var`

### During Patch
- [ ] Apply patches: `dnf update --security` or `dnf update`
- [ ] Review package changes before confirming
- [ ] Monitor system during patch application
- [ ] Check for configuration file conflicts (`.rpmnew`, `.rpmsave` files)
- [ ] Reboot if kernel or glibc was updated
- [ ] Verify system comes back online after reboot

### Post-Patch
- [ ] Verify all critical services are running
- [ ] Check application functionality
- [ ] Review logs for errors introduced by patches
- [ ] Update patch compliance records
- [ ] Notify stakeholders of completion
- [ ] Document any issues encountered

---

## 🔄 Service Management Checklist

### Before Restarting a Service
- [ ] Check current service status: `systemctl status <service>`
- [ ] Review recent service logs: `journalctl -u <service> -n 50`
- [ ] Verify configuration syntax: `<service> -t` or equivalent
- [ ] Check for active connections: `ss -tnp | grep <port>`
- [ ] Notify users if service disruption is expected
- [ ] Plan for graceful restart vs hard restart

### After Restarting a Service
- [ ] Verify service is running: `systemctl status <service>`
- [ ] Check service logs for errors: `journalctl -u <service> -n 20`
- [ ] Test service functionality from client perspective
- [ ] Verify service is listening on expected ports: `ss -tulnp | grep <port>`
- [ ] Check SELinux denials if service fails: `ausearch -m avc -ts recent`

---

## 📦 Capacity Planning Checklist

### Data Collection
- [ ] Collect CPU utilization trends (daily/weekly/monthly averages)
- [ ] Collect memory utilization trends
- [ ] Collect disk usage growth rates per filesystem
- [ ] Collect network bandwidth utilization trends
- [ ] Document current resource limits and thresholds

### Analysis
- [ ] Calculate growth rate for each resource
- [ ] Project when resources will reach capacity thresholds
- [ ] Identify peak usage periods and patterns
- [ ] Compare current usage against provisioned capacity
- [ ] Identify underutilized resources for rightsizing

### Planning
- [ ] Create capacity upgrade requests with lead time
- [ ] Document resource requirements for planned new workloads
- [ ] Plan for seasonal or event-driven capacity spikes
- [ ] Review and update capacity plans quarterly

---

## 🗑️ Server Decommission Checklist

- [ ] Identify all services and applications running on the server
- [ ] Identify all dependent systems and clients
- [ ] Migrate or decommission all services
- [ ] Notify all dependent teams of decommission date
- [ ] Remove server from monitoring system
- [ ] Remove server from backup system
- [ ] Remove SSH authorized keys from the server
- [ ] Revoke SSL/TLS certificates
- [ ] Remove DNS entries
- [ ] Remove from load balancer pools
- [ ] Remove firewall rules referencing this server
- [ ] Archive logs before decommission
- [ ] Perform final backup and retain per retention policy
- [ ] Wipe disk data securely before hardware reuse
- [ ] Update CMDB and server inventory
- [ ] Document decommission in change management system

---

## 📋 Incident Response Checklist

### Initial Response
- [ ] Acknowledge the incident and assign an owner
- [ ] Assess severity and impact
- [ ] Notify stakeholders per escalation matrix
- [ ] Begin incident log with timeline

### Investigation
- [ ] Collect initial diagnostic data (logs, metrics, process list)
- [ ] Identify the scope of impact
- [ ] Form hypothesis about root cause
- [ ] Test hypothesis without making changes first

### Mitigation
- [ ] Implement immediate mitigation to restore service
- [ ] Document all changes made during incident
- [ ] Verify service restoration
- [ ] Continue monitoring for recurrence

### Post-Incident
- [ ] Conduct post-incident review within 48 hours
- [ ] Document root cause analysis
- [ ] Identify preventive measures
- [ ] Create action items with owners and deadlines
- [ ] Update runbooks and monitoring based on findings

---

*This checklist should be adapted to your organization's specific requirements, compliance needs, and server roles.*
