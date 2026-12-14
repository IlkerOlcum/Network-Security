# 12 · Active Directory and LDAP

**Domain membership and STARTTLS verified**

I created IT and HR organizational units in the lab domain. Windows reported domain membership and Test-ComputerSecureChannel returned True.

I issued a domain controller certificate from the lab root CA and imported the CA into FortiGate. FortiLab-LDAP used a regular bind, sAMAccountName and STARTTLS on TCP 389. The connectivity test succeeded and directory browsing returned users.

The Certificate toggle was off in the captured configuration. The successful connection alone does not demonstrate certificate validation or an FSSO sign-on.

## Directory lookup

```mermaid
flowchart TD
 F[FortiGate] -->|STARTTLS on TCP 389| D[Domain controller]
 D -->|Search results| U[Directory users found]
 D --- A[HR organizational unit]
 D --- B[IT organizational unit]
```

The connection test succeeded. The directory lookup and the Windows domain membership check tested separate parts of the setup.

[All FortiGate labs](../README.md)
