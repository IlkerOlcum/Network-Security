# 03 · Firewall policies

**Policy hits observed**

| ID | Policy | Observed traffic |
|---|---|---|
| 1 | LAN-to-Internet | Outbound NTP |
| 2 | WAN-to-Ubuntu-SSH | SSH |
| 3 | WAN-to-Ubuntu-HTTP | HTTP on TCP 8080 |

I restricted policy 3 to `KALI-PUBLIC-IP`, selected `VIP-Ubuntu-HTTP` as the destination and enabled logging for all sessions. The service was `TCP-8080`.

## Validation

The forward traffic log separates SSH and HTTP by policy ID. The HTTP session matched policy 3.

[All FortiGate labs](../README.md)
