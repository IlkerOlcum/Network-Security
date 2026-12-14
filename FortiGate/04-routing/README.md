# Lesson 04: Routing

[All labs](../README.md)

![04 Routing · 1](screenshots/01.webp)

**1.** I separated the WAN subnet (172.31.16.0/20) from the LAN subnet (172.31.100.0/24) inside the AWS VPC.

![04 Routing · 2](screenshots/02.webp)

**2.** I checked that both network interfaces were in eu-central-1a so I could attach them to the same VM.

![04 Routing · 3](screenshots/03.webp)

**3.** I cleared the source/destination check option in the WAN interface dialog to prepare it for transit traffic. This view shows the selection before saving.

![04 Routing · 4](screenshots/04.webp)

**4.** I pointed the LAN default route at the FortiGate LAN interface and kept the VPC’s local /16 route.

![04 Routing · 5](screenshots/05.webp)

**5.** I verified the explicit subnet association so I knew which route table the Ubuntu host would use.

![04 Routing · 6](screenshots/06.webp)

**6.** I configured port1 with 172.31.27.38/20 and checked the management protocols enabled on the WAN side.

![04 Routing · 7](screenshots/07.webp)

**7.** I assigned 172.31.100.10/24 to port2 and enabled ping for local reachability checks.

![04 Routing · 8](screenshots/08.webp)

**8.** I compared both active interfaces against the AWS subnet masks and reviewed the administrative access settings on each.

![04 Routing · 9](screenshots/09.webp)

**9.** I sent three pings from FortiGate to Ubuntu and received all three replies. The average round trip was about 0.5 ms.

![04 Routing · 10](screenshots/10.webp)

**10.** I tested outbound connectivity from Ubuntu using 1.1.1.1 and received two replies before stopping the test.

![04 Routing · 11](screenshots/11.webp)

**11.** I repeated the check using google.com to verify that Ubuntu could resolve a hostname before sending ICMP traffic.

