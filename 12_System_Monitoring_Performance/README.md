# System Monitoring & Performance Interview Questions

---

## Core Concepts

1. What is the difference between CPU utilization, CPU load average, and CPU run queue?
2. What does the `top` command display, and how do you interpret the CPU usage breakdown (us, sy, ni, id, wa, hi, si, st)?
3. What is the difference between `free -m` output fields: total, used, free, shared, buff/cache, and available?
4. What is the difference between virtual memory, resident memory (RSS), and shared memory for a process?
5. What is the purpose of the `vmstat` command, and what do the `r`, `b`, `si`, and `so` columns indicate?
6. What is the difference between `iostat` and `iotop` for disk I/O monitoring?
7. What does the `wa` (iowait) percentage in CPU statistics indicate, and when is it a concern?
8. What is the difference between `sar` and `top` for performance monitoring?
9. What is the purpose of `/proc/meminfo`, and which fields are most important for memory analysis?
10. What is the difference between page faults (minor vs. major) and how do they affect performance?
11. What is the purpose of `dstat`, and how does it combine multiple system statistics?
12. What is the difference between throughput and latency as performance metrics?
13. What is the purpose of `perf` tool, and what types of performance analysis can it perform?
14. What is the difference between `uptime` output and what each field represents?
15. What is the purpose of `nmon`, and what makes it useful for performance data collection?

---

## Intermediate Concepts

1. How do you use `sar` to collect and report historical CPU, memory, disk, and network statistics?
2. How do you identify memory leaks in a running application using `/proc/<PID>/smaps` and `valgrind`?
3. How do you use `perf stat` to measure hardware performance counters for a specific process?
4. How do you configure `sysstat` to collect performance data at regular intervals and retain historical data?
5. How do you use `numactl` to optimize memory allocation for NUMA-aware applications?
6. How do you identify and resolve CPU throttling issues on a server with thermal or power management constraints?
7. How do you use `mpstat` to analyze per-CPU utilization and identify CPU imbalance?
8. How do you use `pidstat` to monitor per-process CPU, memory, and I/O statistics over time?
9. How do you configure kernel hugepages for database workloads and measure the performance impact?
10. How do you use `blktrace` and `blkparse` to analyze disk I/O patterns at the block device level?
11. How do you identify and resolve TCP socket buffer exhaustion causing network performance degradation?
12. How do you use `strace -c` to profile system call usage and identify performance bottlenecks?

---

## Advanced Concepts

1. How does the Linux page cache work, and how do you tune it for different workload types?
2. How do you use `perf record` and `perf report` to generate CPU flame graphs for performance analysis?
3. How do you configure and use `cgroups v2` to enforce resource limits and monitor resource usage per service?
4. How does NUMA topology affect memory access latency, and how do you use `numastat` to identify NUMA imbalance?
5. How do you tune the Linux I/O scheduler for NVMe SSDs versus traditional spinning disks?
6. How do you use eBPF-based tools (bpftrace, BCC tools) for low-overhead production performance analysis?
7. How do you identify and resolve kernel lock contention causing performance degradation on multi-core systems?
8. How do you configure transparent huge pages (THP) and measure its impact on database workload performance?

---

## Scenario-Based Questions

1. A production server's response time has increased significantly. CPU, memory, and disk metrics appear normal. How do you identify the bottleneck?
2. A server's load average is consistently high but CPU utilization is low. What does this indicate and how do you investigate?
3. After a memory upgrade, application performance has not improved as expected. How do you diagnose whether the memory is being utilized effectively?
4. A database server is experiencing periodic performance spikes every hour. How do you correlate the spikes with system activity to identify the cause?
5. A server's performance degrades gradually over several days and recovers after a reboot. How do you identify the resource that is being exhausted?

---

## Troubleshooting Questions

1. `top` shows high CPU steal time (`st`). What does this indicate, and how do you investigate in a virtualized environment?
2. A server shows high iowait but `iostat` shows disk utilization is low. What could cause this discrepancy?
3. Memory usage is growing continuously but no single process shows high RSS. How do you identify the source of memory consumption?
4. A server's network throughput is significantly below the interface capacity. How do you identify whether the bottleneck is CPU, kernel, or NIC?
5. After a kernel update, system performance has degraded. How do you compare performance metrics before and after the update?

---

## Security Questions

1. How do you use performance monitoring tools to detect anomalous resource consumption that may indicate a cryptomining attack or unauthorized process?
2. How do you configure resource limits using `cgroups` and `ulimit` to prevent a single process from consuming all system resources?
3. How do you audit and monitor resource usage by privileged processes to detect potential privilege abuse?

---

## Monitoring & Performance Questions

1. How do you set up a comprehensive monitoring stack using Prometheus and Node Exporter to collect Linux system metrics?
2. How do you configure alerting thresholds for CPU, memory, disk, and network metrics in a production monitoring system?
3. How do you use `collectd` or `telegraf` to collect and forward system metrics to a time-series database?

---

## Automation Questions

1. How do you write a shell script to collect system performance baselines and generate a daily performance report?
2. How do you automate the detection and alerting of performance anomalies using threshold-based monitoring scripts?

---

## Real-Time Production Issues

1. A production server is experiencing a sudden memory exhaustion event causing the OOM killer to terminate processes. How do you respond, identify the cause, and prevent recurrence?
2. A server's CPU is at 100% utilization and the system is barely responsive. How do you identify the offending process and reduce CPU usage without rebooting?
3. Disk I/O on a production server has spiked to 100% utilization, causing application timeouts. How do you identify the process causing the I/O and implement a mitigation?
4. A server is experiencing network packet loss during peak traffic hours. How do you determine if the issue is CPU-related, NIC-related, or network infrastructure-related?
5. After a configuration change, a server's performance has degraded significantly. How do you use performance monitoring tools to identify which subsystem is affected?
