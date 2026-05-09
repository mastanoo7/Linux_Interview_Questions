# 🌐 Linux Networking Checklist

> A comprehensive checklist for configuring, verifying, and troubleshooting Linux networking in production environments.

---

## 🔌 Network Interface Configuration

### Initial Interface Verification
- [ ] List all interfaces: `ip link show`
- [ ] Check interface state (UP/DOWN): `ip link show <interface>`
- [ ] Check IP addresses assigned: `ip addr show`
- [ ] Check interface statistics: `ip -s link show <interface>`
- [ ] Check NIC hardware details: `ethtool <interface>`
- [ ] Verify speed and duplex: `ethtool <interface> | grep -E "Speed|Duplex"`
- [ ] Check driver and firmware: `ethtool -i <interface>`
- [ ] Check NIC offload features: `ethtool -k <interface>`

### Static IP Configuration (nmcli)
- [ ] List connection profiles: `nmcli connection show`
- [ ] Set static IP: `nmcli con mod <name> ipv4.addresses <IP/prefix>`
- [ ] Set gateway: `nmcli con mod <name> ipv4.gateway <gateway>`
- [ ] Set DNS: `nmcli con mod <name> ipv4.dns "<dns1> <dns2>"`
- [ ] Set manual method: `nmcli con mod <name> ipv4.method manual`
- [ ] Activate connection: `nmcli con up <name>`
- [ ] Verify configuration: `nmcli con show <name>`

### DHCP Configuration
- [ ] Set DHCP method: `nmcli con mod <name> ipv4.method auto`
- [ ] Renew DHCP lease: `nmcli con down <name> && nmcli con up <name>`
- [ ] Check DHCP lease: `cat /var/lib/NetworkManager/dhclient-<interface>.conf`
- [ ] Check DHCP client logs: `journalctl -u NetworkManager | grep DHCP`

---

## 🗺️ Routing Configuration

- [ ] View routing table: `ip route show`
- [ ] Check default route: `ip route show default`
- [ ] Add static route: `ip route add <network> via <gateway> dev <interface>`
- [ ] Add persistent static route: `nmcli con mod <name> +ipv4.routes "<network> <gateway>"`
- [ ] Delete route: `ip route del <network>`
- [ ] Test route to destination: `ip route get <destination>`
- [ ] Enable IP forwarding: `sysctl -w net.ipv4.ip_forward=1`
- [ ] Make IP forwarding persistent: `echo "net.ipv4.ip_forward=1" >> /etc/sysctl.d/99-forwarding.conf`
- [ ] Verify routing with traceroute: `traceroute <destination>`
- [ ] Check policy routing tables: `ip rule show`

---

## 🔍 DNS Configuration

- [ ] Check current DNS servers: `cat /etc/resolv.conf`
- [ ] Check DNS search domains: `grep search /etc/resolv.conf`
- [ ] Test DNS resolution: `dig <hostname>`
- [ ] Test specific DNS server: `dig @<dns-server> <hostname>`
- [ ] Test reverse DNS: `dig -x <IP>`
- [ ] Check nsswitch.conf order: `grep hosts /etc/nsswitch.conf`
- [ ] Check `/etc/hosts` for overrides
- [ ] Verify DNS with nslookup: `nslookup <hostname>`
- [ ] Trace full DNS resolution: `dig +trace <hostname>`
- [ ] Check DNSSEC validation: `dig +dnssec <hostname>`

---

## 🔒 Firewall Configuration (firewalld)

- [ ] Check firewalld status: `systemctl status firewalld`
- [ ] Check active zone: `firewall-cmd --get-active-zones`
- [ ] List all rules in zone: `firewall-cmd --list-all`
- [ ] List all zones: `firewall-cmd --list-all-zones`
- [ ] Add service (temporary): `firewall-cmd --add-service=<service>`
- [ ] Add service (permanent): `firewall-cmd --permanent --add-service=<service>`
- [ ] Add port (permanent): `firewall-cmd --permanent --add-port=<port>/<protocol>`
- [ ] Remove service: `firewall-cmd --permanent --remove-service=<service>`
- [ ] Reload firewall: `firewall-cmd --reload`
- [ ] Add rich rule: `firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="<IP>" accept'`
- [ ] Configure masquerading: `firewall-cmd --permanent --add-masquerade`
- [ ] Add port forwarding: `firewall-cmd --permanent --add-forward-port=port=<port>:proto=tcp:toport=<port>`

