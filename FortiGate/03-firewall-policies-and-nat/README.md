# Lesson 03: Firewall Policies and NAT

[All labs](../README.md)

## Lab objective

I wanted my private Ubuntu server to reach the Internet and my external Kali client to reach two services on Ubuntu. I used source NAT for sessions that Ubuntu started and virtual IPs (VIPs) for connections that Kali started.

## Network topology

Ubuntu (172.31.100.20) sits behind port2 (172.31.100.10). FortiGate faces the Internet through port1 (172.31.27.38). AWS maps the public endpoint to port1, so I used the private WAN address in the SSH VIP.

| Connection | FortiGate policy | Translation |
|---|---|---|
| Ubuntu to Internet | 1 · LAN to WAN | SNAT replaces the private source with the outgoing interface address |
| Kali to SSH | 2 · WAN to LAN | VIP-Ubuntu-SSH forwards TCP 2222 to Ubuntu on TCP 22 |
| Kali to HTTP | 3 · WAN to LAN | VIP-Ubuntu-HTTP forwards TCP 8080 to Ubuntu on TCP 8080 |

The SSH capture uses **3.127.137.62** and the HTTP capture uses **54.93.161.163**. I recorded the tests with different public endpoints. Both tests targeted the same private Ubuntu host.

## Outbound policy and source NAT

I started with the direction of the first packet. Ubuntu initiates the connection, so the policy matches traffic entering the LAN interface and leaving the WAN interface.

![03 Firewall Policies and NAT · 1](screenshots/01.webp)

**1.** I created an outbound policy for LAN-SUBNET. Traffic enters on port2 and leaves through port1.

![03 Firewall Policies and NAT · 2](screenshots/02.webp)

**2.** I enabled source NAT and logging for all sessions so I could trace outbound connections before adding inspection profiles.

## Inbound policy and destination NAT

For an incoming connection, the VIP defines where to send the packet. The firewall policy decides which source can use that mapping. I kept source NAT off on the inbound rule. The NAT column therefore reads **Disabled** even though the VIP still translates the destination.

![03 Firewall Policies and NAT · 3](screenshots/03.webp)

**3.** I created VIP-Ubuntu-SSH on port1 to forward incoming TCP 2222 to the Ubuntu SSH service on TCP 22.

![03 Firewall Policies and NAT · 4](screenshots/04.webp)

**4.** I restricted policy 2 to KALI-PUBLIC-IP and selected the SSH VIP as its destination. I left source NAT disabled so the server could see the client address.

## Check the ports on each side

I checked the two AWS security groups against the FortiGate mapping. Traffic reaches the WAN on 2222 and arrives at Ubuntu on 22.

![03 Firewall Policies and NAT · 5](screenshots/05.webp)

**5.** I added TCP 2222 to the AWS WAN security group so my test client could reach the forwarding rule.

![03 Firewall Policies and NAT · 6](screenshots/06.webp)

**6.** I checked the Ubuntu security group for TCP 22 because the server receives the translated destination port.

## Verify the SSH destination

I checked the service first, then signed in and compared the host’s address with the VIP destination.

![03 Firewall Policies and NAT · 7](screenshots/07.webp)

**7.** I verified from Kali that the external endpoint on TCP 2222 presented the OpenSSH service.

![03 Firewall Policies and NAT · 8](screenshots/08.webp)

**8.** I signed in to Ubuntu through the VIP and ran whoami to verify the account on the remote host.

## Verify HTTP forwarding

I used a page with a distinctive response so I could tell whether the external request reached my server. Unlike SSH, this mapping keeps the same port on both sides.

![03 Firewall Policies and NAT · 9](screenshots/09.webp)

**9.** I started a small Python web server on port 8080 to serve a recognizable test page for the HTTP checks.

![03 Firewall Policies and NAT · 10](screenshots/10.webp)

**10.** I compared the two inbound policies side by side. Both used the same Kali source, each with its own VIP and service.

![03 Firewall Policies and NAT · 11](screenshots/11.webp)

**11.** I requested the page from outside the LAN and received “FortiGate IPS Test Server”. This gave me a baseline for the later IPS test.

## Results

| Check | Evidence |
|---|---|
| Outbound connectivity | Ubuntu received external ping replies in [Routing](../04-routing/README.md). [Forward Traffic](../02-logging-and-monitoring/README.md) shows policy 1 accepting the sessions. |
| SSH through the VIP | The session on TCP 2222 opened an Ubuntu shell. The host reported 172.31.100.20 and `whoami` returned `ubuntu`. |
| HTTP through the VIP | The external client received the page I created on Ubuntu. I used that response as the baseline for [the IPS test](../10-intrusion-prevention-and-application-control/README.md). |
