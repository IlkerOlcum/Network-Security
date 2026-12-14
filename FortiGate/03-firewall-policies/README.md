# 03 · Firewall policies

**Inbound and outbound rules documented**

I used the interface pair and policy ID to distinguish outbound sessions from published services.

| ID | Direction | Source | Destination | Service |
|---|---|---|---|---|
| 1 | LAN to WAN | LAN-SUBNET | All | ALL |
| 2 | WAN to LAN | Kali client | VIP-Ubuntu-SSH | SSH |
| 3 | WAN to LAN | Kali client | VIP-Ubuntu-HTTP | TCP 8080 |

All three rules accepted matching traffic. The broad outbound rule was a lab baseline. Its position matters for the group rules in [lab 13](../13-fsso/README.md).

## Evidence

![Inbound SSH and HTTP policies](evidence.jpg)

### Additional screenshots

Outbound policy editor, initial NAT policy and inbound SSH rule.

![Outbound policy editor, initial NAT policy and inbound SSH rule](gallery.jpg)

[All FortiGate labs](../README.md)
