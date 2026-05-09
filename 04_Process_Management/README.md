# Process Management Interview Questions

---

## Core Concepts

1. What is the difference between a process, a thread, and a zombie process in Linux?
2. What does the process state column in `ps` output represent, and what are the possible states?
3. What is the difference between `ps aux` and `ps -ef` output formats?
4. What is the difference between a foreground process and a background process?
5. How do you send a process to the background, and how do you bring it back to the foreground?
6. What is the difference between `kill`, `killall`, and `pkill` commands?
7. What is the difference between SIGTERM (15) and SIGKILL (9), and when should each be used?
8. What is a process group and a session in Linux process management?
9. What is the purpose of the `nice` and `renice` commands, and what is the valid range of niceness values?
10. What is the difference between CPU priority (nice value) and I/O priority (`ionice`)?
11. What is a daemon process, and how does it differ from a regular background process?
12. What is the purpose of `nohup`, and how does it differ from running a process with `&`?
13. What does the `wait` command do in a shell script context?
14. What is the difference between `top` and `htop` for process monitoring?
15. What is the `/proc/<PID>` directory, and what useful information does it contain for a running process?
16. What is the difference between `strace` and `ltrace` for process debugging?
17. What is the purpose of `lsof`, and how is it used to identify open files and network connections per process?
18. What is the difference between real time, user time, and system time in process CPU accounting?

---

## Intermediate Concepts

1. How do you use `systemctl` to manage, start, stop, enable, and check the status of a service?
2. How do you configure a systemd service to automatically restart after a failure?
3. How do you use `cgroups` to limit the CPU and memory usage of a specific process or service?
4. How do you identify which process is consuming the most memory using `smem` or `/proc/<PID>/status`?
5. How do you use `strace` to diagnose why a process is hanging or failing silently?
6. How do you set CPU affinity for a process using `taskset`?
7. How do you use `pstree` to visualize the parent-child relationship of processes?
8. How do you identify all child processes of a specific parent process?
9. How do you configure a systemd unit file to run a service as a specific non-root user?
10. How do you use `systemd-analyze` to identify services that are slowing down the boot process?
11. How do you use `perf` to profile CPU usage of a specific process?
12. How do you handle a process that ignores SIGTERM and cannot be killed with SIGKILL?

---

## Advanced Concepts

1. How does the Linux completely fair scheduler (CFS) allocate CPU time, and how do scheduling classes affect process priority?
2. What is the difference between real-time scheduling policies (`SCHED_FIFO`, `SCHED_RR`) and normal scheduling (`SCHED_OTHER`)?
3. How do you use `systemd` resource control directives (`CPUQuota`, `MemoryLimit`, `IOWeight`) in unit files?
4. What is the difference between `fork()`, `exec()`, and `clone()` system calls in process creation?
5. How does Linux handle zombie processes, and what does it indicate if a system has a large number of zombies?
6. What is the purpose of `prctl()` system call, and how is it used for process capability management?
7. How do you use `perf stat` and `perf record` to analyze CPU performance bottlenecks at the process level?
8. What is the difference between process capabilities and traditional root privileges in Linux?

---

## Scenario-Based Questions

1. A critical production service is consuming 100% CPU and making the server unresponsive. How do you safely investigate and resolve this without immediately killing the process?
2. A batch job that normally takes 30 minutes has been running for 6 hours and appears stuck. How do you determine if it is deadlocked, waiting on I/O, or in an infinite loop?
3. After a deployment, multiple worker processes are accumulating as zombies. How do you identify the parent process responsible and resolve the issue?
4. A service needs to be restarted but has active connections that must not be dropped. How do you perform a graceful restart?
5. A process is consuming all available file descriptors on the system, causing other services to fail. How do you identify the offending process and resolve the issue?

---

## Troubleshooting Questions

1. A process shows as "D" state (uninterruptible sleep) in `ps` output and cannot be killed. What are the possible causes and how do you investigate?
2. A systemd service fails to start and `systemctl status` shows an exit code but no useful error message. How do you get more detailed diagnostic information?
3. A process is leaking memory and the system is slowly running out of RAM. How do you confirm the leak and identify which memory regions are growing?
4. After sending SIGHUP to a service for configuration reload, the service is not picking up the new configuration. How do you diagnose this?
5. A cron job is not executing at the scheduled time. How do you systematically diagnose why the job is not running?

---

## Security Questions

1. How do you use Linux capabilities to run a service with only the specific privileges it needs instead of running it as root?
2. How do you audit all processes running as root on a production server and identify which ones should be running as non-privileged users?
3. How do you configure systemd service hardening options such as `NoNewPrivileges`, `ProtectSystem`, and `PrivateTmp`?

---

## Monitoring & Performance Questions

1. How do you use `sar` to collect and analyze historical CPU, memory, and I/O utilization data?
2. How do you identify processes causing high I/O wait using `iotop` and correlate with disk activity?
3. How do you use `pidstat` to monitor per-process CPU, memory, and I/O statistics over time?

---

## Automation Questions

1. How do you write a shell script to monitor a critical process and automatically restart it if it dies?
2. How do you use systemd watchdog functionality to automatically restart a service that becomes unresponsive?

---

## Real-Time Production Issues

1. A production server's load average is 40 on a 4-core system, but CPU utilization appears normal. What does this indicate and how do you investigate?
2. A web application is intermittently timing out, and investigation shows the worker processes are being OOM-killed. How do you confirm this and implement a solution?
3. After a kernel update, a critical service is failing to start due to a missing shared library. How do you identify the missing library and resolve the dependency?
4. A process is writing to a log file that has been deleted, causing disk space to not be reclaimed. How do you identify this situation and recover the disk space without restarting the process?
5. Multiple services on a server are failing because the system has reached the maximum number of open file descriptors. How do you diagnose, resolve, and prevent this issue?
