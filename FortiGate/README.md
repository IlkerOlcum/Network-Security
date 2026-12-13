# FortiGate on AWS

I used a two-interface firewall to inspect outbound HTTPS, publish private services and test identity-based access. The status column records what each test demonstrated.

```mermaid
flowchart TD
 K[Kali test client] -->|SSH and HTTP| W[FortiGate WAN]
 W -->|VIP and inbound policy| L[FortiGate LAN]
 L --> U[Private Ubuntu server]
 L -->|LDAP STARTTLS| D[Domain controller]
 U -->|Outbound HTTPS| F[Policy 1 and deep inspection]
 F --> A[Antivirus events]
 F --> B[Web filter events]
```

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
