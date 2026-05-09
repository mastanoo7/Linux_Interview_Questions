# Troubleshooting Interview Questions

---

## Core Concepts

1. What is a systematic approach to Linux troubleshooting, and what is the general methodology you follow?
2. What are the first five commands you run when you log into a server that is reported as "slow"?
3. What is the difference between a symptom and a root cause in troubleshooting?
4. What log files do you check first when a Linux service fails to start?
5. What is the purpose of `dmesg`, and what types of issues does it help diagnose?
6. What is the difference between `journalctl -xe` and `journalctl -u <service>` for service troubleshooting?
7. What does a high load average with low CPU utilization typically indicate?
8. What is the difference between a kernel panic and an OOM kill event?
9. What is the purpose of `strace`, and how do you use it to diagnose a failing process?
10. What is the difference between a hard mount and a soft mount for NFS, and how does each behave when the server is unreachable?
11. What is the purpose of `sosreport` (or `sos report`), and when would you use it?
12. What is the difference between a network timeout and a connection refused error?
13. What is the purpose of `lsof -i`, and how is it used in network troubleshooting?
14. What is the difference between `ping` success and application connectivity success?
15. What is the purpose of checking `/proc/sys/kernel/dmesg_restrict` during troubleshooting?

---

## Intermediate Concepts

1. How do you troubleshoot a server that is intermittently dropping SSH connections?
2. How do you diagnose a server that boots successfully but specific services fail to start?
3. How do you troubleshoot a disk that is showing I/O errors in `dmesg` but is still accessible?
4. How do you diagnose and resolve a situation where a server's clock is drifting and causing authentication failures?
5. How do you troubleshoot a network interface that shows as UP but is not passing traffic?
6. How do you diagnose a memory leak in a production application without restarting it?
7. How do you troubleshoot a cron job that works manually but fails when run by the cron daemon?
8. How do you diagnose why a specific user cannot log in while other users can?
9. How do you troubleshoot an application that is failing with "Too many open files" errors?
10. How do you diagnose a server that is experiencing random reboots without a kernel panic?
11. How do you troubleshoot DNS resolution failures that are intermittent and hard to reproduce?
12. How do you diagnose a situation where disk writes are succeeding but data is not persisting after a reboot?

---

## Advanced Concepts

1. How do you perform post-mortem analysis of a kernel panic using a crash dump and `crash` utility?
2. How do you use `perf` and `ftrace` to diagnose kernel-level performance issues?
3. How do you troubleshoot a system that is experiencing high interrupt rates causing CPU softirq spikes?
4. How do you diagnose and resolve TCP connection establishment failures at scale?
5. How do you use `bpftrace` to trace kernel and application behavior for complex troubleshooting scenarios?
6. How do you troubleshoot a storage system where `fsck` reports errors but the filesystem appears functional?
7. How do you diagnose a situation where a process is consuming CPU in kernel space rather than user space?
8. How do you troubleshoot a complex multi-service application where the failure point is not obvious from individual service logs?

---

## Scenario-Based Questions

1. A production web server is returning 503 errors for some requests but not all. The server appears healthy. How do you systematically identify the root cause?
2. A server that was working fine yesterday is now completely unresponsive to SSH and ping. You have out-of-band console access. Walk through your complete troubleshooting process.
3. After a routine maintenance window, multiple applications on a server are failing in different ways. How do you approach troubleshooting when the failure is not isolated to a single component?
4. A server's performance degrades every day at 2 AM and recovers by 3 AM. How do you identify what is happening during that window?
5. A newly deployed server works correctly in the staging environment but fails in production. How do you identify the environmental differences causing the failure?

---

## Troubleshooting Questions

1. A server shows "No space left on device" errors but `df` shows available disk space. How do you identify and resolve this?
2. A service is failing with "Address already in use" when trying to start. How do you identify what is using the port and resolve the conflict?
3. A server's `/etc/resolv.conf` is being overwritten automatically, causing DNS configuration to revert. How do you identify what is overwriting it and implement a permanent fix?
4. After a package update, a shared library version changed, causing multiple applications to fail with "error while loading shared libraries." How do you resolve this?
5. A server is generating a large number of zombie processes. How do you identify the parent process responsible and resolve the issue?

---

## Security Questions

1. How do you perform a forensic investigation on a potentially compromised Linux server while preserving evidence?
2. How do you identify unauthorized changes to system files and configurations on a production server?
3. How do you investigate suspicious network connections from a Linux server to external IP addresses?

---

## Monitoring & Performance Questions

1. How do you establish a performance baseline for a Linux server and use it to detect anomalies?
2. How do you correlate events across multiple log sources to identify the root cause of a complex failure?
3. How do you use historical performance data to distinguish between a sudden failure and a gradual degradation?

---

## Automation Questions

1. How do you write a troubleshooting script that automatically collects diagnostic information when a service fails?
2. How do you implement automated root cause analysis for common Linux issues using monitoring and alerting tools?

---

## Real-Time Production Issues

1. A production database server has become unresponsive during peak hours. You have 5 minutes to assess the situation before escalating. What do you check first?
2. Multiple servers in a cluster are failing simultaneously with the same error. How do you determine if this is a shared infrastructure issue or a software issue?
3. A server is experiencing kernel panics every few days. How do you configure the system to capture crash dumps and analyze them to identify the root cause?
4. An application is failing with intermittent errors that cannot be reproduced in a test environment. How do you implement production debugging with minimal impact?
5. A server migration has caused unexpected failures in dependent systems that were not identified during planning. How do you quickly assess the blast radius and prioritize recovery?
