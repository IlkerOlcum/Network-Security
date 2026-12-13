# 05 · Virtual IP and destination NAT

**HTTP DNAT confirmed**

The client used the AWS public endpoint. On the FortiGate side, `VIP-Ubuntu-HTTP` translated the private WAN destination to Ubuntu.

| Session field | Destination |
|---|---|
| Original | 172.31.27.38:8080 |
| Translated | 172.31.100.20:8080 |

## Validation

The session detail shows a change in destination address with TCP port 8080 preserved. The Python web server returned the expected page.

[All FortiGate labs](../README.md)
