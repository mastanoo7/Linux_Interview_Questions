# Package Management Interview Questions

---

## Core Concepts

1. What is the difference between RPM and YUM/DNF package managers?
2. What information is stored inside an RPM package, and how do you inspect it without installing?
3. What is the difference between `yum` and `dnf`, and why was DNF introduced as the replacement?
4. What is a package repository, and what files define repository configuration on RHEL/CentOS systems?
5. What is the difference between `dnf install`, `dnf update`, and `dnf upgrade`?
6. What is the RPM database, and where is it stored on the filesystem?
7. What is the difference between a source RPM (SRPM) and a binary RPM?
8. What is the purpose of GPG key verification in package management, and how does it work?
9. What is the difference between `dnf remove` and `dnf erase`?
10. What is a package group in DNF, and how do you install or remove an entire group?
11. What is the purpose of `dnf autoremove`, and when should it be used carefully?
12. What is the difference between `rpm -i`, `rpm -U`, and `rpm -F` installation modes?
13. What is a module stream in DNF, and how does it differ from a standard package?
14. What is the purpose of `dnf history`, and how do you use it to roll back a transaction?
15. What is the difference between `dnf check-update` and `dnf updateinfo`?
16. What is the purpose of the `/var/cache/dnf` directory, and how do you manage its size?
17. What is a package epoch, and why is it used in RPM versioning?
18. What is the difference between `rpm -qa` and `dnf list installed`?

---

## Intermediate Concepts

1. How do you configure a local YUM/DNF repository from an ISO image for offline package installation?
2. How do you use `dnf` to install a specific version of a package when multiple versions are available?
3. How do you use `rpm -V` to verify the integrity of installed packages and what does each output character mean?
4. How do you use `dnf repoquery` to find which package provides a specific file or command?
5. How do you configure DNF to use a proxy server for package downloads?
6. How do you pin a package to a specific version to prevent it from being updated?
7. How do you use `createrepo` to create a custom RPM repository?
8. How do you configure repository priorities when multiple repositories provide the same package?
9. How do you use `dnf module` commands to switch between application streams?
10. How do you extract files from an RPM package without installing it?
11. How do you configure automatic security updates using `dnf-automatic`?
12. How do you use `rpm2cpio` to inspect or extract the contents of an RPM file?

---

## Advanced Concepts

1. How does DNF dependency resolution work, and what happens when there are conflicting dependencies?
2. How do you build a custom RPM package from source using `rpmbuild`?
3. How do you configure a Satellite or Spacewalk server for centralized package management in an enterprise environment?
4. How do you use `dnf` with subscription-manager on RHEL to manage entitlements and repositories?
5. What is the difference between `BaseOS` and `AppStream` repositories in RHEL 8/9?
6. How do you configure DNF plugins such as `versionlock` and `needs-restarting`?
7. How do you troubleshoot GPG key import failures when adding a new repository?
8. How do you manage package exclusions in `/etc/dnf/dnf.conf` and per-repository configuration?

---

## Scenario-Based Questions

1. A production server cannot reach the internet, and you need to install a package with multiple dependencies. How do you set up an offline installation method?
2. After a `dnf update`, a critical application stops working due to a library version change. How do you identify the problematic update and roll it back?
3. A package installation fails with a dependency conflict between two packages. How do you diagnose and resolve the conflict without removing critical packages?
4. You need to deploy the same set of packages across 50 servers consistently. How do you approach this at scale?
5. A security vulnerability is announced in a package, and you need to identify all servers in your environment that have the vulnerable version installed. How do you do this efficiently?

---

## Troubleshooting Questions

1. `dnf update` fails with "Error: Failed to synchronize cache for repo." How do you diagnose and resolve repository synchronization failures?
2. The RPM database is corrupted and package operations are failing. How do you rebuild the RPM database safely?
3. A package shows as installed in `rpm -qa` but its files are missing from the filesystem. How do you reinstall only that package?
4. `dnf` is extremely slow when resolving dependencies. What are the possible causes and how do you optimize it?
5. A package installation fails with "nothing provides" error even though the package exists in the repository. How do you diagnose this?

---

## Security Questions

1. How do you verify that all installed packages on a system have not been tampered with using RPM verification?
2. How do you configure DNF to only install packages from trusted, GPG-signed repositories and reject unsigned packages?
3. How do you use `dnf updateinfo` to identify and prioritize security patches that need to be applied?

---

## Monitoring & Performance Questions

1. How do you generate a report of all packages that have available security updates across a fleet of servers?
2. How do you monitor and audit package installation and removal activity on a production server?
3. How do you identify which recently installed or updated package caused a system regression?

---

## Automation Questions

1. How do you write a script to automate the installation of a standard package baseline across newly provisioned servers?
2. How do you configure `dnf-automatic` to automatically download and apply security updates while sending email notifications?

---

## Real-Time Production Issues

1. A production server's `/var` partition is full due to accumulated DNF cache and old package data. How do you safely reclaim disk space?
2. After a failed partial update, the system has inconsistent package versions causing application errors. How do you identify and resolve the inconsistency?
3. A critical security patch needs to be applied to 200 production servers within a 4-hour maintenance window. How do you plan and execute this efficiently?
4. A package update changed a configuration file that was customized for production, overwriting the custom settings. How do you recover the configuration and prevent this in future updates?
5. The subscription on a RHEL server has expired, and `dnf` is refusing to install packages. How do you resolve this in a production environment where immediate re-subscription is not possible?
