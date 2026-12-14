# 11 · Site-to-site IPsec VPN

**Site B VPC created, wizard reviewed**

I created a separate /16 VPC for Site B and selected a /24 remote network for VPN-SITE-B. The design connects the Site A LAN on port2 to the remote subnet through port1. Each site keeps its own internet route.

| Wizard setting | Selection |
|---|---|
| Peer | Static FortiGate with an example address |
| Authentication | Pre-shared key |
| Negotiation | IKEv2 over UDP |
| NAT traversal | Enabled, keepalive 10 seconds |

The review proposed local and remote address groups, Phase 1 and Phase 2 interfaces, a VPN zone and policies. I stopped at review. A second gateway, established security associations and traffic between sites remain untested.

## Evidence

![VPN wizard review of proposed objects](evidence.jpg)

### Additional screenshots

Site B VPC status, IKEv2 settings and proposed remote network.

![Site B VPC status, IKEv2 settings and proposed remote network](gallery.jpg)

[All FortiGate labs](../README.md)
