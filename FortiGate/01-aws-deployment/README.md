# 01 · AWS deployment

**FortiGate VM running**

I deployed FortiOS 8.0.3 in NAT mode on a c6in.large instance in Frankfurt. The dashboard showed two vCPUs and 4 GiB of RAM. Ubuntu and DC01 ran on private instances without public IPv4 addresses.

## Management access

The initial WAN security group limited SSH and HTTPS to one administrator address. I added a separate inbound rule for the forwarded SSH service. The LAN security group accepted traffic from the private subnet.

## Evidence

![FortiGate VM resources and firmware](evidence.jpg)

### Additional screenshots

EC2 setup, instance states and the WAN and LAN security group rules.

![EC2 setup, instance states and the WAN and LAN security group rules](gallery.jpg)

[All FortiGate labs](../README.md)
