# 13 · FSSO and identity-based policies

**Groups configured, enforcement unverified**

I mapped IT-Users to FSSO-IT and HR-Users to FSSO-HR. The Active Directory connector was enabled but showed a red down indicator.

| Display order | Policy | Intended web access |
|---|---|---|
| 1 | LAN-to-Internet | Allow all services from LAN-SUBNET |
| 2 | IT-Internet-Access | Allow HTTP and HTTPS for IT |
| 3 | HR-Block-Web | Deny HTTP and HTTPS for HR |

The first rule can match LAN web traffic before either identity rule. To verify enforcement, restore connector health, check user-to-IP mappings, place specific rules above the broad permit and compare fresh IT and HR sessions against policy IDs 4 and 5.

## Policy order

```mermaid
flowchart TD
 A[LAN web request] --> B{Matches policy 1?}
 B -->|Yes| C[Allow before group checks]
 B -->|No| D{Matches IT policy 4?}
 D -->|Yes| E[Allow web access]
 D -->|No| F{Matches HR policy 5?}
 F -->|Yes| G[Deny web access]
 F -->|No| H[Continue policy evaluation]
```

This diagram traces the displayed rule order. Live group matches remain unverified.

[All FortiGate labs](../README.md)
