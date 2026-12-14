# FortiGate on AWS

I built this lab in AWS Frankfurt to see how a firewall handles traffic in both directions. I wanted to reach a private Ubuntu server from an external Kali Linux client, inspect outbound HTTPS traffic and verify each decision in FortiGate logs.

## How I built the lab

1. **AWS network.** I configured separate WAN and LAN subnets in a VPC. I created security groups for each side and restricted SSH and HTTPS management access to a single source address.
2. **Firewall.** I deployed a Fortinet FortiGate VM on EC2, attached two network interfaces and configured FortiOS 8.0.3 in NAT mode. I assigned port1 to the WAN and port2 to the LAN.
3. **Private hosts.** I deployed Ubuntu and a Windows domain controller without public IPv4 addresses. I associated the LAN subnet with a route table whose default route points to the FortiGate LAN interface.
4. **Traffic policies.** I enabled source NAT for outbound traffic. For inbound connections from my test client, I created separate virtual IPs and firewall policies for SSH and HTTP.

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

## What I found while troubleshooting

I configured different web access rules for IT and HR. When I reviewed the policy list, I noticed that a general LAN permit appeared above both group rules. It could accept traffic before FortiGate evaluated the group conditions. The FSSO connector also showed a down status, so group-based enforcement remains unverified.

## Lab guide

| Lab | Topic | Status |
|---|---|---|
| 01 | [AWS deployment](01-aws-deployment/README.md) | FortiGate VM running |
| 02 | [Interfaces and AWS routing](02-interfaces-and-static-routing/README.md) | LAN default route active |
| 03 | [Firewall policies](03-firewall-policies/README.md) | Inbound and outbound rules documented |
| 04 | [Source NAT (SNAT)](04-source-nat-snat/README.md) | Interface NAT enabled and egress tested |
| 05 | [Virtual IP and destination NAT](05-virtual-ip-and-destination-nat/README.md) | SSH VIP and HTTP path documented |
| 06 | [SSH and HTTP port forwarding](06-ssh-and-http-port-forwarding/README.md) | SSH login and HTTP response verified |
| 07 | [Antivirus and web filtering](07-antivirus-and-web-filtering/README.md) | EICAR blocked and URL actions verified |
| 08 | [Intrusion prevention system](08-intrusion-prevention-system/README.md) | Sensor applied, SQL match unverified |
| 09 | [Custom IPS signatures](09-custom-ips-signatures/README.md) | Critical drop confirmed |
| 10 | [Traffic logs and troubleshooting](10-traffic-logs-and-troubleshooting/README.md) | ICMP, DNS and policy hits checked |
| 11 | [Site-to-site IPsec VPN](11-site-to-site-ipsec/README.md) | Site B VPC created, wizard reviewed |
| 12 | [Active Directory and LDAP](12-active-directory-ldap/README.md) | Domain membership and STARTTLS verified |
| 13 | [FSSO and identity-based policies](13-fsso/README.md) | Groups configured, enforcement unverified |

