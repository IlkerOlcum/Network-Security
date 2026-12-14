# Lesson 03: Firewall Policies and NAT

[All labs](../README.md)

![03 Firewall Policies and NAT · 1](screenshots/01.webp)

**1.** I created an outbound policy for LAN-SUBNET. Traffic enters on port2 and leaves through port1.

![03 Firewall Policies and NAT · 2](screenshots/02.webp)

**2.** I enabled source NAT and logging for all sessions so I could trace outbound connections before adding inspection profiles.

![03 Firewall Policies and NAT · 3](screenshots/03.webp)

**3.** I created VIP-Ubuntu-SSH on port1 to forward incoming TCP 2222 to the Ubuntu SSH service on TCP 22.

![03 Firewall Policies and NAT · 4](screenshots/04.webp)

**4.** I restricted policy 2 to KALI-PUBLIC-IP and selected the SSH VIP as its destination. I left source NAT disabled so the server could see the client address.

![03 Firewall Policies and NAT · 5](screenshots/05.webp)

**5.** I added TCP 2222 to the AWS WAN security group so my test client could reach the forwarding rule.

![03 Firewall Policies and NAT · 6](screenshots/06.webp)

**6.** I checked the Ubuntu security group for TCP 22 because the server receives the translated destination port.

![03 Firewall Policies and NAT · 7](screenshots/07.webp)

**7.** I verified from Kali that the external endpoint on TCP 2222 presented the OpenSSH service.

![03 Firewall Policies and NAT · 8](screenshots/08.webp)

**8.** I signed in to Ubuntu through the VIP and ran whoami to verify the account on the remote host.

![03 Firewall Policies and NAT · 9](screenshots/09.webp)

**9.** I started a small Python web server on port 8080 to serve a recognizable test page for the HTTP checks.

![03 Firewall Policies and NAT · 10](screenshots/10.webp)

**10.** I compared the two inbound policies side by side. Both used the same Kali source, each with its own VIP and service.

![03 Firewall Policies and NAT · 11](screenshots/11.webp)

**11.** I requested the page from outside the LAN and received “FortiGate IPS Test Server”. This gave me a baseline for the later IPS test.

