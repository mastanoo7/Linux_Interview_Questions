# Linux Network Administrator Interview Questions

---

## Core Concepts

1. What is the difference between a Layer 2 switch and a Layer 3 switch?
2. What is a VLAN, and how does it provide network segmentation without physical separation?
3. What is the difference between 802.1Q VLAN tagging and native VLANs?
4. What is the difference between network bonding and network teaming in Linux?
5. What are the available bonding modes in Linux, and what are the use cases for mode 1 (active-backup) vs mode 4 (LACP)?
6. What is the difference between a static route and a dynamic routing protocol?
7. What is BGP, and in what scenarios would a Linux server participate in BGP routing?
8. What is the purpose of OSPF, and how does it differ from BGP?
9. What is the difference between NAT (Network Address Translation) and PAT (Port Address Translation)?
10. What is the purpose of a VPN, and what is the difference between site-to-site and client-to-site VPN?
11. What is the difference between OpenVPN and WireGuard as VPN solutions?
12. What is load balancing, and what is the difference between Layer 4 and Layer 7 load balancing?
13. What is the difference between active-active and active-passive high availability configurations?
14. What is the purpose of VRRP (Virtual Router Redundancy Protocol), and how does `keepalived` implement it?
15. What is the difference between a forward proxy and a reverse proxy in network architecture?

---

## Intermediate Concepts

1. How do you configure a VLAN interface on a Linux server and assign it an IP address?
2. How do you configure network bonding in mode 4 (LACP) using `nmcli` on RHEL 8?
3. How do you configure Linux as a router with IP forwarding and NAT masquerading?
4. How do you configure static routes for multiple networks using `ip route` and make them persistent?
5. How do you configure `keepalived` for VRRP-based virtual IP failover between two Linux servers?
6. How do you configure HAProxy for Layer 7 HTTP load balancing with health checks?
7. How do you configure WireGuard VPN between two Linux servers?
8. How do you configure a Linux server as a DNS forwarder with split-horizon DNS?
9. How do you configure DHCP relay agent (`dhcrelay`) to forward DHCP requests across subnets?
10. How do you use `tc` (traffic control) to implement QoS and bandwidth shaping on a Linux interface?
11. How do you configure `iptables` or `nftables` for stateful NAT and port forwarding?
12. How do you configure network interface teaming with the `activebackup` runner for failover?

---

## Advanced Concepts

1. How do you configure BGP peering on a Linux server using FRRouting (FRR)?
2. How do you implement ECMP (Equal-Cost Multi-Path) routing on Linux for traffic distribution?
3. How do you design a highly available network architecture using bonding, VRRP, and redundant switches?
4. How do you configure Linux as a full-featured router with OSPF using FRRouting?
5. How do you implement network traffic shaping and policing using `tc` with HTB (Hierarchical Token Bucket)?
6. How do you configure SR-IOV (Single Root I/O Virtualization) for high-performance network virtualization?
7. How do you implement DPDK (Data Plane Development Kit) on Linux for high-throughput packet processing?
8. How do you configure Linux with multiple routing tables and policy-based routing for complex multi-homed scenarios?

---

## Scenario-Based Questions

1. A Linux server with two network interfaces needs to route traffic from an internal network to the internet while keeping the management interface separate. How do you configure this with policy-based routing?
2. A bonded network interface has lost one of its member links. How do you verify the bond is still functioning, identify the failed link, and restore it?
3. A VRRP cluster is experiencing split-brain where both nodes believe they are the master. How do you diagnose and resolve this?
4. Network traffic between two data centers is experiencing high latency and packet loss. How do you use Linux networking tools to identify where in the path the issue occurs?
5. A load balancer needs to be configured to distribute traffic across backend servers while ensuring session persistence for a stateful application. How do you implement this?

---

## Troubleshooting Questions

1. A VLAN interface is configured but traffic is not passing. How do you verify the VLAN configuration end-to-end from the Linux server to the switch?
2. Network bonding is configured but failover is not occurring when a link goes down. How do you diagnose the bonding configuration?
3. A Linux router is dropping packets between two subnets even though routes are configured correctly. How do you diagnose whether the issue is routing, firewall, or forwarding?
4. DHCP relay is configured but clients on a remote subnet are not receiving IP addresses. How do you trace the DHCP request path to identify the failure point?
5. A VPN tunnel is established but traffic is not flowing through it. How do you diagnose the routing and firewall configuration?

---

## Security Questions

1. How do you implement network segmentation using VLANs and firewall rules to isolate sensitive systems?
2. How do you configure `iptables` or `nftables` to protect a Linux router from common network attacks including SYN floods and ICMP floods?
3. How do you implement network-level access control to restrict which hosts can communicate with critical infrastructure servers?

---

## Monitoring & Performance Questions

1. How do you monitor network interface utilization, errors, and drops across multiple interfaces in real time?
2. How do you use `tcpdump` and `wireshark` to analyze network traffic patterns and identify anomalies?
3. How do you measure and baseline network performance between sites to detect degradation over time?

---

## Automation Questions

1. How do you automate network configuration deployment across multiple Linux servers using Ansible network modules?
2. How do you write a script to monitor network interface health and automatically trigger failover when a link fails?

---

## Real-Time Production Issues

1. A network change has caused asymmetric routing, where traffic goes out one path but returns on a different path, causing connection failures. How do you diagnose and fix this?
2. A Linux-based firewall is dropping legitimate traffic after a rule update. How do you quickly identify the blocking rule and restore service while maintaining security?
3. A bonded interface is showing degraded performance after one member link failed and was replaced. How do you verify the bond is operating correctly and at full capacity?
4. The VRRP master has failed but the backup is not taking over the virtual IP. How do you diagnose the failover failure and restore service?
5. Network throughput on a production server has dropped to 10% of normal. Interface statistics show no errors. How do you diagnose whether the issue is hardware, driver, kernel, or application?
