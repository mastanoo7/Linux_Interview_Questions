# Backup & Recovery Interview Questions

---

## Core Concepts

1. What is the difference between a full backup, incremental backup, and differential backup?
2. What is the difference between RTO (Recovery Time Objective) and RPO (Recovery Point Objective)?
3. What is the purpose of `tar` for backups, and what are the key options for creating and extracting archives?
4. What is the difference between `tar -c`, `tar -x`, `tar -t`, and `tar -u` operations?
5. What is the purpose of `rsync`, and what does the `--delete` option do?
6. What is the difference between `rsync -a` and `rsync -r` options?
7. What is the difference between a cold backup and a hot backup?
8. What is the purpose of LVM snapshots for backup, and what are their limitations?
9. What is the difference between `dd` and `rsync` for disk-level versus file-level backups?
10. What is the purpose of rescue mode and emergency mode in Linux, and how do you access each?
11. What is the difference between `systemd` rescue target and emergency target?
12. What is the purpose of a bootable recovery USB/ISO for Linux systems?
13. What is the `3-2-1` backup rule, and why is it considered a best practice?
14. What is the difference between on-site and off-site backup storage, and why are both needed?
15. What is the purpose of backup verification, and how do you test backup integrity?

---

## Intermediate Concepts

1. How do you use `rsync` to perform incremental backups with hard links to save space (similar to Time Machine)?
2. How do you create a consistent backup of a running database using LVM snapshots?
3. How do you use `tar` with `--listed-incremental` to implement incremental backups?
4. How do you configure `rsync` as a daemon for centralized backup collection from multiple servers?
5. How do you use `dd` to create a byte-for-byte disk image and restore it to a new disk?
6. How do you boot a RHEL/CentOS server into rescue mode and mount the installed system?
7. How do you recover a system where GRUB2 is corrupted and the server cannot boot?
8. How do you use `chroot` in rescue mode to repair a broken system?
9. How do you recover a forgotten root password on a RHEL 8/9 system?
10. How do you configure automated backups to a remote server using `rsync` over SSH with key authentication?
11. How do you verify the integrity of a tar backup archive without extracting it?
12. How do you implement backup rotation to maintain daily, weekly, and monthly backup sets?

---

## Advanced Concepts

1. How do you design a backup strategy for a high-availability production environment with near-zero RPO?
2. How do you implement application-consistent backups for a running MySQL or PostgreSQL database?
3. How do you use Bacula or Amanda for enterprise-grade centralized backup management?
4. How do you implement cross-region backup replication for disaster recovery?
5. How do you recover a system from a bare-metal failure using only backup data and a rescue environment?
6. How do you implement backup encryption and key management for sensitive data backups?
7. How do you design a disaster recovery runbook and test it without impacting production?
8. How do you use `btrfs send/receive` or ZFS send/receive for efficient snapshot-based replication?

---

## Scenario-Based Questions

1. A production database server has suffered a disk failure and the database is corrupted. You have nightly backups. How do you plan and execute the recovery to minimize data loss?
2. A critical configuration file was accidentally overwritten 3 days ago, and the change was not noticed until today. Your backups run nightly. How do you recover the correct version?
3. A server needs to be migrated to new hardware with a different disk layout. How do you use backup and restore tools to perform the migration with minimal downtime?
4. A ransomware attack has encrypted files on a server. How do you assess the damage, isolate the system, and recover from backups?
5. The backup server itself has failed, and you need to restore a production server from the last known good backup stored on tape. How do you approach this recovery?

---

## Troubleshooting Questions

1. An `rsync` backup job is completing successfully but the destination has significantly less data than the source. How do you diagnose what is being excluded or skipped?
2. A backup restore is failing because the backup archive is corrupted. How do you attempt partial recovery from a damaged tar archive?
3. After booting into rescue mode, the `chroot` environment is not working correctly because `/proc` and `/sys` are not mounted. How do you fix this?
4. An LVM snapshot used for backup is filling up faster than expected and is about to overflow. How do you handle this without corrupting the snapshot?
5. A scheduled backup job is running but taking 10x longer than usual. How do you diagnose the performance degradation?

---

## Security Questions

1. How do you encrypt backup archives using GPG and manage the encryption keys securely?
2. How do you ensure that backup data in transit is protected from interception when sending to a remote server?
3. How do you implement access controls on backup storage to prevent unauthorized access or deletion of backup data?

---

## Monitoring & Performance Questions

1. How do you monitor backup job completion and alert on failures or missed backup windows?
2. How do you measure and optimize `rsync` backup performance for large datasets over a WAN link?
3. How do you track backup storage growth over time and forecast when additional capacity will be needed?

---

## Automation Questions

1. How do you write a comprehensive backup script that performs pre-backup checks, executes the backup, verifies integrity, and sends a status notification?
2. How do you automate backup testing by periodically restoring backups to a test environment and verifying data integrity?

---

## Real-Time Production Issues

1. A production server has crashed and will not boot. You have 2 hours to restore service. Walk through your complete recovery process.
2. A backup job has been silently failing for 2 weeks due to a disk space issue on the backup server. Production data has changed significantly. How do you assess the situation and recover?
3. During a disaster recovery test, you discover that the backup restoration process takes 6 hours, but the RTO requirement is 2 hours. How do you redesign the backup strategy to meet the RTO?
4. A developer accidentally ran `rm -rf /var/lib/mysql` on a production database server. The database is still running in memory. How do you recover without losing data?
5. After restoring a server from backup, applications are failing because the restored configuration references hostnames and IP addresses from the old environment. How do you systematically identify and update all environment-specific references?
