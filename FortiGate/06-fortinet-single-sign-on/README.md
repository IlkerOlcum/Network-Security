# Lesson 06: Fortinet Single Sign-On

[All labs](../README.md)

![06 Fortinet Single Sign-On · 1](screenshots/01.webp)

**1.** I launched DC01 on a private t3.medium instance. I took this screenshot while EC2 was still initializing its status checks.

![06 Fortinet Single Sign-On · 2](screenshots/02.webp)

**2.** I queried the domain and confirmed that DC01 was a global catalog server. ADWS, DNS, NTDS and Netlogon were all running.

![06 Fortinet Single Sign-On · 3](screenshots/03.webp)

**3.** I created separate IT and HR organizational units in Active Directory to organize the accounts for my policy tests.

![06 Fortinet Single Sign-On · 4](screenshots/04.webp)

**4.** I checked the Windows client’s domain membership and ran Test-ComputerSecureChannel. Both checks returned True.

![06 Fortinet Single Sign-On · 5](screenshots/05.webp)

**5.** I issued a certificate for DC01 using my lab root CA and compared the subject and issuer in the local certificate store.

![06 Fortinet Single Sign-On · 6](screenshots/06.webp)

**6.** I imported FortiLab-RootCA into FortiGate and checked that it appeared as CA_Cert_1.

![06 Fortinet Single Sign-On · 7](screenshots/07.webp)

**7.** I tested an LDAP bind over STARTTLS on TCP 389 using sAMAccountName. The connection test succeeded with certificate validation switched off.

![06 Fortinet Single Sign-On · 8](screenshots/08.webp)

**8.** I browsed directory users from FortiGate to check that the LDAP connection could retrieve accounts.

![06 Fortinet Single Sign-On · 9](screenshots/09.webp)

**9.** I enabled the Active Directory connector and checked its status indicator, which was red at the time of capture.

![06 Fortinet Single Sign-On · 10](screenshots/10.webp)

**10.** I selected IT-Users and HR-Users from the directory for the group mappings.

![06 Fortinet Single Sign-On · 11](screenshots/11.webp)

**11.** I mapped the directory groups to FSSO-IT and FSSO-HR so I could reference them in firewall policies.

![06 Fortinet Single Sign-On · 12](screenshots/12.webp)

**12.** I configured policy 4 to allow IT web access and policy 5 to deny HR web access. This view documents the rules I configured. I did not capture a signed-in user test.

