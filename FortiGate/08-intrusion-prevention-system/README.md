# 08 · Intrusion prevention system

**Sensor checked, built-in detection unconfirmed**

I checked the `LAB-IPS-WEBSERVER` sensor on policy 3. IPS workers reported bypass disabled. The baseline request returned the expected page.

## Validation

A request with SQL-related search text returned HTTP 200. I could not identify a corresponding `HTTP.URI.SQL.Injection` event. The response code alone cannot establish whether a signature matched.

[All FortiGate labs](../README.md)
