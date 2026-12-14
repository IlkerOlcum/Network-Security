# Lesson 02: Logging and Monitoring

[All labs](../README.md)

![02 Logging and Monitoring · 1](screenshots/01.webp)

**1.** I compared accepted sessions in FortiGate’s local Forward Traffic log. Ping and NTP matched policy 1, while inbound SSH matched policy 2.

![02 Logging and Monitoring · 2](screenshots/02.webp)

**2.** I opened the SSH session details and checked the action and byte counters to confirm that the connection carried traffic.

![02 Logging and Monitoring · 3](screenshots/03.webp)

**3.** I opened session 1425 in Security Events. FortiGate recorded a critical IPS detection from the WAN with the action “detected”. I checked the curl user agent and timestamp to identify the request.

