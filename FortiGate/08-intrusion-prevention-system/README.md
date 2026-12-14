# 08 · Intrusion prevention system

**Sensor applied, SQL match unverified**

Policy 3 used flow-based inspection, LAB-IPS-WEBSERVER and logging for all sessions. The sensor included a server-side HTTP filter and an explicit Block action for HTTP.URI.SQL.Injection.

The test returned HTTP 200. No event shown names that built-in signature. The separately verified custom signature is covered in [lab 09](../09-custom-ips-signatures/README.md).

## Evidence

![Policy 3 IPS sensor and session logging](evidence.jpg)

### Additional screenshots

Policy 3 inspection settings, HTTP filter and built-in SQL signature selection.

![Policy 3 inspection settings, HTTP filter and built-in SQL signature selection](gallery.jpg)

[All FortiGate labs](../README.md)
