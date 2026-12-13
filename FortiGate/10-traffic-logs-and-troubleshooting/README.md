# 10 · Traffic logs and troubleshooting

**HTTP path verified**

I used three records to trace one request.

1. The client received HTTP 200 and the expected page from Ubuntu.
2. The forward traffic log linked policy 3 to the translated destination `172.31.100.20:8080`.
3. For the separate timeout, I checked the IPS log for a matching event.

## Validation

The baseline confirms end-to-end HTTP connectivity. The timeout remains unexplained until a matching event establishes the action taken. For repeat tests, record the client timestamp and correlate it with the policy, session and signature fields.

[All FortiGate labs](../README.md)
