# File & Directory Management Interview Questions

---

## Core Concepts

1. What is the difference between absolute and relative paths in Linux?
2. How do Linux file permissions work, and what does each octal digit represent?
3. What is the difference between `chmod 755` and `chmod u=rwx,go=rx`?
4. What is the sticky bit, and in which scenarios is it applied on directories?
5. What is the setuid bit, and what security implications does it have on executables?
6. What is the setgid bit, and how does it affect file creation within a directory?
7. What is the difference between a hard link and a symbolic link, and when would you use each?
8. What are the limitations of hard links that symbolic links do not have?
9. What is an inode, and what information does it store about a file?
10. What is the difference between `cp`, `mv`, and `rsync` for file operations?
11. What does the `umask` value control, and how is the effective permission calculated?
12. What is the purpose of the `chattr` command, and what does the immutable attribute (`+i`) do?
13. What is the difference between `find` and `locate` for file searching?
14. What are extended attributes (xattrs), and how are they used in Linux?
15. What is the difference between `>`, `>>`, `2>`, and `2>&1` in shell redirection?
16. What is the purpose of `/dev/null`, and how is it used in shell scripting?
17. What does `lsattr` display, and how does it differ from `ls -l`?
18. What is the difference between `tar`, `gzip`, `bzip2`, and `xz` compression formats?

---

## Intermediate Concepts

1. How do you recursively change ownership of all files in a directory tree?
2. How do you find all files with the setuid bit set across the entire filesystem?
3. How do you use `find` to locate files modified within the last 24 hours and larger than 100MB?
4. How do you preserve file permissions, ownership, and timestamps when copying files with `cp`?
5. How do you create a compressed archive of a directory while excluding certain file patterns?
6. How do you use `rsync` to synchronize two directories while preserving all file attributes?
7. What is the difference between `ln -s` and `ln` without options?
8. How do you identify and remove broken symbolic links in a directory tree?
9. How do you use `sed` to perform an in-place substitution across multiple files?
10. How do you use `awk` to extract specific columns from a log file?
11. How do you split a large file into smaller chunks and reassemble them?
12. How do you securely delete a file so its contents cannot be recovered?

---

## Advanced Concepts

1. How does the Linux VFS (Virtual File System) layer abstract different filesystem types?
2. What is the difference between `O_SYNC`, `O_DSYNC`, and `O_DIRECT` file open flags?
3. How do you use `inotifywait` to monitor filesystem events in real time?
4. What is the impact of a large number of small files on filesystem performance and inode usage?
5. How do you recover a deleted file that is still open by a running process?
6. What is the difference between `flock` and `fcntl` file locking mechanisms?
7. How does copy-on-write (COW) work in filesystems like Btrfs and how does it affect file operations?
8. What is sparse file support, and how do you create and manage sparse files in Linux?

---

## Scenario-Based Questions

1. A developer accidentally deleted a critical configuration file on a production server. The file is not in any backup. How do you attempt to recover it?
2. A directory on a shared server has files being created by multiple users, but users are deleting each other's files. How do you configure permissions to prevent this?
3. A script is failing because it cannot write to a file, even though the file permissions appear correct. What other factors could be preventing the write operation?
4. You need to transfer a 50GB directory from one server to another while preserving all permissions and minimizing transfer time. What approach do you use?
5. A production log directory is consuming excessive disk space. How do you identify the largest files and implement a cleanup strategy without disrupting running services?

---

## Troubleshooting Questions

1. A file shows correct permissions but a user still receives "Permission denied" when trying to access it. What are all the possible causes you would investigate?
2. A symbolic link that previously worked is now broken after a filesystem reorganization. How do you identify and fix all broken symlinks in a directory tree?
3. A `find` command is taking an extremely long time on a large filesystem. How do you optimize the search?
4. A file cannot be deleted even by root, and `rm -f` returns "Operation not permitted." What is the likely cause and how do you resolve it?
5. After extracting a tar archive, file timestamps are incorrect. How do you preserve original timestamps during extraction?

---

## Security Questions

1. How do you audit all files with world-writable permissions on a production server and remediate them?
2. How do you use `chattr +i` to protect critical system configuration files from accidental or malicious modification?
3. How do you identify all setuid and setgid binaries on a system and assess whether they pose a security risk?

---

## Monitoring & Performance Questions

1. How do you monitor real-time file system activity including which processes are reading and writing which files?
2. How do you identify which process has a specific file open using `lsof`?
3. How do you measure the I/O performance of a specific directory or filesystem using standard Linux tools?

---

## Automation Questions

1. How do you write a shell script to automatically archive and compress log files older than 30 days and remove files older than 90 days?
2. How do you automate the enforcement of specific file permission standards across a directory tree using a cron job?

---

## Real-Time Production Issues

1. A production server's root filesystem is at 100% capacity, but `du` shows total usage is far less than the filesystem size. What is the likely cause and how do you resolve it?
2. A critical application is writing to a log file, but the file is not growing even though the application reports successful writes. What could cause this and how do you investigate?
3. After a failed `rsync` operation, some files on the destination server are partially written and corrupted. How do you identify and remediate the affected files?
4. A directory that should be accessible to a group of users is returning "Permission denied" after a recent ownership change. How do you diagnose and fix the issue without disrupting other users?
5. A nightly backup script is failing because it cannot read certain files due to permission errors, even though it runs as root. What could cause this and how do you resolve it?
