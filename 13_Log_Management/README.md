# Log Management Interview Questions

---

## Core Concepts

1. What is the difference between `rsyslog` and `syslog-ng` as logging daemons?
2. What is the purpose of `systemd-journald`, and how does it differ from traditional file-based logging?
3. What is the difference between `journalctl` and reading log files directly from `/var/log`?
4. What are the standard syslog severity levels, and what does each level represent?
5. What are the standard syslog facility codes, and how do they categorize log sources?
6. What is the purpose of `logrotate`, and what are the key directives in a logrotate configuration?
7. What is the difference between `rotate`, `compress`, `delaycompress`, and `copytruncate` in logrotate?
8. What is the purpose of the `/etc/rsyslog.conf` and `/etc/rsyslog.d/` directory?
9. What is the difference between `journalctl -f` and `tail -f /var/log/messages`?
10. What is the purpose of the `logger` command, and how is it used in shell scripts?
11. What is the difference between persistent and volatile journal storage in `systemd-journald`?
12. What is the purpose of `/var/log/secure` (or `/var/log/auth.log`) and what events does it capture?
13. What is the difference between `journalctl -u` and `journalctl -p` filtering options?
14. What is the purpose of remote logging, and how do you configure `rsyslog` to forward logs to a central server?
15. What is the difference between UDP and TCP transport for remote syslog, and when would you use TLS?

---

## Intermediate Concepts

1. How do you configure `rsyslog` to send logs from a specific facility and severity to a dedicated log file?
2. How do you configure `rsyslog` to forward all logs to a remote syslog server over TCP with TLS encryption?
3. How do you use `journalctl` to filter logs by time range, unit, priority, and specific field values?
4. How do you configure `logrotate` to rotate logs based on size rather than time?
5. How do you configure `journald.conf` to set maximum journal size and retention period?
6. How do you use `rsyslog` templates to customize log message format for forwarding to a SIEM?
7. How do you configure `rsyslog` with the `imfile` module to monitor and forward application log files?
8. How do you use `journalctl --vacuum-size` and `--vacuum-time` to manage journal disk usage?
9. How do you configure log rotation for a custom application that does not use syslog?
10. How do you use `grep`, `awk`, and `sed` to extract and analyze specific patterns from large log files?
11. How do you configure `rsyslog` rate limiting to prevent log flooding from a misbehaving application?
12. How do you use `journalctl -b` to view logs from previous boot sessions?

---

## Advanced Concepts

1. How do you design a centralized log management architecture for a large enterprise environment?
2. How do you configure `rsyslog` with the `mmjsonparse` module to parse structured JSON logs?
3. How do you implement log integrity verification to detect tampering with audit logs?
4. How do you configure `rsyslog` with queue buffering to handle log forwarding during network outages?
5. How do you use `journald` export format to archive and analyze logs offline?
6. How do you configure `rsyslog` to enrich log messages with additional metadata before forwarding?
7. How do you implement log-based alerting using `rsyslog` `omprog` module to trigger scripts on specific log patterns?
8. How do you configure log shipping to Elasticsearch using `rsyslog` or `Filebeat`?

---

## Scenario-Based Questions

1. A security incident has occurred and you need to collect all authentication-related logs from the past 7 days from 50 servers. How do you efficiently gather and analyze this data?
2. An application is generating millions of log lines per hour, filling up the `/var/log` partition. How do you implement rate limiting and rotation without losing critical log data?
3. Log forwarding to the central syslog server has been failing silently for 3 days. How do you detect this gap and implement monitoring to prevent recurrence?
4. You need to prove to auditors that log files have not been tampered with since they were generated. How do you implement log integrity verification?
5. An application is writing logs in a non-standard format that your SIEM cannot parse. How do you configure `rsyslog` to normalize the log format before forwarding?

---

## Troubleshooting Questions

1. `rsyslog` is running but logs are not being written to the expected log file. How do you diagnose the configuration issue?
2. `journalctl` is showing "No entries" for a service that is clearly running and generating output. How do you investigate why journal entries are missing?
3. Log rotation is not occurring even though the logrotate configuration appears correct. How do you diagnose and force a rotation?
4. Remote log forwarding is dropping messages during high-volume periods. How do you configure buffering and queuing to prevent message loss?
5. The journal is consuming excessive disk space even though `journald.conf` has size limits configured. How do you investigate and resolve this?

---

## Security Questions

1. How do you configure centralized logging to ensure that logs from compromised servers are preserved on a remote system that the attacker cannot access?
2. How do you configure `auditd` and `rsyslog` together to ensure that all security-relevant events are captured and forwarded to a SIEM?
3. How do you detect log tampering or deletion attempts on a production server?

---

## Monitoring & Performance Questions

1. How do you monitor the health of the `rsyslog` daemon and detect when it is dropping messages due to queue overflow?
2. How do you use log analysis to establish a baseline of normal system behavior and detect anomalies?
3. How do you measure the performance impact of logging on a high-throughput application and optimize the logging configuration?

---

## Automation Questions

1. How do you write a script to parse system logs and generate a daily security summary report including failed logins, sudo usage, and service failures?
2. How do you automate log archival to object storage (S3 or equivalent) with compression and retention policies?

---

## Real-Time Production Issues

1. The `/var/log` filesystem is 100% full, causing `rsyslog` to stop writing and several services to fail. How do you recover immediately and implement a permanent fix?
2. A security team requests all SSH login attempts from the past 30 days, but the logs have been rotated and compressed. How do you extract and present this data?
3. After a server migration, logs are no longer being forwarded to the central log server. How do you diagnose and restore log forwarding?
4. An application is writing sensitive data including passwords to its log files. How do you immediately stop the exposure and implement log filtering?
5. The systemd journal is corrupted after a system crash, and `journalctl` is returning errors. How do you recover the journal and preserve any readable log data?
