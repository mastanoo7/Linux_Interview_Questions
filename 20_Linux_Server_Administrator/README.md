# Linux Server Administrator Interview Questions

---

## Core Concepts

1. What is the difference between a web server, an application server, and a database server?
2. What is the purpose of a reverse proxy in a multi-tier web application architecture?
3. What is the difference between active-active and active-passive high availability clustering?
4. What is the purpose of a load balancer health check, and what happens when a backend fails a health check?
5. What is the difference between shared storage and replicated storage in a clustered environment?
6. What is the purpose of Pacemaker and Corosync in a Linux high availability cluster?
7. What is the difference between a cold standby, warm standby, and hot standby server?
8. What is the purpose of connection pooling for database servers, and how does it improve performance?
9. What is the difference between horizontal scaling and vertical scaling for web servers?
10. What is the purpose of a CDN (Content Delivery Network), and how does it reduce load on origin servers?
11. What is the difference between synchronous and asynchronous replication for database servers?
12. What is the purpose of server hardening, and what are the key steps in a server hardening checklist?
13. What is the difference between a patch and an upgrade, and how do you manage each in a production environment?
14. What is capacity planning, and what metrics do you use to forecast future resource requirements?
15. What is the purpose of a change management process in server administration?

---

## Intermediate Concepts

1. How do you configure Apache or Nginx for high availability using a load balancer with session persistence?
2. How do you set up MySQL or PostgreSQL replication for read scaling and high availability?
3. How do you configure a two-node Pacemaker/Corosync cluster with a shared storage resource?
4. How do you implement server patching with zero downtime using rolling updates in a clustered environment?
5. How do you configure a centralized monitoring system using Nagios, Zabbix, or Prometheus?
6. How do you implement log aggregation from multiple servers to a central logging platform?
7. How do you configure a backup server to collect and manage backups from multiple production servers?
8. How do you implement SSL/TLS termination at the load balancer level?
9. How do you configure a file server with NFS and Samba for mixed Linux and Windows client environments?
10. How do you implement disk quota management on a multi-user file server?
11. How do you configure automated security patching with testing and rollback capabilities?
12. How do you implement server configuration drift detection and remediation?

---

## Advanced Concepts

1. How do you design a highly available three-tier web application architecture on Linux?
2. How do you implement database clustering with Galera Cluster for MySQL/MariaDB?
3. How do you configure GlusterFS or Ceph for distributed storage in a high availability environment?
4. How do you implement a complete observability stack with metrics, logs, and traces for a Linux server fleet?
5. How do you design and implement a zero-downtime deployment strategy for a stateful application?
6. How do you implement server immutability using golden images and automated provisioning?
7. How do you configure Linux kernel parameters for optimal database server performance?
8. How do you implement a multi-site disaster recovery architecture with automated failover?

---

## Scenario-Based Questions

1. A production web server cluster is experiencing intermittent failures where some requests succeed and others fail. How do you identify which backend server is causing the failures?
2. A database server's disk is at 95% capacity and the database is still growing. How do you resolve the immediate crisis and implement a long-term storage management strategy?
3. A security audit has identified that several production servers have not been patched in 6 months. How do you plan and execute a catch-up patching program with minimal risk?
4. A high availability cluster is in a split-brain state where both nodes believe they are the primary. How do you safely resolve this without data corruption?
5. A production server needs to be decommissioned, but it has dependencies that are not fully documented. How do you safely identify all dependencies and plan the decommission?

---

## Troubleshooting Questions

1. A web application is returning errors for some users but not others, and the pattern correlates with which load balancer backend they are hitting. How do you diagnose the inconsistency?
2. A database server is experiencing slow query performance that started after a routine maintenance window. How do you identify what changed and restore performance?
3. A high availability cluster failover is taking longer than the configured timeout, causing application downtime. How do you diagnose and optimize the failover time?
4. A file server is experiencing NFS stale file handle errors on multiple clients after a server restart. How do you resolve this without requiring all clients to remount?
5. After a server migration, an application is experiencing intermittent connection failures to the database. How do you diagnose whether the issue is network, DNS, or application configuration?

---

## Security Questions

1. How do you implement a comprehensive server hardening baseline that covers OS, network, and application layers?
2. How do you manage and rotate service account credentials across a large server fleet without causing application downtime?
3. How do you implement privileged access management (PAM) for server administration to ensure all privileged actions are audited and authorized?

---

## Monitoring & Performance Questions

1. How do you implement capacity planning for a server fleet by collecting and analyzing historical resource utilization trends?
2. How do you configure alerting thresholds that minimize false positives while ensuring real issues are detected promptly?
3. How do you perform a performance baseline comparison before and after a major server configuration change?

---

## Automation Questions

1. How do you implement automated server provisioning using a combination of Kickstart, Ansible, and configuration management?
2. How do you automate compliance checking and remediation across a server fleet to maintain a consistent security baseline?

---

## Real-Time Production Issues

1. A production web server is under a DDoS attack causing service degradation. How do you implement immediate mitigations while maintaining service for legitimate users?
2. A primary database server has failed and the automatic failover to the replica has not occurred. How do you manually promote the replica and restore service?
3. A server patching operation has caused an unexpected application failure in production. How do you execute an emergency rollback and communicate with stakeholders?
4. Multiple servers in a data center are failing simultaneously due to a storage network issue. How do you triage, prioritize recovery, and communicate the incident?
5. A server that hosts multiple critical applications needs emergency maintenance but cannot be taken offline during business hours. How do you plan and execute the maintenance with zero downtime?
