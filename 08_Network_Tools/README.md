# Network Tools Interview Questions

---

## Core Concepts

1. What is the difference between `ping` and `ping6`, and what ICMP message types do they use?
2. What information does `traceroute` provide, and how does it use TTL values to map network hops?
3. What is the difference between `traceroute` and `tracepath`?
4. What is the difference between `netstat` and `ss`, and why is `ss` preferred on modern Linux systems?
5. What does `ss -tulnp` display, and what does each flag mean?
6. What is the difference between `ip addr`, `ip link`, and `ip route` subcommands?
7. What is the purpose of `tcpdump`, and how does it capture network packets?
8. What is the difference between `nmap` host discovery and port scanning modes?
9. What is the difference between `dig` and `nslookup` for DNS queries?
10. What is the purpose of `curl` vs `wget`, and when would you use one over the other?
11. What does `nmcli device status` display, and how does it differ from `nmcli connection show`?
12. What is the purpose of `arp -n`, and what does the ARP cache contain?
13. What is the difference between `host` and `dig` for DNS resolution?
14. What does `mtr` provide that `traceroute` alone does not?
15. What is the purpose of `ethtool`, and what NIC parameters can it display and modify?

---

## Intermediate Concepts

1. How do you use `tcpdump` to capture traffic on a specific interface, port, and host simultaneously?
2. How do you use `tcpdump` to write a packet capture to a file and analyze it later with Wireshark?
3. How do you use `nmap` to perform a SYN scan versus a full TCP connect scan, and what is the difference?
4. How do you use `ss` to display all established TCP connections with process information?
5. How do you use `dig` to query a specific DNS server and request a full zone transfer?
6. How do you use `curl` to test an HTTPS endpoint, follow redirects, and display response headers?
7. How do you use `ip route` to add a persistent static route and verify it is working?
8. How do you use `nmcli` to configure a static IP, gateway, and DNS on a connection profile?
9. How do you use `wget` to mirror a website or download files recursively?
10. How do you use `netcat` (`nc`) to test TCP/UDP port connectivity between two servers?
11. How do you use `iperf3` to measure network bandwidth between two Linux servers?
12. How do you use `nmap` to detect the OS and service versions running on a remote host?

---

## Advanced Concepts

1. How do you use `tcpdump` with BPF (Berkeley Packet Filter) expressions to capture only specific traffic patterns?
2. How do you use `ip` command to configure policy-based routing with multiple routing tables?
3. How do you use `nmap` scripting engine (NSE) to perform vulnerability scanning?
4. How do you use `ss` to monitor socket buffer sizes and identify TCP window scaling issues?
5. How do you use `ethtool -k` and `ethtool -K` to manage NIC offload features?
6. How do you use `tc` (traffic control) to simulate network latency and packet loss for testing?
7. How do you use `curl` with client certificates for mutual TLS authentication testing?
8. How do you use `dig +trace` to trace the full DNS resolution path from root servers?

---

## Scenario-Based Questions

1. An application is failing to connect to a remote service. How do you use a combination of `ss`, `tcpdump`, and `curl` to diagnose whether the issue is DNS, connectivity, or application-level?
2. You suspect a server is being port-scanned from an external IP. How do you use `tcpdump` and `ss` to confirm and identify the scanning activity?
3. A web service is responding slowly. How do you use `curl` with timing options to identify which phase of the HTTP request is causing the delay?
4. DNS resolution for a specific domain is returning incorrect results on one server. How do you use `dig` to trace the resolution path and identify where the incorrect answer is coming from?
5. A network change was made and you need to verify that traffic between two servers is now taking the expected path. Which tools do you use and how?

---

## Troubleshooting Questions

1. `ping` to a remote host succeeds but `curl` to the same host on port 443 fails. How do you diagnose the issue using network tools?
2. `traceroute` shows asterisks (`* * *`) at a specific hop. What does this indicate, and how do you determine if it represents a real network problem?
3. `dig` returns an answer but the application cannot resolve the same hostname. How do you diagnose the discrepancy?
4. `ss` shows a large number of connections in `TIME_WAIT` state. What does this indicate, and how do you investigate if it is causing a problem?
5. `nmap` shows a port as "filtered" instead of "open" or "closed." What does this mean, and what could be causing it?

---

## Security Questions

1. How do you use `nmap` responsibly in a production environment to audit open ports without causing service disruption?
2. How do you use `tcpdump` to capture and analyze traffic for signs of unencrypted credential transmission?
3. How do you use `ss` and `netstat` to identify unexpected listening services that may indicate a compromise?

---

## Monitoring & Performance Questions

1. How do you use `iftop` or `nethogs` to identify which process or connection is consuming the most bandwidth in real time?
2. How do you use `ip -s link` to monitor interface-level packet statistics and identify error trends?
3. How do you use `curl` with the `--write-out` option to measure HTTP response time components in a monitoring script?

---

## Automation Questions

1. How do you write a script using `curl` and `dig` to continuously monitor DNS resolution and HTTP availability of a service and alert on failures?
2. How do you automate port connectivity checks across multiple servers using `nc` or `nmap` in a shell script?

---

## Real-Time Production Issues

1. A production server suddenly stops responding to HTTP requests. Using only command-line tools, how do you determine if the issue is network connectivity, DNS, or the application itself?
2. After a firewall rule change, several services become unreachable. How do you use `tcpdump` and `nmap` to identify which traffic is being blocked?
3. A server is experiencing intermittent connection resets. How do you use `tcpdump` to capture and analyze the TCP RST packets to identify the source?
4. Network latency to a critical database server has increased significantly. How do you use `mtr` and `ping` to determine if the issue is on the local network or upstream?
5. An application is making DNS queries that are failing intermittently. How do you use `tcpdump` to capture DNS traffic and identify the pattern of failures?
