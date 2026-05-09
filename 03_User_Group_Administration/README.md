# User & Group Administration Interview Questions

---

## Core Concepts

1. What is the difference between `/etc/passwd`, `/etc/shadow`, and `/etc/group` files?
2. What fields are present in `/etc/passwd`, and what does each field represent?
3. What is the difference between `useradd` and `adduser` commands?
4. What is the purpose of the `/etc/skel` directory?
5. What is the difference between a system account and a regular user account in Linux?
6. How do you lock and unlock a user account without deleting it?
7. What is the difference between `usermod -L` and `passwd -l` for locking accounts?
8. What is the purpose of the `/etc/sudoers` file, and why should it only be edited with `visudo`?
9. What is the difference between `su` and `sudo`, and when would you use each?
10. What are ACLs (Access Control Lists), and how do they extend standard Linux file permissions?
11. What is PAM (Pluggable Authentication Modules), and what is its role in Linux authentication?
12. What is the difference between primary group and supplementary groups for a user?
13. What does the `id` command display, and how is it useful for troubleshooting permission issues?
14. What is the purpose of the `/etc/login.defs` file?
15. How does the `newgrp` command work, and what does it change in the current session?
16. What is the difference between `chage -l` and `passwd -S` for viewing account aging information?
17. What is the `wheel` group, and what is its significance in RHEL/CentOS systems?
18. What is the difference between `/etc/sudoers` and files in `/etc/sudoers.d/`?

---

## Intermediate Concepts

1. How do you configure password complexity requirements using PAM on a RHEL-based system?
2. How do you set up password aging policies including minimum age, maximum age, and warning period?
3. How do you configure sudo access for a user to run only specific commands without a password?
4. How do you use `getfacl` and `setfacl` to configure ACLs on a shared directory?
5. How do you configure a default ACL on a directory so that new files inherit specific permissions?
6. How do you force a user to change their password on the next login?
7. How do you configure account lockout after a specified number of failed login attempts using PAM?
8. How do you migrate user accounts from one Linux server to another while preserving UIDs and GIDs?
9. How do you configure LDAP-based authentication on a Linux system?
10. What is the `nsswitch.conf` file, and how does it control the order of name resolution for users and groups?
11. How do you configure sudo logging to capture all commands executed via sudo?
12. How do you use `authconfig` or `authselect` to configure authentication sources on RHEL 8?

---

## Advanced Concepts

1. How does PAM stack processing work, and what is the difference between `required`, `requisite`, `sufficient`, and `optional` control flags?
2. How do you implement two-factor authentication for SSH logins using PAM on a Linux server?
3. How do you configure centralized user authentication using SSSD with Active Directory?
4. What is the difference between UID 0 and root privileges, and can a non-root user have UID 0?
5. How do you audit all sudo activity and failed authentication attempts on a production server?
6. What are the security implications of having users in the `docker` group, and how does it relate to privilege escalation?
7. How does the `nologin` shell differ from `/bin/false`, and when would you use each?
8. How do you configure resource limits per user using `/etc/security/limits.conf` and PAM?

---

## Scenario-Based Questions

1. A user reports they cannot log in to a server even though their account exists. Walk through the complete troubleshooting process to identify the cause.
2. A junior administrator accidentally deleted the `/etc/shadow` file on a production server. How do you recover user authentication without rebooting?
3. You need to grant a developer temporary sudo access to a specific server for a maintenance window, then automatically revoke it. How do you implement this?
4. A shared project directory needs to allow multiple teams to read and write files, but each team should only be able to delete their own files. How do you configure this?
5. After integrating with Active Directory via SSSD, some users can log in but others cannot. How do you diagnose and resolve the authentication failures?

---

## Troubleshooting Questions

1. A user can authenticate via SSH key but cannot run `sudo` commands even though they are in the sudoers file. What do you investigate?
2. A PAM configuration change has locked out all users including root from logging in. How do you recover access to the system?
3. A user's home directory permissions are incorrect after a restore from backup, causing login failures. How do you identify and fix all affected permission issues?
4. ACL entries on a directory are not being inherited by newly created files. What is the likely cause and how do you fix it?
5. A service account's password expired, causing an application to fail authentication. How do you resolve this and prevent recurrence?

---

## Security Questions

1. How do you audit all users with UID 0 or with sudo privileges on a production server?
2. How do you configure PAM to enforce a minimum password length, complexity, and history policy across all user accounts?
3. How do you detect and remediate accounts with empty passwords or no password hash in `/etc/shadow`?

---

## Monitoring & Performance Questions

1. How do you monitor all user login and logout activity on a production server in real time?
2. How do you generate a report of all users who have not logged in within the last 90 days?
3. How do you track all commands executed by a specific user during a session for audit purposes?

---

## Automation Questions

1. How do you write a script to create multiple user accounts from a CSV file while setting initial passwords and group memberships?
2. How do you automate the detection and disabling of inactive user accounts that have not logged in for more than 60 days?

---

## Real-Time Production Issues

1. After an OS upgrade, all LDAP-authenticated users are unable to log in. Local accounts still work. How do you diagnose and restore LDAP authentication?
2. A production application is failing because its service account was locked due to too many failed authentication attempts. How do you unlock it and prevent recurrence?
3. A security audit reveals that several user accounts have been granted unrestricted sudo access without proper authorization. How do you audit, remediate, and prevent this going forward?
4. A user's account was deleted but their files are now showing numeric UIDs instead of usernames. How do you identify all orphaned files and reassign ownership?
5. After a server migration, group memberships are not being recognized correctly, causing permission errors for multiple users. How do you diagnose and fix the group resolution issue?
