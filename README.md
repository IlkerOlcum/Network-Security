# Network Security

[Browse all 8 FortiGate labs and screenshots](FortiGate/README.md)

## FortiGate on AWS

I built this lab in AWS Frankfurt to see how a firewall handles traffic in both directions. I wanted to reach a private Ubuntu server from an external Kali Linux client, inspect outbound HTTPS traffic and verify each decision in FortiGate logs.

### How I built the lab

1. **AWS network.** I configured separate WAN and LAN subnets in a VPC. I created security groups for each side and restricted SSH and HTTPS management access to a single source address.
2. **Firewall.** I deployed a Fortinet FortiGate VM on EC2, attached two network interfaces and configured FortiOS 8.0.3 in NAT mode. I assigned port1 to the WAN and port2 to the LAN.
3. **Private hosts.** I deployed Ubuntu and a Windows domain controller without public IPv4 addresses. I associated the LAN subnet with a route table whose default route points to the FortiGate LAN interface.
4. **Traffic policies.** I enabled source NAT for outbound traffic. For inbound connections from my test client, I created separate virtual IPs and firewall policies for SSH and HTTP.

### Lab topology

```mermaid
flowchart TD
    K["External Kali Linux client"] -->|"SSH 2222 · HTTP 8080"| E["AWS public endpoint"]
    subgraph A["Site A · AWS Frankfurt"]
      E --> W["WAN · port1 · /20 subnet"]
      W --> F["FortiGate VM · FortiOS 8.0.3"]
      F --> L["LAN · port2 · /24 subnet"]
      L -->|"SSH 22 · HTTP 8080"| U["Private Ubuntu server"]
      L -->|"LDAP STARTTLS · TCP 389"| D["Windows Server · DC01"]
      U -->|"Outbound traffic"| R["LAN route table"]
      R -->|"Default route to LAN interface"| F
    end
    F -->|"Source NAT via port1"| I["Internet"]
    F -.->|"IPsec design only"| B["Site B VPC · /16"]
```

The dotted line shows the proposed VPN. I created the Site B VPC and reviewed the IKEv2 configuration in the wizard. I stopped before deploying a second gateway or testing tunnel traffic.

### What I tested

| Test | What I observed |
|---|---|
| LAN and internet connectivity | FortiGate received three replies from Ubuntu with no packet loss. From Ubuntu, I verified external connectivity and DNS resolution, then matched ICMP and NTP sessions to policy 1. |
| Inbound access | I signed in to Ubuntu over SSH through TCP 2222 and retrieved my test page over TCP 8080. The Ubuntu instance had no public IP. |
| Antivirus and SSL inspection | My first request failed certificate verification. A separate request ended in a reset. I checked the antivirus log and confirmed that FortiGate blocked the EICAR test file over HTTPS. |
| Web filtering | I configured Facebook to Block and Wikipedia to Monitor. The event log showed Blocked and Passthrough respectively. |
| Intrusion prevention | I tested a custom HTTP signature with a harmless marker. FortiGate logged a critical event for `LAB.HTTP.Test` with the action `dropped`. I could not verify a separate match for the built-in SQL signature. |
| Active Directory | I verified domain membership, tested LDAP over STARTTLS and browsed directory users from FortiGate. |


## Course labs

- [Lesson 02: Logging and Monitoring](FortiGate/02-logging-and-monitoring/README.md)
- [Lesson 03: Firewall Policies and NAT](FortiGate/03-firewall-policies-and-nat/README.md)
- [Lesson 04: Routing](FortiGate/04-routing/README.md)
- [Lesson 06: Fortinet Single Sign-On](FortiGate/06-fortinet-single-sign-on/README.md)
- [Lesson 08: Antivirus](FortiGate/08-antivirus/README.md)
- [Lesson 09: Web Filtering](FortiGate/09-web-filtering/README.md)
- [Lesson 10: Intrusion Prevention and Application Control](FortiGate/10-intrusion-prevention-and-application-control/README.md)
- [Lesson 11: IPsec VPN](FortiGate/11-ipsec-vpn/README.md)
