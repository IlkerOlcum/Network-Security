# 06 · SSH and HTTP port forwarding

**SSH login and HTTP response verified**

| Service | WAN TCP port | Ubuntu TCP port | Result |
|---|---|---|---|
| SSH | 2222 | 22 | Authenticated Ubuntu shell |
| HTTP | 8080 | 8080 | Expected test page |

The SSH session identified Ubuntu 24.04.5 LTS and the private server interface. The SSH service and Ubuntu security group support the internal port mapping. The VIP screenshot ends before the mapped port field.

For HTTP, I bound a Python server to the private interface. The external client returned the exact page text `FortiGate IPS Test Server`.

## Evidence

![Ubuntu login banner after SSH authentication](evidence.jpg)

### Additional screenshots

Ubuntu HTTP listener, test page response, SSH service identification and accepted SSH sessions.

![Ubuntu HTTP listener, test page response, SSH service identification and accepted SSH sessions](gallery.jpg)

[All FortiGate labs](../README.md)
