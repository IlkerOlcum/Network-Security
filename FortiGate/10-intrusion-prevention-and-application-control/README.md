# Lesson 10: Intrusion Prevention and Application Control

[All labs](../README.md)

![10 Intrusion Prevention and Application Control · 1](screenshots/01.webp)

**1.** I added LAB.HTTP.Test to IPS-KALI-LAB in Monitor mode and enabled logging to observe matches during testing.

![10 Intrusion Prevention and Application Control · 2](screenshots/02.webp)

**2.** I checked the signature catalog and found my custom HTTP signature listed with the default action Pass.

![10 Intrusion Prevention and Application Control · 3](screenshots/03.webp)

**3.** I configured a blocking filter in LAB-IPS-WEBSERVER for HTTP signatures targeting servers.

![10 Intrusion Prevention and Application Control · 4](screenshots/04.webp)

**4.** I looked up HTTP.URI.SQL.Injection in the signature database and checked its High severity, Server target and Block action.

![10 Intrusion Prevention and Application Control · 5](screenshots/05.webp)

**5.** I reviewed the explicit Block setting for the SQL injection signature. I did not capture a matching SQL event.

![10 Intrusion Prevention and Application Control · 6](screenshots/06.webp)

**6.** I applied LAB-IPS-WEBSERVER to the inbound HTTP policy in flow-based mode. I used plain HTTP for this test and left SSL inspection off.

![10 Intrusion Prevention and Application Control · 7](screenshots/07.webp)

**7.** I checked policy 3 again with logging set to All sessions. The hit counter showed eight matches for the firewall policy.

![10 Intrusion Prevention and Application Control · 8](screenshots/08.webp)

**8.** I sent a harmless FORTIGATE-IPS-TEST marker from Kali. TCP connected, but curl received no response bytes before the ten-second timeout.

![10 Intrusion Prevention and Application Control · 9](screenshots/09.webp)

**9.** I checked the IPS event log for LAB.HTTP.Test and found a critical event marked dropped. This confirmed the IPS action for the marker. My test covered the IPS part of this lesson.

