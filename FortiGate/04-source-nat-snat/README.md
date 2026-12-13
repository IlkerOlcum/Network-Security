# 04 · Source NAT (SNAT)

**Translation pending verification**

The forward traffic log showed Ubuntu sending NTP traffic through policy 1, `LAN-to-Internet`. The original source was `172.31.100.20`.

## Validation

Check the NAT setting on policy 1 and compare the original and translated source fields in the same session. A policy hit alone leaves the translated address unknown.

[All FortiGate labs](../README.md)
