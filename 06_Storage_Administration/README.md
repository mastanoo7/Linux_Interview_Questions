# Storage Administration Interview Questions

---

## Core Concepts

1. What is the difference between MBR and GPT partition table formats, and when would you choose one over the other?
2. What is the difference between a primary partition, an extended partition, and a logical partition in MBR?
3. What is the difference between `fdisk`, `gdisk`, and `parted` for disk partitioning?
4. What is the difference between a filesystem and a partition?
5. What are the differences between ext4, XFS, and Btrfs filesystems in terms of features and use cases?
6. What is the purpose of the `mkfs` command, and what key options should be considered when creating a filesystem?
7. What is the difference between a mount point and a filesystem?
8. What is the purpose of the `/etc/fstab` file, and what are the six fields in each entry?
9. What is the difference between `mount -o ro` and `mount -o remount,ro`?
10. What is LVM (Logical Volume Manager), and what are its three main components?
11. What is the difference between a physical volume (PV), volume group (VG), and logical volume (LV) in LVM?
12. What is the purpose of swap space, and how does swappiness affect system behavior?
13. What is the difference between RAID 0, RAID 1, RAID 5, and RAID 10 in terms of performance and redundancy?
14. What is the difference between hardware RAID and software RAID (mdadm)?
15. What is Stratis storage, and how does it differ from traditional LVM?
16. What is VDO (Virtual Data Optimizer), and what deduplication and compression features does it provide?
17. What is the purpose of `fsck`, and when should it be run?
18. What is the difference between `df -h` and `du -sh` for disk usage reporting?

---

## Intermediate Concepts

1. How do you extend a logical volume and resize the filesystem online without unmounting?
2. How do you reduce a logical volume, and what precautions must be taken before shrinking?
3. How do you add a new physical disk to an existing LVM volume group?
4. How do you create a LVM snapshot, and what are its use cases in production?
5. How do you configure a software RAID 1 array using `mdadm` on two new disks?
6. How do you replace a failed disk in a software RAID 5 array without data loss?
7. How do you configure persistent mount options in `/etc/fstab` for a network filesystem?
8. How do you use `tune2fs` to modify ext4 filesystem parameters on a mounted filesystem?
9. How do you use `xfs_repair` to repair a corrupted XFS filesystem?
10. How do you configure and manage swap partitions and swap files?
11. How do you use `lsblk`, `blkid`, and `fdisk -l` together to get a complete picture of disk layout?
12. How do you configure disk quotas for users and groups on an ext4 or XFS filesystem?

---

## Advanced Concepts

1. How does LVM thin provisioning work, and what are the risks of over-provisioning?
2. How do you configure LVM cache (lvmcache) to use an SSD as a cache for a slower HDD volume?
3. How does the XFS filesystem handle metadata journaling, and how do you tune it for high-write workloads?
4. How do you use `dmsetup` to inspect and manage device mapper targets?
5. How do you configure multipath I/O (MPIO) for a SAN-attached storage device?
6. How does the Linux I/O scheduler work, and how do you select the appropriate scheduler for different workloads?
7. How do you use `fio` to benchmark storage performance and identify I/O bottlenecks?
8. How do you configure Stratis with encryption and manage pool snapshots?

---

## Scenario-Based Questions

1. A production server's root filesystem is at 95% capacity. You cannot add new disks immediately. How do you free up space and implement a long-term solution?
2. A logical volume needs to be extended but the volume group has no free space. How do you add capacity without downtime?
3. A disk in a RAID 5 array has failed, and a second disk is showing read errors. How do you handle this critical situation to prevent data loss?
4. An application requires a filesystem that supports snapshots for consistent backups while the application is running. How do you design and implement this storage solution?
5. After a server crash, the XFS filesystem on the data volume will not mount and reports journal errors. How do you recover the filesystem?

---

## Troubleshooting Questions

1. A filesystem shows 0% free space in `df` output, but `du` shows only 60% usage. What is the likely cause and how do you resolve it?
2. After adding a new disk and creating a partition, the partition is not visible after a reboot. How do you make the partition persistent?
3. An LVM snapshot is growing rapidly and is about to run out of space. What happens when it fills up, and how do you prevent data loss?
4. A `mount` command fails with "wrong fs type, bad option, bad superblock." How do you diagnose and recover the filesystem?
5. After a power failure, a server boots but one of the data filesystems fails to mount automatically. How do you diagnose and recover it?

---

## Security Questions

1. How do you configure LUKS encryption on a new disk and integrate it with `/etc/crypttab` for automatic unlocking at boot?
2. How do you use mount options such as `noexec`, `nosuid`, and `nodev` to harden filesystem security?
3. How do you audit disk encryption status across all volumes on a production server?

---

## Monitoring & Performance Questions

1. How do you use `iostat` to identify disk I/O bottlenecks and distinguish between read and write performance issues?
2. How do you monitor LVM thin pool utilization and configure alerts before the pool runs out of space?
3. How do you identify which process is causing high disk I/O using `iotop` and `blktrace`?

---

## Automation Questions

1. How do you write a script to automatically extend a logical volume and resize the filesystem when it reaches 85% capacity?
2. How do you automate disk health monitoring using `smartmontools` and configure email alerts for failing drives?

---

## Real-Time Production Issues

1. A production database server's data volume is filling up rapidly due to unexpected write activity. How do you identify the source and implement an immediate mitigation?
2. A RAID 1 array is degraded because one disk failed overnight. The server is still running. How do you replace the disk and rebuild the array during business hours?
3. After an LVM volume group migration, some logical volumes are not activating at boot. How do you diagnose and fix the activation issue?
4. A filesystem corruption is causing application errors, but the server cannot be taken offline for maintenance. How do you perform an online filesystem check and repair?
5. The `/var/log` filesystem is full, causing the syslog daemon to stop writing logs and several services to fail. How do you resolve this immediately and implement a permanent fix?
