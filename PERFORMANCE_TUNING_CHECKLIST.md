# ⚡ Linux Performance Tuning Checklist

> A comprehensive checklist for optimizing Linux system performance across CPU, memory, disk, and network subsystems.

---

## 🖥️ CPU Performance Tuning

### CPU Governor & Frequency
- [ ] Check current CPU governor: `cpupower frequency-info`
- [ ] Set performance governor: `cpupower frequency-set -g performance`
- [ ] Make governor persistent: configure in `/etc/rc.local` or systemd unit
- [ ] Disable CPU frequency scaling for latency-sensitive workloads
- [ ] Check for CPU throttling: `dmesg | grep -i throttl`
- [ ] Verify turbo boost status: `cat /sys/devices/system/cpu/intel_pstate/no_turbo`
- [ ] Check C-state settings for low-latency requirements
- [ ] Disable power-saving C-states if needed: configure in BIOS or kernel parameters

### CPU Scheduling
- [ ] Check current scheduler: `cat /sys/block/<dev>/queue/scheduler`
- [ ] Check NUMA topology: `numactl --hardware`
- [ ] Check NUMA memory access patterns: `numastat`
- [ ] Pin latency-sensitive processes to specific CPUs: `taskset -cp <cpus> <PID>`
- [ ] Configure `irqbalance` for interrupt distribution
- [ ] Check CPU affinity for network IRQs: `cat /proc/irq/<N>/smp_affinity`
- [ ] Tune `kernel.sched_migration_cost_ns` for workload type
- [ ] Check for CPU steal time in virtualized environments

### Process Priority
- [ ] Identify CPU-intensive processes: `ps aux --sort=-%cpu | head -20`
- [ ] Adjust nice values for non-critical processes: `renice +10 <PID>`
- [ ] Set real-time priority for critical processes: `chrt -f 99 <command>`
- [ ] Configure cgroup CPU quotas for service isolation

---

## 💾 Memory Performance Tuning

### Virtual Memory Settings
- [ ] Check current swappiness: `cat /proc/sys/vm/swappiness`
- [ ] Tune swappiness for workload (10 for servers, 60 default): `sysctl -w vm.swappiness=10`
- [ ] Check dirty page ratios: `sysctl vm.dirty_ratio vm.dirty_background_ratio`
- [ ] Tune dirty ratios for write-heavy workloads
- [ ] Check overcommit settings: `cat /proc/sys/vm/overcommit_memory`
- [ ] Configure overcommit for database workloads: `vm.overcommit_memory=2`
- [ ] Check OOM killer configuration: `cat /proc/<PID>/oom_score_adj`
- [ ] Protect critical processes from OOM: `echo -1000 > /proc/<PID>/oom_score_adj`

### Huge Pages
- [ ] Check current huge page usage: `cat /proc/meminfo | grep Huge`
- [ ] Configure static huge pages: `sysctl -w vm.nr_hugepages=<N>`
- [ ] Make huge pages persistent: add to `/etc/sysctl.d/`
- [ ] Configure transparent huge pages (THP): `cat /sys/kernel/mm/transparent_hugepage/enabled`
- [ ] Disable THP for database workloads: `echo never > /sys/kernel/mm/transparent_hugepage/enabled`
- [ ] Make THP setting persistent via systemd or rc.local

### Memory Monitoring
- [ ] Check memory pressure: `vmstat -s`
- [ ] Monitor page fault rates: `vmstat 1 10`
- [ ] Check slab cache usage: `slabtop`
- [ ] Monitor swap usage trends: `sar -S 1 10`
- [ ] Check NUMA memory balance: `numastat -m`

---

## 💿 Disk I/O Performance Tuning

### I/O Scheduler
- [ ] Check current I/O scheduler: `cat /sys/block/<dev>/queue/scheduler`
- [ ] Set `none` or `mq-deadline` for NVMe SSDs
- [ ] Set `mq-deadline` for HDDs with databases
- [ ] Set `bfq` for desktop/mixed workloads
- [ ] Make scheduler persistent: add udev rule in `/etc/udev/rules.d/`

### Block Device Tuning
- [ ] Check queue depth: `cat /sys/block/<dev>/queue/nr_requests`
- [ ] Increase queue depth for SSDs: `echo 256 > /sys/block/<dev>/queue/nr_requests`
- [ ] Check read-ahead setting: `blockdev --getra /dev/<dev>`
- [ ] Tune read-ahead for sequential workloads: `blockdev --setra 4096 /dev/<dev>`
- [ ] Disable read-ahead for random I/O workloads: `blockdev --setra 0 /dev/<dev>`
- [ ] Check rotational flag: `cat /sys/block/<dev>/queue/rotational`

