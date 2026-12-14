# 13 · FSSO and identity-based policies

**Groups configured, enforcement unverified**

I mapped IT-Users to FSSO-IT and HR-Users to FSSO-HR. The Active Directory connector was enabled but showed a red down indicator.

| Display order | Policy | Intended web access |
|---|---|---|
| 1 | LAN-to-Internet | Allow all services from LAN-SUBNET |
| 2 | IT-Internet-Access | Allow HTTP and HTTPS for IT |
| 3 | HR-Block-Web | Deny HTTP and HTTPS for HR |

The first rule can match LAN web traffic before either identity rule. To verify enforcement, restore connector health, check user-to-IP mappings, place specific rules above the broad permit and compare fresh IT and HR sessions against policy IDs 4 and 5.

## Lab screenshots

![FSSO groups and LAN-to-WAN policy order with HTTP and HTTPS actions](evidence.png)

FSSO groups and LAN-to-WAN policy order with HTTP and HTTPS actions. Identifying fields are masked.

### Additional screenshots

Connector status and selection of two directory groups.

![Connector status and selection of two directory groups](gallery.jpg)

[All FortiGate labs](../README.md)
