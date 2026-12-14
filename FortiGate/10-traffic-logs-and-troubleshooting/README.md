# 10 · Traffic logs and troubleshooting

**ICMP, DNS and policy hits checked**

I checked each segment separately before interpreting application errors.

| Check | Observation | What it establishes |
|---|---|---|
| FortiGate to Ubuntu | 3 replies out of 3, 0.5 ms average | LAN reachability |
| Ubuntu to an external IP | 2 replies out of 2 before interruption | Outbound connectivity |
| Ubuntu to a hostname | Resolved and received replies | DNS and IP reachability |
| Forward Traffic | ICMP and NTP on policy 1, SSH on policy 2 | Matching firewall rules |

For a timeout, I compare the session time and policy ID with the security event. The action field distinguishes detection from a drop.

## Evidence

![FortiGate ping results](evidence.jpg)

### Additional screenshots

Forward traffic results for ICMP, NTP and SSH by policy ID.

![Forward traffic results for ICMP, NTP and SSH by policy ID](gallery.jpg)

[All FortiGate labs](../README.md)
