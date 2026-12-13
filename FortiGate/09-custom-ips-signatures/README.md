# 09 · Custom IPS signatures

**Alert reported, correlation pending**

The custom signature `LAB.HTTP.Test` looked for the harmless marker `FORTIGATE-IPS-TEST` in the HTTP URI. This isolates the custom rule from the built-in signature reviewed in lab 08.

## Validation

The client timed out after ten seconds. A critical event was reported afterward. Compare its signature name, timestamp, action and policy ID with the request before attributing the timeout to IPS.

[All FortiGate labs](../README.md)
