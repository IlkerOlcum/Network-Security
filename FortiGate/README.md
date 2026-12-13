# FortiGate on AWS

The HTTP test follows a request from Kali through a FortiGate VIP to a private Ubuntu server. The notes below separate observed results from open verification steps. Screenshots are pending review.

| Lab | Topic | Status |
|---|---|---|
| 01 | [AWS deployment](01-aws-deployment/README.md) | Topology documented |
| 02 | [Interfaces and static routing](02-interfaces-and-static-routing/README.md) | Interfaces recorded, route table pending |
| 03 | [Firewall policies](03-firewall-policies/README.md) | Policy hits observed |
| 04 | [Source NAT (SNAT)](04-source-nat-snat/README.md) | Translation pending verification |
| 05 | [Virtual IP and destination NAT](05-virtual-ip-and-destination-nat/README.md) | HTTP DNAT confirmed |
| 06 | [SSH and HTTP port forwarding](06-ssh-and-http-port-forwarding/README.md) | HTTP verified, SSH mapping pending |
| 07 | [Antivirus and web filtering](07-antivirus-and-web-filtering/README.md) | Profile review only |
| 08 | [Intrusion prevention system](08-intrusion-prevention-system/README.md) | Sensor checked, built-in detection unconfirmed |
| 09 | [Custom IPS signatures](09-custom-ips-signatures/README.md) | Alert reported, correlation pending |
| 10 | [Traffic logs and troubleshooting](10-traffic-logs-and-troubleshooting/README.md) | HTTP path verified |
