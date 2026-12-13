# 01 · AWS deployment

**Topology documented**

I deployed a two-interface FortiGate VM in VPC `172.31.0.0/16`. The client ran Kali Linux and the private Ubuntu host served a test page on TCP 8080.

```mermaid
flowchart TD
 K[Kali client] -->|Public endpoint| W[FortiGate port1]
 W --> P{Policy 3 and HTTP VIP}
 P -->|Allowed| L[FortiGate port2]
 L --> U[Ubuntu web server]
 P -.->|Session details| F[Forward traffic log]
 P -.->|Signature match| I[IPS event log]
```

## Validation

The expected page returned through the public endpoint. The session details in lab 05 identify the internal destination.

[All FortiGate labs](../README.md)
