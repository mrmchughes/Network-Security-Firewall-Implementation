# Network Security & Firewall Implementation

Configured a Linux VM as a secure **network gateway** for an isolated 
internal network, implementing NAT routing, DNS caching, port-restricted 
firewall rules, rate limiting, and traffic logging using iptables. Modeled 
a real-world perimeter security architecture with a Windows client behind 
the gateway.

## Overview

This project simulates an enterprise network boundary where a hardened Linux 
gateway controls all traffic flowing between an internal network and the 
outside world. Security policy is enforced at the packet level — only 
explicitly permitted traffic types are allowed through, everything else is 
dropped and logged.

**Core concepts demonstrated:**
- Dual-interface gateway configuration (NAT + Internal Network)
- Static IP addressing and IP forwarding (Netplan / sysctl)
- Caching DNS server (bind9 → upstream Google DNS)
- NAT and IP masquerading via iptables POSTROUTING
- Port-restricted forwarding (SSH/DNS/HTTPS only)
- HTTPS rate limiting (SYN packet throttling, 10 req/hr)
- Selective ICMP control (outbound Echo Request only)
- Dropped-packet logging with custom prefix to syslog
- Live traffic capture and analysis with tcpdump

## Architecture
```
[ Windows Client ]
  10.0.100.x (static)
  Gateway → 10.0.100.1
       |
       | Internal Network (VirtualBox)
       |
[ Linux Gateway ]
  eth1: 10.0.100.1 (internal, static via Netplan)
  eth0: NAT (DHCP, internet-facing)
  IP forwarding: enabled
  iptables: enforcing
       |
       | NAT / Internet
       |
  [ External Network ]
```

## Environment

- **Gateway OS:** Ubuntu (VirtualBox, dual NIC)
- **Internal Client:** Windows VM (VirtualBox, Internal Network)
- **Tools:** iptables, Netplan, bind9, tcpdump, dig, sysctl, rsyslog

## Implementation

### Part 1 — Network Configuration

Configured the gateway's internal interface with a static IP in the 
`10.0.100.0/24` subnet using Netplan, enabled IP forwarding to allow 
packet routing between interfaces, and set the Windows client to use the 
gateway as its default gateway and DNS server.
```yaml
# /etc/netplan/01-netcfg.yaml (internal interface)
network:
  ethernets:
    enp0s8:
      addresses: [10.0.100.1/24]
      dhcp4: false
  version: 2
```
```bash
sudo sysctl -w net.ipv4.ip_forward=1
sudo netplan apply
```

### Part 2 — DNS Caching Server

Installed bind9 and configured it as a caching resolver forwarding upstream 
queries to Google DNS (8.8.8.8). Validated cache behavior using `dig` — 
successive queries for the same domain showed reduced resolution time 
confirming cache hits.
```bash
# /etc/bind/named.conf.options
forwarders { 8.8.8.8; };
```

### Part 3 — NAT Routing

Established basic routing to give the internal client internet access via 
the gateway, using iptables FORWARD and POSTROUTING chains.
```bash
# Forward internal → NAT
iptables -A FORWARD -i enp0s8 -o enp0s3 -j ACCEPT

# Allow only established/related return traffic
iptables -A FORWARD -i enp0s3 -o enp0s8 \
  -m state --state RELATED,ESTABLISHED -j ACCEPT

# IP masquerading on outbound interface
iptables -t nat -A POSTROUTING -o enp0s3 -j MASQUERADE
```

### Part 4 — Restrictive Firewall

Locked down forwarding to only allow three traffic types from the internal 
network outbound — SSH (10020/tcp), DNS (53/udp), and HTTPS (443/tcp). 
All other outbound traffic is dropped.
```bash
# Allow only permitted ports outbound
iptables -A FORWARD -i enp0s8 -o enp0s3 -p tcp \
  --dport 10020 -j ACCEPT
iptables -A FORWARD -i enp0s8 -o enp0s3 -p udp \
  --dport 53 -j ACCEPT
iptables -A FORWARD -i enp0s8 -o enp0s3 -p tcp \
  --dport 443 -j ACCEPT

# Drop everything else from internal
iptables -A FORWARD -i enp0s8 -o enp0s3 -j DROP
```

### Part 5 — Advanced Firewall Controls

**Dropped packet logging** — All dropped packets are logged to syslog with 
a custom identifying prefix before the DROP rule fires.
```bash
iptables -A FORWARD -i enp0s8 -o enp0s3 \
  -j LOG --log-prefix "hughes.michael lab4 log: "
```

**HTTPS rate limiting** — SYN packets to port 443 limited to 10 per hour 
to mitigate flooding. Non-SYN packets for established connections pass 
through unrestricted.
```bash
iptables -A FORWARD -i enp0s8 -o enp0s3 -p tcp --dport 443 \
  --syn -m limit --limit 10/hour --limit-burst 10 -j ACCEPT
iptables -A FORWARD -i enp0s8 -o enp0s3 -p tcp --dport 443 \
  --syn -j DROP
```

**Selective ICMP** — Outbound Echo Requests allowed (client can ping 
outward), but all other ICMP types including Echo Replies are dropped — 
preventing external hosts from confirming the client's existence.
```bash
iptables -A FORWARD -i enp0s8 -o enp0s3 -p icmp \
  --icmp-type echo-request -j ACCEPT
iptables -A FORWARD -i enp0s8 -o enp0s3 -p icmp -j DROP
```

### Part 6 — Traffic Capture & Validation

Captured and validated all firewall behaviors using tcpdump on the internal 
interface, confirming allowed and denied traffic matched policy.
```bash
sudo tcpdump -i enp0s8 -U -w - | tee hughes.michael_4a_ssh.pcap \
  | tcpdump -r -
```

| Test | Result |
|---|---|
| SSH to port 10020 from client | ✅ Allowed |
| HTTP to port 80 from client | ❌ Dropped + logged |
| HTTPS > 10 SYN/hr | ❌ Rate limited |
| ICMP Echo Request outbound | ✅ Allowed |
| ICMP Echo Reply inbound | ❌ Dropped |

## Files
```
.
├── configs/
│   └── 01-netcfg.yaml          # Netplan static IP config
├── rules/
│   ├── part3-routing.sh        # NAT routing rules
│   ├── part4-firewall.sh       # Restrictive port filtering
│   └── part5-advanced.sh       # Logging, rate limiting, ICMP
└── README.md
```

> Note: pcap and syslog files are excluded from this repo. 
> Screenshots of all deliverables are included in the lab report.

## Course Context

Completed as part of **CY 5010 — Cybersecurity Principles & Practices**  
Northeastern University, Khoury College of Computer Sciences  
MSCY Align Program
