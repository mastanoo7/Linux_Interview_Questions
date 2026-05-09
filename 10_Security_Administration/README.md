# Security Administration Interview Questions

---

## Core Concepts

1. What is SELinux, and what are the three SELinux modes: enforcing, permissive, and disabled?
2. What is the difference between SELinux Type Enforcement (TE), Role-Based Access Control (RBAC), and Multi-Level Security (MLS)?
3. What is an SELinux context, and what are the four fields in a security context label?
4. What is the difference between `firewalld` and `iptables`, and how do they relate to the kernel's netfilter framework?
5. What is a firewalld zone, and what are the predefined zones available in firewalld?
6. What is the difference between `firewall-cmd --add-service` and `firewall-cmd --add-port`?
7. What is the difference between `--runtime` and `--permanent` options in `firewall-cmd`?
8. What is the purpose of the `audit` subsystem in Linux, and what does `auditd` monitor?
9. What is the difference between DAC (Discretionary Access Control) and MAC (Mandatory Access Control)?
10. What is Fail2ban, and how does it protect against brute-force attacks?
11. What is the purpose of `/etc/security/limits.conf`, and how does it contribute to system security?
12. What is the difference between `chroot` and a container from a security isolation perspective?
13. What is the purpose of `sudo` logging, and where are sudo events recorded?
14. What is the difference between an SELinux boolean and an SELinux policy module?
15. What is the purpose of `restorecon`, and when should it be used?

---

## Intermediate Concepts

1. How do you use `ausearch` and `aureport` to analyze audit logs for security events?
2. How do you configure `auditd` rules to monitor access to a specific sensitive file?
3. How do you troubleshoot an SELinux denial using `audit2allow` and `sealert`?
4. How do you configure firewalld rich rules to allow traffic from a specific IP range to a specific port?
5. How do you configure firewalld to perform NAT/masquerading for a network interface?
6. How do you use `semanage` to manage SELinux port labels and file context mappings?
7. How do you configure Fail2ban to protect SSH with custom ban times and retry limits?
8. How do you use `oscap` (OpenSCAP) to scan a system against a security compliance profile?
9. How do you configure TCP wrappers using `/etc/hosts.allow` and `/etc/hosts.deny`?
10. How do you use `chkrootkit` or `rkhunter` to scan for rootkits on a Linux server?
11. How do you configure `aide` (Advanced Intrusion Detection Environment) for file integrity monitoring?
12. How do you implement port knocking as an additional layer of SSH protection?

---

## Advanced Concepts

1. How do you write a custom SELinux policy module to allow a specific application to perform an action that is denied by default?
2. How do you configure SELinux MCS (Multi-Category Security) labels to isolate containers or virtual machines?
3. How do you implement a defense-in-depth security architecture for a Linux server using multiple security layers?
4. How do you configure `nftables` as a replacement for `iptables` with stateful packet inspection?
5. How do you use Linux capabilities to implement the principle of least privilege for system services?
6. How do you configure kernel security parameters via `sysctl` to harden against network-based attacks?
7. How do you implement mandatory file integrity checking using IMA (Integrity Measurement Architecture)?
8. How do you configure AppArmor profiles as an alternative to SELinux for application confinement?

---

## Scenario-Based Questions

1. An application is failing after enabling SELinux enforcing mode. How do you identify the SELinux denials and create a policy to allow the required operations without disabling SELinux?
2. A security audit reveals that a server has several unnecessary services listening on public interfaces. How do you identify, disable, and firewall these services?
3. You detect unusual outbound network connections from a production server. How do you use security tools to investigate whether the server has been compromised?
4. A compliance requirement mandates that all privileged command executions must be logged and tamper-proof. How do you implement this?
5. After a firewall rule change, a critical application can no longer communicate with its database. How do you diagnose and fix the firewall issue while maintaining security?

---

## Troubleshooting Questions

1. An application is failing with "Permission denied" errors, but file permissions appear correct. How do you determine if SELinux is the cause and resolve it?
2. Firewalld rules appear correct but traffic is still being blocked. What other security mechanisms could be blocking the traffic?
3. `auditd` has stopped logging events and the audit log file is not growing. How do you diagnose and restore audit logging?
4. Fail2ban is blocking legitimate users from accessing a service. How do you identify the blocked IPs and configure whitelist exceptions?
5. After a system update, SELinux file contexts on a critical directory are incorrect, causing service failures. How do you restore the correct contexts?

---

## Security Questions

1. How do you perform a comprehensive security hardening of a newly provisioned Linux server following CIS benchmark guidelines?
2. How do you configure and verify that all network services are bound only to required interfaces and not exposed unnecessarily?
3. How do you implement a complete audit trail for all root-level activities on a production server that satisfies PCI-DSS or SOX compliance requirements?

---

## Monitoring & Performance Questions

1. How do you monitor SELinux denial events in real time and set up alerting for critical denials?
2. How do you use `firewall-cmd --list-all` and logging to audit which firewall rules are being matched by production traffic?
3. How do you monitor and alert on failed authentication attempts and account lockouts across a server fleet?

---

## Automation Questions

1. How do you automate SELinux policy deployment and boolean configuration across multiple servers using a configuration management tool?
2. How do you write a script to audit firewall rules across all servers and report any deviations from the approved baseline?

---

## Real-Time Production Issues

1. A production server is under active brute-force attack on SSH. How do you immediately mitigate the attack while keeping the service available for legitimate users?
2. After enabling SELinux enforcing mode on a production server, multiple services fail simultaneously. How do you triage and recover services in order of priority?
3. The audit log partition is full, and `auditd` has halted the system as per its configuration. How do you recover the system and prevent recurrence?
4. A security scanner reports that a production server has open ports that should not be accessible. Firewalld shows the ports are blocked. How do you investigate the discrepancy?
5. A server's `/etc/sudoers` file was modified by an unauthorized user, granting excessive privileges. How do you detect the change, remediate it, and implement controls to prevent recurrence?
