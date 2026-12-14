# Lesson 08: Antivirus

[All labs](../README.md)

![08 Antivirus · 1](screenshots/01.webp)

**1.** I applied LAB-ANTIVIRUS and deep SSL inspection to the outbound policy so I could test an HTTPS download from Ubuntu.

![08 Antivirus · 2](screenshots/02.webp)

**2.** I requested the EICAR test file. Curl stopped with error 60 because it could not verify the certificate issuer.

![08 Antivirus · 3](screenshots/03.webp)

**3.** I repeated the request while allowing the test to continue past the trust warning. I saw a Fortinet-issued certificate followed by a connection reset.

![08 Antivirus · 4](screenshots/04.webp)

**4.** I checked the antivirus log to identify the cause of the reset. FortiGate recorded EICAR_TEST_FILE over HTTPS with the action Blocked.

