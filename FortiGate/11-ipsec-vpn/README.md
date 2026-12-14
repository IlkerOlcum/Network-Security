# Lesson 11: IPsec VPN

[All labs](../README.md)

## Lab objective

I used the FortiGate VPN wizard to design a site-to-site tunnel for a remote subnet while keeping Internet traffic local.

## Network topology

The local LAN uses 172.31.100.0/24. I selected 10.10.100.0/24 inside the Site B network as the remote destination.

## Check the address plan

I compared the two sites to avoid overlapping address ranges.

![11 IPsec VPN · 1](screenshots/01.webp)

**1.** I created the Site B VPC with 10.10.0.0/16 to keep the remote address space separate from Site A.

## Configure the tunnel proposal

I chose the authentication settings and specified the remote peer and subnet.

![11 IPsec VPN · 2](screenshots/02.webp)

**2.** I selected IKEv2 with a pre-shared key and enabled NAT traversal with a ten-second keepalive.

![11 IPsec VPN · 3](screenshots/03.webp)

**3.** I entered 203.0.113.10 as an example peer and 10.10.100.0/24 as the remote subnet. I kept general internet traffic on the local connection.

## Review the proposed FortiGate objects

I checked the address groups, tunnel interfaces and policy before deployment.

![11 IPsec VPN · 4](screenshots/04.webp)

**4.** I reviewed the proposed address groups, Phase 1 and Phase 2 interfaces, zone and policy in the wizard. I stopped at the design stage without testing a live tunnel.

## Results

I completed the wizard review using an example peer. I did not establish a tunnel. Confirming connectivity would require a live peer, negotiated security associations and traffic between the two LANs.
