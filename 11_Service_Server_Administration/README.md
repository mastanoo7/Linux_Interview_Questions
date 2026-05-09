# Service & Server Administration Interview Questions

---

## Core Concepts

1. What is the difference between Apache HTTPD and Nginx in terms of architecture and use cases?
2. What is the purpose of the Apache `VirtualHost` directive, and what is the difference between name-based and IP-based virtual hosting?
3. What is the difference between Apache's `prefork`, `worker`, and `event` MPMs (Multi-Processing Modules)?
4. What is the purpose of the Nginx `server` block, and how does it differ from Apache's `VirtualHost`?
5. What is the difference between an FTP active mode and passive mode connection, and which is preferred through firewalls?
6. What is NFS, and what are the key differences between NFSv3 and NFSv4?
7. What is the difference between Samba and NFS for file sharing, and when would you use each?
8. What is the difference between an authoritative DNS server and a recursive DNS server?
9. What is the purpose of BIND's `named.conf`, and what are the key configuration sections?
10. What is the difference between a DHCP lease, reservation, and static assignment?
11. What is the difference between a mail MTA, MDA, and MUA in a mail server architecture?
12. What is the purpose of Postfix's `main.cf` and `master.cf` configuration files?
13. What is the difference between a forward proxy and a reverse proxy?
14. What is the purpose of `httpd -t` and `nginx -t` before restarting web servers?
15. What is the difference between HTTP/1.1, HTTP/2, and HTTP/3 from a server administration perspective?

---

## Intermediate Concepts

1. How do you configure Apache HTTPD to serve multiple websites on the same server using name-based virtual hosting?
2. How do you configure SSL/TLS on Apache using a certificate from Let's Encrypt?
3. How do you configure Nginx as a reverse proxy with load balancing for a backend application?
4. How do you configure NFS exports with specific client access restrictions and mount options?
5. How do you configure Samba to share a directory with specific user authentication?
6. How do you configure a BIND DNS server as a caching-only resolver for internal clients?
7. How do you configure DHCP failover between two DHCP servers for high availability?
8. How do you configure Postfix to relay mail through a smart host (relay server)?
9. How do you configure vsftpd with TLS encryption and chroot jail for FTP users?
10. How do you configure Apache to redirect HTTP traffic to HTTPS?
11. How do you configure Nginx to serve static files efficiently with caching headers?
12. How do you configure a Squid proxy server with access control lists (ACLs)?

---

## Advanced Concepts

1. How do you configure Apache with `mod_security` as a Web Application Firewall (WAF)?
2. How do you implement Nginx with upstream health checks and automatic failover for a high-availability web application?
3. How do you configure BIND with DNSSEC to sign a zone and validate responses?
4. How do you configure Postfix with DKIM, SPF, and DMARC to improve email deliverability and security?
5. How do you configure NFS with Kerberos authentication for secure file sharing in an enterprise environment?
6. How do you tune Apache or Nginx for high-concurrency workloads with thousands of simultaneous connections?
7. How do you configure HAProxy as a TCP/HTTP load balancer with health checks and session persistence?
8. How do you implement a split-horizon DNS configuration with BIND to serve different answers to internal and external clients?

---

## Scenario-Based Questions

1. A web server is returning 502 Bad Gateway errors. How do you diagnose whether the issue is with Nginx, the upstream application, or the network between them?
2. An NFS mount is causing application timeouts on a client server. How do you diagnose whether the issue is on the NFS server, the network, or the client configuration?
3. The DNS server is responding slowly, causing application timeouts across the environment. How do you diagnose and resolve the DNS performance issue?
4. A Samba share is accessible from Windows clients but not from Linux clients. How do you diagnose the authentication and connectivity issue?
5. After a certificate renewal, the web server is still serving the old certificate. How do you verify the new certificate is loaded and force a reload without dropping connections?

---

## Troubleshooting Questions

1. Apache is returning a 403 Forbidden error for a directory that has correct file permissions. What are all the possible causes including SELinux and Apache configuration?
2. Postfix is accepting mail but not delivering it to local mailboxes. How do you trace the mail delivery path and identify where it is failing?
3. An NFS mount hangs and the `df` command on the client becomes unresponsive. How do you recover without rebooting the client?
4. BIND is not resolving external domains but resolves internal zones correctly. How do you diagnose the forwarder or recursion configuration issue?
5. A DHCP server is not issuing leases to new clients. How do you diagnose whether the issue is the DHCP service, network, or client configuration?

---

## Security Questions

1. How do you configure Apache or Nginx to disable weak SSL/TLS protocols and ciphers to meet PCI-DSS compliance?
2. How do you restrict NFS exports to specific client IP addresses and prevent unauthorized mounting?
3. How do you configure Postfix to prevent open relay and implement rate limiting to protect against spam abuse?

---

## Monitoring & Performance Questions

1. How do you analyze Apache or Nginx access logs to identify the top consumers of bandwidth and the most frequent error codes?
2. How do you monitor NFS server performance and identify clients causing excessive load?
3. How do you use `named-checkconf` and `named-checkzone` to validate DNS configuration before applying changes?

---

## Automation Questions

1. How do you automate SSL certificate renewal using Certbot and ensure web server reload without manual intervention?
2. How do you write a script to monitor web server response times and automatically restart the service if it becomes unresponsive?

---

## Real-Time Production Issues

1. A production web server is experiencing a sudden spike in traffic causing high CPU usage. How do you identify the source of the traffic and implement rate limiting without taking the server offline?
2. The primary DNS server has failed, and clients are experiencing resolution failures. How do you fail over to the secondary DNS server and restore service?
3. An NFS server's export directory is full, causing all NFS clients to receive write errors. How do you resolve the space issue without unmounting the share from all clients?
4. A Postfix mail server is being used as an open relay and is sending spam. How do you immediately stop the abuse and implement controls to prevent recurrence?
5. After a Samba upgrade, Windows clients can no longer authenticate to the file server. How do you diagnose the authentication protocol mismatch and restore access?
