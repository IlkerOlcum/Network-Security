# 06 · SSH and HTTP port forwarding

**HTTP verified, SSH mapping pending**

I compared the two inbound services using their policy IDs. HTTP used policy 3 and SSH used policy 2.

| Service | External port | Internal port | Evidence |
|---|---|---|---|
| HTTP | 8080 | 8080 | Translated session and HTTP 200 |
| SSH | Pending | Pending | Policy 2 traffic |

## Validation

For SSH, compare the VIP port fields with a translated session before recording the port pair. A policy hit does not establish a successful login.

[All FortiGate labs](../README.md)
