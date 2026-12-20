![Network Security — project cover](assets/cover.jpg)

# FortiGate Network Security Labs

I configured a FortiGate VM to control access to a private Ubuntu server. I tested inbound SSH and HTTP from Kali, inspected outbound HTTPS traffic and checked FortiGate logs to see how the firewall handled each request. I also connected FortiGate to Active Directory and designed a site-to-site IPsec VPN.

**[Start with Firewall Policies and NAT](FortiGate/03-firewall-policies-and-nat/README.md)** to follow a connection through the firewall, or [browse all eight labs](FortiGate/README.md).

## Lab topology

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

## What I tested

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
