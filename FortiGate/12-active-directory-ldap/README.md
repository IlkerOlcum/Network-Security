# 12 · Active Directory and LDAP

**Domain membership and STARTTLS verified**

I created IT and HR organizational units in the lab domain. Windows reported domain membership and Test-ComputerSecureChannel returned True.

I issued a domain controller certificate from the lab root CA and imported the CA into FortiGate. FortiLab-LDAP used a regular bind, sAMAccountName and STARTTLS on TCP 389. The connectivity test succeeded and directory browsing returned users.

The Certificate toggle was off in the captured configuration. The successful connection alone does not demonstrate certificate validation or an FSSO sign-on.

## Lab screenshots

![Active Directory organizational units and successful LDAP connectivity over STARTTLS](evidence.png)

Active Directory organizational units and successful LDAP connectivity over STARTTLS. Identifying fields are masked.

[All FortiGate labs](../README.md)
