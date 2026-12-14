# 02 · Interfaces and AWS routing

**LAN default route active**

I matched the WAN and LAN interfaces to their AWS subnets and separate security groups.

| Interface | Subnet size | Administrative access |
|---|---|---|
| port1 · WAN | /20 | Ping, HTTPS, SSH |
| port2 · LAN | /24 | Ping |

The private subnet was explicitly associated with FortiGate-LAN-RT. Its active default route targeted the LAN network interface of FortiGate. The VPC route remained local. This verifies the AWS routing decision. The FortiOS routing table is a separate check.

## Evidence

![WAN and LAN interface roles](evidence.jpg)

### Additional screenshots

Subnet availability, network interfaces, source and destination check dialog, route status and subnet association.

![Subnet availability, network interfaces, source and destination check dialog, route status and subnet association](gallery.jpg)

[All FortiGate labs](../README.md)
