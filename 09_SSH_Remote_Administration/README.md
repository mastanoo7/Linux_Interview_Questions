# SSH & Remote Administration Interview Questions

---

## Core Concepts

1. What is the difference between SSH protocol version 1 and version 2, and why is SSHv1 deprecated?
2. What is the purpose of the `/etc/ssh/sshd_config` file, and what are the most critical security parameters to configure?
3. What is the difference between password authentication and public key authentication in SSH?
4. What files are involved in SSH key-based authentication, and where are they stored on the client and server?
5. What is the difference between `~/.ssh/authorized_keys` and `~/.ssh/known_hosts`?
6. What is the purpose of the SSH host key, and what happens when it changes?
7. What is the difference between `ssh-keygen -t rsa`, `-t ed25519`, and `-t ecdsa` key types?
8. What is the purpose of an SSH passphrase, and how does `ssh-agent` help manage it?
9. What is the difference between `scp` and `sftp` for secure file transfer?
10. What is the purpose of `rsync` over SSH, and what advantages does it have over `scp`?
11. What is SSH port forwarding, and what is the difference between local, remote, and dynamic forwarding?
12. What is the purpose of the `~/.ssh/config` file, and what options can be configured per host?
13. What is the difference between `AllowUsers`, `AllowGroups`, `DenyUsers`, and `DenyGroups` in `sshd_config`?
14. What is the purpose of `MaxAuthTries` and `LoginGraceTime` in SSH configuration?
15. What is the difference between `StrictHostKeyChecking yes`, `no`, and `accept-new`?

---

## Intermediate Concepts

1. How do you configure SSH key-based authentication for a user and disable password authentication system-wide?
2. How do you use `ssh-copy-id` to deploy a public key to a remote server?
3. How do you configure SSH to use a non-standard port and update the firewall accordingly?
4. How do you use SSH local port forwarding to access a remote database that is not directly accessible?
5. How do you configure SSH jump hosts (ProxyJump) to access servers in a private network through a bastion host?
6. How do you use `rsync` to perform an incremental backup over SSH with bandwidth limiting?
7. How do you configure SSH multiplexing (ControlMaster) to reuse existing connections and speed up multiple SSH sessions?
8. How do you configure SFTP-only access for a user with a chroot jail?
9. How do you use `ssh-keyscan` to collect host keys from multiple servers for the `known_hosts` file?
10. How do you configure SSH certificate-based authentication using an SSH Certificate Authority (CA)?
11. How do you use `sshfs` to mount a remote filesystem over SSH?
12. How do you configure `Match` blocks in `sshd_config` to apply different settings for specific users or IP addresses?

---

## Advanced Concepts

1. How do you implement SSH certificate-based authentication at scale to eliminate the need to manage individual authorized_keys files?
2. How does SSH key exchange work during the initial connection handshake?
3. How do you configure SSH with hardware security keys (FIDO2/U2F) for two-factor authentication?
4. How do you audit and rotate SSH host keys across a large fleet of servers?
5. How do you configure SSH to use only specific ciphers, MACs, and key exchange algorithms for compliance?
6. How do you implement SSH access control using PAM to enforce time-based or IP-based restrictions?
7. How do you use `ForceCommand` in `sshd_config` to restrict what commands a user can run via SSH?
8. How do you configure SSH ProxyCommand for complex multi-hop tunneling scenarios?

---

## Scenario-Based Questions

1. You are locked out of a remote server because SSH key authentication is failing and password authentication is disabled. How do you regain access?
2. A developer needs temporary SSH access to a production server for an emergency fix. How do you grant and then revoke access securely?
3. You need to securely transfer a 100GB database backup from one data center to another over a slow WAN link. How do you optimize the transfer?
4. A bastion host is the only entry point to a private network containing 50 servers. How do you configure SSH to allow efficient access to all internal servers through the bastion?
5. SSH connections to a server are being accepted but immediately dropped after authentication. How do you diagnose and resolve this?

---

## Troubleshooting Questions

1. SSH connection attempts are timing out before reaching the login prompt. How do you diagnose whether the issue is network, firewall, or SSH daemon related?
2. SSH key authentication is failing with "Permission denied (publickey)" even though the key appears to be correctly configured. What are all the possible causes?
3. After changing `sshd_config`, the SSH daemon fails to restart. How do you diagnose the configuration error without losing remote access?
4. SSH connections are being established but are very slow to authenticate. What are the common causes of slow SSH authentication?
5. `rsync` over SSH is failing with a "broken pipe" error on large file transfers. How do you diagnose and resolve this?

---

## Security Questions

1. How do you harden an SSH server configuration to meet CIS benchmark requirements for a production environment?
2. How do you detect and respond to SSH brute-force attacks on a production server?
3. How do you audit all active SSH sessions, authorized keys, and recent login activity on a compromised server?

---

## Monitoring & Performance Questions

1. How do you monitor SSH login attempts and failures in real time using system logs?
2. How do you measure SSH connection establishment time and identify performance bottlenecks in the authentication process?
3. How do you use `ssh -v` output to diagnose connection and authentication issues?

---

## Automation Questions

1. How do you write a script to deploy SSH public keys to multiple servers simultaneously?
2. How do you automate SSH host key verification and `known_hosts` management across a large server fleet?

---

## Real-Time Production Issues

1. After a security incident, you need to immediately revoke SSH access for a specific user across 100 servers. How do you do this efficiently?
2. An automated deployment script is failing because SSH host key verification is failing on a recently rebuilt server. How do you resolve this without disabling host key checking globally?
3. SSH connections to a production server are hanging and not completing. Other network services on the same server are working. How do you diagnose the SSH-specific issue?
4. A server's SSH daemon is consuming 100% CPU due to a large number of connection attempts. How do you mitigate this while maintaining legitimate access?
5. After a server migration, all SSH keys for service accounts are invalid because the server's host key changed. How do you update the `known_hosts` files across all dependent systems?
