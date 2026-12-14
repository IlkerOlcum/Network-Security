# Lesson 11: IPsec VPN

[All labs](../README.md)

**1.** I created the Site B VPC with 10.10.0.0/16 to keep the remote address space separate from Site A.

**2.** I selected IKEv2 with a pre-shared key and enabled NAT traversal with a ten-second keepalive.

**3.** I entered 203.0.113.10 as an example peer and 10.10.100.0/24 as the remote subnet. I kept general internet traffic on the local connection.

**4.** I reviewed the proposed address groups, Phase 1 and Phase 2 interfaces, zone and policy in the wizard. I stopped at the design stage without testing a live tunnel.

