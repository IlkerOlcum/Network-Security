# 05 · Virtual IP and destination NAT

**SSH VIP and HTTP path documented**

I used the WAN interface address as the external address of VIP-Ubuntu-SSH and mapped it to the private Ubuntu server. AWS handled the public address mapping before traffic reached port1.

Policy 2 selected the SSH VIP as its destination. The NAT switch on the inbound policy was off because the VIP handled destination translation and the policy did not need source translation. The Ubuntu security group allowed SSH from the test client.

## Evidence

![SSH virtual IP and TCP forwarding](evidence.jpg)

### Additional screenshots

AWS inbound rules for the WAN interface and the private Ubuntu host.

![AWS inbound rules for the WAN interface and the private Ubuntu host](gallery.jpg)

[All FortiGate labs](../README.md)
