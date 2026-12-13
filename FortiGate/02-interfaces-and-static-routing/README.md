# 02 · Interfaces and static routing

**Interfaces recorded, route table pending**

| Interface | Role | Address or subnet |
|---|---|---|
| port1 | WAN | 172.31.27.38 |
| port2 | LAN | 172.31.100.0/24 |

Ubuntu uses `172.31.100.20` on the LAN. Policy 3 carries inbound HTTP from port1 to port2.

## Validation

The HTTP session demonstrates a working path. To identify any static routes, check the active routing table for the destination prefix, route source, next hop and outgoing interface.

[All FortiGate labs](../README.md)