---

## 🔗 Network Bonding & Teaming

### Bonding Configuration
- [ ] Create bond interface: `nmcli con add type bond con-name bond0 ifname bond0 bond.options "mode=active-backup"`
- [ ] Add slave interfaces: `nmcli con add type ethernet slave-type bond con-name bond0-slave1 ifname <eth> master bond0`
- [ ] Verify bond status: `cat /proc/net/bonding/bond0`
- [ ] Check active slave: `cat /proc/net/bonding/bond0 | grep "Active Slave"`
- [ ] Test failover: disconnect one interface and verify traffic continues

### Teaming Configuration
- [ ] Create team interface: `nmcli con add type team con-name team0 ifname team0 config '{"runner":{"name":"activebackup"}}'`
- [ ] Add team ports: `nmcli con add type ethernet slave-type team con-name team0-port1 ifname <eth> master team0`
- [ ] Check team status: `teamdctl team0 state`

---

## 🏷️ VLAN Configuration

- [ ] Create VLAN interface: `nmcli con add type vlan con-name vlan10 ifname vlan10 dev <parent> id 10`
- [ ] Assign IP to VLAN: `nmcli con mod vlan10 ipv4.addresses <IP/prefix> ipv4.method manual`
- [ ] Activate VLAN: `nmcli con up vlan10`
- [ ] Verify VLAN interface: `ip link show vlan10`
- [ ] Check VLAN tagging: `tcpdump -i <parent> -e vlan`
- [ ] Verify switch port is configured as trunk

---

## 📡 Network Connectivity Testing

- [ ] Test basic connectivity: `ping -c 4 <destination>`
- [ ] Test specific port: `nc -zv <host> <port>`
- [ ] Test HTTP connectivity: `curl -I http://<host>`
- [ ] Test HTTPS connectivity: `curl -Iv https://<host>`
- [ ] Measure bandwidth: `iperf3 -c <server>`
- [ ] Check open ports locally: `ss -tulnp`
- [ ] Scan remote ports: `nmap -p <ports> <host>`
- [ ] Capture traffic: `tcpdump -i <interface> -n host <IP>`
- [ ] Check ARP table: `ip neigh show`
- [ ] Flush ARP cache: `ip neigh flush all`

---

## 📊 Network Monitoring

- [ ] Monitor interface traffic: `iftop -i <interface>`
- [ ] Monitor per-process bandwidth: `nethogs <interface>`
- [ ] Check interface errors in real time: `watch -n 1 'ip -s link show <interface>'`
- [ ] Monitor connections: `watch -n 1 'ss -tnp'`
- [ ] Check socket statistics: `ss -s`
- [ ] Monitor DNS queries: `tcpdump -i <interface> port 53`
- [ ] Check network latency over time: `mtr <destination>`
- [ ] Monitor NIC interrupt distribution: `cat /proc/interrupts | grep <interface>`

---

## 🔧 Network Troubleshooting Steps

### Connectivity Failure
1. [ ] Verify interface is UP: `ip link show`
2. [ ] Verify IP is assigned: `ip addr show`
3. [ ] Ping default gateway: `ping -c 4 <gateway>`
4. [ ] Ping external IP (bypass DNS): `ping -c 4 8.8.8.8`
5. [ ] Test DNS resolution: `dig google.com`
6. [ ] Check firewall rules: `firewall-cmd --list-all`
7. [ ] Check routing table: `ip route show`
8. [ ] Capture traffic to verify packets are leaving: `tcpdump -i <interface> -n`

### Slow Network Performance
1. [ ] Check for errors and drops: `ip -s link show`
2. [ ] Check duplex mismatch: `ethtool <interface>`
3. [ ] Check for packet loss: `ping -c 100 <destination> | tail -5`
4. [ ] Check CPU usage for network processing: `mpstat -I ALL 1`
5. [ ] Check interrupt coalescing: `ethtool -c <interface>`
6. [ ] Check ring buffer sizes: `ethtool -g <interface>`
7. [ ] Check TCP retransmissions: `ss -ti | grep retrans`

---

*Verify each item after configuration changes and document all modifications made to network settings.*
