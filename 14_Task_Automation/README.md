# Task Automation Interview Questions

---

## Core Concepts

1. What is the difference between `cron` and `at` for task scheduling?
2. What is the format of a crontab entry, and what does each of the five time fields represent?
3. What is the difference between a user crontab (`crontab -e`) and a system crontab (`/etc/cron.d/`)?
4. What is the purpose of `/etc/cron.allow` and `/etc/cron.deny`?
5. What is the difference between `/etc/cron.hourly`, `/etc/cron.daily`, `/etc/cron.weekly`, and `/etc/cron.monthly`?
6. What is the purpose of `anacron`, and how does it differ from `cron`?
7. What is the difference between `#!/bin/bash` and `#!/bin/sh` in a shell script shebang line?
8. What is the purpose of `set -e`, `set -u`, and `set -o pipefail` in bash scripts?
9. What is the difference between single quotes and double quotes in bash?
10. What is the difference between `$()` and backticks for command substitution in bash?
11. What is the purpose of exit codes in shell scripts, and what does exit code 0 vs non-zero mean?
12. What is the difference between a shell function and a shell script?
13. What is the purpose of `trap` in bash scripting, and how is it used for cleanup?
14. What is the difference between `&&`, `||`, and `;` for command chaining in bash?
15. What is the purpose of `systemd` timer units, and how do they compare to cron jobs?

---

## Intermediate Concepts

1. How do you write a bash script that accepts command-line arguments and validates their input?
2. How do you implement error handling and logging in a production bash script?
3. How do you use `while`, `for`, and `until` loops effectively in bash scripting?
4. How do you use arrays in bash, and what are their limitations compared to other languages?
5. How do you use `getopts` to parse command-line options in a bash script?
6. How do you write a bash script that runs tasks in parallel and waits for all of them to complete?
7. How do you use `heredoc` syntax in bash for multi-line strings and configuration generation?
8. How do you configure a systemd timer unit to replace a cron job with better logging and dependency management?
9. How do you use `flock` in a cron job to prevent multiple instances from running simultaneously?
10. How do you write a bash script that reads a configuration file and validates required parameters?
11. How do you use `xargs` to process a large list of items efficiently in a shell pipeline?
12. How do you implement retry logic with exponential backoff in a bash script?

---

## Advanced Concepts

1. How do you design a modular bash script library with reusable functions for common administrative tasks?
2. How do you implement idempotent shell scripts that can be safely run multiple times without side effects?
3. How do you use `expect` to automate interactive command-line programs that require user input?
4. How do you implement distributed task execution across multiple servers using SSH in a bash script?
5. How do you use `awk` as a complete scripting language for complex log processing and reporting?
6. How do you implement a bash script with proper signal handling for graceful shutdown of long-running tasks?
7. How do you use `sed` with advanced regular expressions for complex text transformation tasks?
8. How do you integrate bash scripts with systemd for proper service management and logging?

---

## Scenario-Based Questions

1. A cron job that runs a critical backup script is silently failing without any notification. How do you add proper error detection and alerting to the script?
2. A bash script that processes files is taking too long because it processes files sequentially. How do you refactor it to process files in parallel while controlling concurrency?
3. You need to automate a complex server provisioning process that involves multiple steps, each of which can fail. How do you design the script to be resumable from the point of failure?
4. A cron job is running but producing no output and no errors. How do you debug a cron job that works when run manually but fails when run by cron?
5. You need to automate a task that requires different behavior on different Linux distributions. How do you write a portable script that handles RHEL, Ubuntu, and SUSE?

---

## Troubleshooting Questions

1. A cron job is not executing at the scheduled time even though the crontab entry appears correct. What are all the possible causes?
2. A bash script works correctly when run interactively but fails when run as a cron job. What environment differences could cause this?
3. A script is consuming excessive memory because it is loading an entire large file into memory. How do you refactor it to process the file in a streaming fashion?
4. A script that uses `sudo` commands is failing when run as a cron job. How do you diagnose and resolve the sudo execution issue?
5. A long-running automation script is leaving temporary files behind when it is interrupted. How do you implement proper cleanup?

---

## Security Questions

1. How do you securely handle passwords and API keys in shell scripts without hardcoding them?
2. How do you validate and sanitize user input in a bash script to prevent command injection?
3. How do you configure cron jobs to run with the minimum required privileges following the principle of least privilege?

---

## Monitoring & Performance Questions

1. How do you implement logging in a bash script so that all output is captured with timestamps and log levels?
2. How do you monitor the execution time and resource usage of cron jobs to detect performance regressions?
3. How do you use systemd timer units to get better visibility into scheduled task execution history?

---

## Automation Questions

1. How do you write a script to automate the complete setup of a new Linux server including user creation, package installation, and service configuration?
2. How do you implement a self-healing automation script that detects and corrects common system issues without human intervention?

---

## Real-Time Production Issues

1. A critical nightly cron job failed silently, and the failure was not discovered until the next morning. How do you implement monitoring and alerting to detect cron job failures immediately?
2. A bash script that modifies production configuration files has a bug that corrupted configurations on 20 servers. How do you quickly identify affected servers and roll back the changes?
3. An automation script is running on a schedule but is taking longer than its scheduled interval, causing overlapping executions. How do you detect and prevent this?
4. A script that manages user accounts accidentally deleted several production user accounts. How do you recover the accounts and implement safeguards to prevent recurrence?
5. A cron job that cleans up temporary files is deleting files that are still in use by running applications. How do you fix the script to safely identify and skip files that are currently open?
