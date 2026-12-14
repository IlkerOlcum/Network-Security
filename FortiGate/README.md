# FortiGate labs

I used FortiOS 8.0.3 in NAT mode with port1 facing the WAN and port2 serving the private LAN. I hosted the lab on AWS. [View the topology and test results](../README.md).

## Course labs

- [Lesson 02: Logging and Monitoring](02-logging-and-monitoring/README.md)
- [Lesson 03: Firewall Policies and NAT](03-firewall-policies-and-nat/README.md)
- [Lesson 04: Routing](04-routing/README.md)
- [Lesson 06: Fortinet Single Sign-On](06-fortinet-single-sign-on/README.md)
- [Lesson 08: Antivirus](08-antivirus/README.md)
- [Lesson 09: Web Filtering](09-web-filtering/README.md)
- [Lesson 10: Intrusion Prevention and Application Control](10-intrusion-prevention-and-application-control/README.md)
- [Lesson 11: IPsec VPN](11-ipsec-vpn/README.md)

## Lab environment

<details>
<summary>View the eight setup screenshots</summary>


![FortiGate on AWS · 1](screenshots/01.webp)

**1.** I chose the FortiGate image and created a security group. I restricted SSH and HTTPS management access to my own /32 address.

![FortiGate on AWS · 2](screenshots/02.webp)

**2.** I checked that the c6in.large instance was running and noted its initial WAN address.

![FortiGate on AWS · 3](screenshots/03.webp)

**3.** I reviewed the EC2 metadata settings and confirmed that the instance required IMDSv2.

![FortiGate on AWS · 4](screenshots/04.webp)

**4.** I signed in to FortiGate and checked the dashboard. The VM was running FortiOS 8.0.3 in NAT mode with two vCPUs and 4 GiB of RAM.

![FortiGate on AWS · 5](screenshots/05.webp)

**5.** I checked the saved inbound rules for the WAN interface. Both TCP 22 and 443 used the same restricted source.

![FortiGate on AWS · 6](screenshots/06.webp)

**6.** I reviewed the LAN security group separately. It allowed traffic from the internal subnet.

![FortiGate on AWS · 7](screenshots/07.webp)

**7.** I checked the instance again after attaching the LAN interface. EC2 now listed two private addresses, one for each side of the firewall.

![FortiGate on AWS · 8](screenshots/08.webp)

**8.** I placed the Ubuntu server at 172.31.100.20 on the private LAN and verified that it had no public IPv4 address.


</details>