### Filesystem Tuning
- [ ] Mount with `noatime` to reduce write overhead: add to `/etc/fstab`
- [ ] Use `relatime` as a compromise for atime tracking
- [ ] Enable `discard` (TRIM) for SSDs: add `discard` mount option or use `fstrim`
- [ ] Schedule periodic TRIM: `systemctl enable fstrim.timer`
- [ ] Tune ext4 journal mode for performance: `data=writeback` in `/etc/fstab`
- [ ] Check XFS filesystem fragmentation: `xfs_db -r -c frag /dev/<dev>`
- [ ] Defragment XFS if needed: `xfs_fsr /dev/<dev>`

### LVM Tuning
- [ ] Check LVM striping configuration for parallel I/O
- [ ] Configure LVM cache (lvmcache) for hot data
- [ ] Monitor LVM thin pool usage: `lvs -a`
- [ ] Check LVM I/O statistics: `lvdisplay --maps`

---

## 🌐 Network Performance Tuning

### TCP/IP Stack Tuning
- [ ] Increase TCP socket buffer sizes:
  - `net.core.rmem_max = 134217728`
  - `net.core.wmem_max = 134217728`
  - `net.ipv4.tcp_rmem = 4096 87380 134217728`
  - `net.ipv4.tcp_wmem = 4096 65536 134217728`
- [ ] Enable TCP window scaling: `net.ipv4.tcp_window_scaling = 1`
- [ ] Tune connection backlog: `net.core.somaxconn = 65535`
- [ ] Increase local port range: `net.ipv4.ip_local_port_range = 1024 65535`
- [ ] Tune TIME_WAIT handling: `net.ipv4.tcp_tw_reuse = 1`
- [ ] Increase connection tracking table: `net.netfilter.nf_conntrack_max = 1048576`
- [ ] Enable TCP fast open: `net.ipv4.tcp_fastopen = 3`

### NIC Tuning
- [ ] Check NIC ring buffer sizes: `ethtool -g <interface>`
- [ ] Increase ring buffer: `ethtool -G <interface> rx 4096 tx 4096`
- [ ] Check interrupt coalescing: `ethtool -c <interface>`
- [ ] Tune interrupt coalescing for latency vs throughput
- [ ] Enable RSS (Receive Side Scaling): verify with `ethtool -l <interface>`
- [ ] Configure RPS/RFS for multi-queue NICs
- [ ] Check and enable NIC offload features: `ethtool -k <interface>`
- [ ] Enable TSO, GSO, GRO for throughput workloads

---

## 🔧 System-Wide Performance Settings

### File Descriptor Limits
- [ ] Check current limits: `ulimit -n`
- [ ] Increase system-wide limit: `fs.file-max = 2097152` in sysctl
- [ ] Increase per-process limit in `/etc/security/limits.conf`
- [ ] Configure service-specific limits in systemd unit files: `LimitNOFILE=65536`
- [ ] Verify effective limits: `cat /proc/<PID>/limits`

### Process & Thread Limits
- [ ] Check max processes: `ulimit -u`
- [ ] Increase max threads: `kernel.threads-max = 4194304`
- [ ] Check max map count for JVM workloads: `vm.max_map_count = 262144`
- [ ] Increase max map count for Elasticsearch: `sysctl -w vm.max_map_count=262144`

### Performance Profiling
- [ ] Establish performance baseline before tuning
- [ ] Use `perf stat` to measure hardware counters
- [ ] Use `perf record` + `perf report` for CPU profiling
- [ ] Use `iostat -xz 1` for disk I/O baseline
- [ ] Use `sar -n DEV 1` for network baseline
- [ ] Document all changes with before/after measurements
- [ ] Test under realistic load before applying to production
- [ ] Monitor for regressions after applying tuning

---

## 📊 Performance Monitoring Tools Reference

| Tool | Purpose |
|------|---------|
| `top` / `htop` | Real-time CPU and memory overview |
| `vmstat 1` | CPU, memory, swap, I/O summary |
| `iostat -xz 1` | Per-device disk I/O statistics |
| `iotop` | Per-process disk I/O |
| `sar` | Historical performance data collection |
| `perf stat` | Hardware performance counters |
| `mpstat -P ALL` | Per-CPU utilization |
| `pidstat` | Per-process CPU/memory/I/O |
| `numastat` | NUMA memory statistics |
| `ss -s` | Socket statistics summary |
| `ethtool -S` | NIC hardware statistics |
| `blktrace` | Block I/O tracing |
| `bpftrace` | Dynamic kernel tracing |

---

*Always measure before and after tuning. Never apply multiple changes simultaneously — tune one parameter at a time and measure the impact.*
