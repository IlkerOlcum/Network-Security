# Lesson 02: Logging and Monitoring

[All labs](../README.md)

## Lab objective

I wanted to answer two questions from the FortiGate logs. Which firewall policy accepted a connection? Did the IPS only report an event or did it drop the traffic?

## Network topology

I used the local logs on FortiGate. Ubuntu initiated outbound traffic through port2, while my SSH test arrived on port1 from Kali.

## Match sessions to firewall policies

I started in Forward Traffic and compared the service, action and policy ID for each session.

![02 Logging and Monitoring · 1](screenshots/01.webp)

**1.** I compared accepted sessions in FortiGate’s local Forward Traffic log. Ping and NTP matched policy 1, while inbound SSH matched policy 2.

## Verify the SSH session

I opened the accepted connection to check whether the client and server exchanged data.

![02 Logging and Monitoring · 2](screenshots/02.webp)

**2.** I opened the SSH session details and checked the action and byte counters to confirm that the connection carried traffic.

## Interpret an IPS event

I switched to Security Events to read the IPS action separately from the firewall policy decision.

![02 Logging and Monitoring · 3](screenshots/03.webp)

**3.** I opened session 1425 in Security Events. FortiGate recorded a critical IPS detection from the WAN with the action “detected”. I checked the curl user agent and timestamp to identify the request.

## Results

I matched outbound traffic to policy 1 and SSH to policy 2. The IPS entry here says **detected**, which shows a match. In [Lesson 10](../10-intrusion-prevention-and-application-control/README.md), I recorded a separate event with the action **dropped**.
