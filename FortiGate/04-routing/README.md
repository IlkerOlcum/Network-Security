# Lesson 04: Routing

[All labs](../README.md)

## Lab objective

I wanted to verify the path from FortiGate to the private server before testing Internet access from Ubuntu.

## Network topology

Port1 connects to the WAN subnet and port2 connects to the LAN subnet. I checked the subnet routes alongside the FortiGate interface addresses so I could follow traffic from the server to the firewall.

## Identify the two networks

I matched each AWS network interface to its subnet.

![04 Routing · 1](screenshots/01.webp)

**1.** I separated the WAN subnet (172.31.16.0/20) from the LAN subnet (172.31.100.0/24) inside the AWS VPC.

![04 Routing · 2](screenshots/02.webp)

**2.** I checked that both network interfaces were in eu-central-1a so I could attach them to the same VM.

## Check the path to FortiGate

I reviewed the forwarding setting, the default route and the subnet associated with that route table.

![04 Routing · 3](screenshots/03.webp)

**3.** I cleared the source/destination check option in the WAN interface dialog to prepare it for transit traffic. This view shows the selection before saving.

![04 Routing · 4](screenshots/04.webp)

**4.** I pointed the LAN default route at the FortiGate LAN interface and kept the VPC’s local /16 route.

![04 Routing · 5](screenshots/05.webp)

**5.** I verified the explicit subnet association so I knew which route table the Ubuntu host would use.

## Configure FortiGate interfaces

I checked each interface address, prefix length and management access setting against its role.

![04 Routing · 6](screenshots/06.webp)

**6.** I configured port1 with 172.31.27.38/20 and checked the management protocols enabled on the WAN side.

![04 Routing · 7](screenshots/07.webp)

**7.** I assigned 172.31.100.10/24 to port2 and enabled ping for local reachability checks.

![04 Routing · 8](screenshots/08.webp)

**8.** I compared both active interfaces against the AWS subnet masks and reviewed the administrative access settings on each.

## Test one dependency at a time

I tested the local host first, then an external IP address, then a DNS name.

![04 Routing · 9](screenshots/09.webp)

**9.** I sent three pings from FortiGate to Ubuntu and received all three replies. The average round trip was about 0.5 ms.

![04 Routing · 10](screenshots/10.webp)

**10.** I tested outbound connectivity from Ubuntu using 1.1.1.1 and received two replies before stopping the test.

![04 Routing · 11](screenshots/11.webp)

**11.** I repeated the check using google.com to verify that Ubuntu could resolve a hostname before sending ICMP traffic.

## Results

FortiGate received three replies from Ubuntu. Ubuntu then reached an external IP and resolved google.com. These checks let me distinguish local reachability, Internet access and name resolution. I checked the matching policy in [Logging and Monitoring](../02-logging-and-monitoring/README.md).
