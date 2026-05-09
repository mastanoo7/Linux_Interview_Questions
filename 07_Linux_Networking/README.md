# Linux Networking Interview Questions

---

## Core Concepts

1. What are the seven layers of the OSI model, and what is the function of each layer?
2. What is the difference between the OSI model and the TCP/IP model?
3. What is the difference between TCP and UDP, and when would you choose one over the other?
4. What is the difference between IPv4 and IPv6, and what are the key advantages of IPv6?
5. What is CIDR notation, and how do you calculate the number of usable hosts in a `/26` subnet?
6. What is the difference between a public IP address and a private IP address?
7. What are the private IP address ranges defined by RFC 1918?
8. What is the purpose of ARP (Address Resolution Protocol), and how does it work?
9. What is the difference between a hub, a switch, and a router?
10. What is the difference between a static route and a dynamic route?
11. What is the default gateway, and what happens when a packet's destination is not in the local subnet?
12. What is DNS, and what is the difference between an A record, CNAME record, MX record, and PTR record?
13. What is DHCP, and what is the DORA process?
14. What is the difference between `NetworkManager` and `network-scripts` for network configuration?
15. What is the purpose of the `/etc/hosts` file, and how does it interact with DNS resolution?
16. What is the difference between `ifconfig` and `ip addr` commands?
17. What is the purpose of the `/etc/resolv.conf` file, and what are its key directives?
18. What is the difference between half-duplex and full-duplex network communication?

---

## Intermediate Concepts

1. How do you configure a static IP address on RHEL 8/9 using `nmcli`?
2. How do you add a static route that persists across reboots on a Linux system?
3. How do you configure DNS search domains and multiple nameservers in `/etc/resolv.conf`?
4. How do you configure network interface bonding, and what bonding modes are available?
5. How do you configure network interface teaming using `nmcli` on RHEL 8?
6. How do you configure a VLAN interface on top of a physical network interface?
7. How do you configure IPv6 addressing on a Linux network interface?
8. How does the Linux routing table work, and how do you add, delete, and view routes?
9. How do you configure a Linux server as a network router with IP forwarding?
10. How do you use `nmcli` to create, modify, and activate network connection profiles?
11. How do you configure MTU size on a network interface, and why might you need to change it?
12. How do you configure network interface speed and duplex settings using `ethtool`?

---

## Advanced Concepts

1. How does the Linux netfilter framework work, and how do `iptables` and `nftables` interact with it?
2. How does policy-based routing work in Linux, and how do you configure multiple routing tables?
3. What is the difference between network namespaces and how are they used in container networking?
4. How does the Linux bridge work, and how is it used in KVM virtualization networking?
5. How do you configure ECMP (Equal-Cost Multi-Path) routing on a Linux server?
6. What is the difference between `tc` (traffic control) and `iptables` for network traffic management?
7. How does Linux handle network interrupt processing, and how do you tune `irqbalance` for high-throughput networking?
8. What is XDP (eXpress Data Path), and how does it improve network packet processing performance?

---

## Scenario-Based Questions

1. A server can ping its default gateway but cannot reach external IP addresses. How do you systematically diagnose the routing issue?
2. Two servers on the same subnet cannot communicate with each other, but both can reach the gateway. What are the possible causes and how do you investigate?
3. After a network configuration change, a remote server becomes unreachable via SSH. How do you recover access if you have out-of-band console access?
4. A server's network interface is showing high error counts and packet drops. How do you diagnose whether this is a hardware, driver, or configuration issue?
5. DNS resolution is intermittently failing on a production server. How do you diagnose whether the issue is with the DNS client configuration, the DNS server, or network connectivity?

---

## Troubleshooting Questions

1. A server is not receiving a DHCP lease after a reboot. How do you manually trigger DHCP discovery and diagnose the failure?
2. Network connectivity is working but DNS resolution is failing for external domains only. How do you isolate the problem?
3. A network interface is showing as UP but traffic is not passing. What are the possible causes and diagnostic steps?
4. After configuring a new VLAN interface, traffic is not being tagged correctly. How do you verify and fix the VLAN configuration?
5. A server's network performance has degraded significantly after a kernel update. How do you identify if the issue is driver-related or configuration-related?

---

## Security Questions

1. How do you configure a Linux server to disable IPv6 if it is not required, and what files need to be modified?
2. How do you prevent IP spoofing on a Linux server using reverse path filtering?
3. How do you use `iptables` or `nftables` to implement a basic host-based firewall that allows only SSH and HTTP/HTTPS traffic?

---

## Monitoring & Performance Questions

1. How do you monitor network interface statistics including errors, drops, and bandwidth utilization in real time?
2. How do you use `ethtool -S` to gather NIC-level statistics and identify hardware-level packet drops?
3. How do you measure network latency and bandwidth between two Linux servers using standard tools?

---

## Automation Questions

1. How do you write a script to automatically configure network interfaces from a configuration file during server provisioning?
2. How do you use `nmcli` in a script to detect and alert when a network interface goes down?

---

## Real-Time Production Issues

1. A production server's primary network interface fails during business hours. How do you fail over to a backup interface with minimal downtime?
2. After a data center network reconfiguration, multiple servers lost connectivity. You have console access. How do you diagnose and restore network connectivity?
3. A server is experiencing intermittent packet loss to a specific destination. How do you determine if the issue is on the local server, the network path, or the remote end?
4. A new server is deployed but cannot communicate with other servers on the same VLAN, even though the configuration appears correct. How do you diagnose this?
5. Network throughput on a 10GbE interface is capped at 1Gbps despite correct speed/duplex settings. How do you identify and resolve the bottleneck?
