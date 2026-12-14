# 04 · Source NAT (SNAT)

**Interface NAT enabled and egress tested**

I enabled NAT on LAN-to-Internet and selected **Use Outgoing Interface Address**. Source port translation was set to **When port conflicts**.

Ubuntu reached an external IP and resolved a public hostname. Forward Traffic showed accepted ICMP and NTP sessions under policy 1. The log summary identifies the original source. A session detail would be needed to read the translated source directly.

## Evidence

![Policy 1 interface NAT and security profiles](evidence.jpg)

### Additional screenshots

Ubuntu ping results for a numeric destination and a DNS name.

![Ubuntu ping results for a numeric destination and a DNS name](gallery.jpg)

[All FortiGate labs](../README.md)
