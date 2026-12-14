# 07 · Antivirus and web filtering

**EICAR blocked and URL actions verified**

I applied LAB-ANTIVIRUS and deep inspection to policy 1. The first HTTPS request failed certificate verification with curl error 60. A separate request continued despite the trust error and ended with a reset. The Antivirus event confirmed the block.

| Time on 13 Dec 2026 | Test | Logged action |
|---|---|---|
| 13:03:03 | EICAR_TEST_FILE over HTTPS | Blocked |
| 13:25:14 | Facebook · wildcard Block | Blocked |
| 13:26:04 | Wikipedia · wildcard Monitor | Passthrough |

I added LAB-WEBFILTER to the same policy for the URL tests. Both events came from the private Ubuntu host.

## Evidence

![EICAR antivirus block](evidence.jpg)

![Web Filter block and passthrough events](web-filter.jpg)

### Additional screenshots

Antivirus policy, certificate verification failure, connection reset and static URL filter entries.

![Antivirus policy, certificate verification failure, connection reset and static URL filter entries](gallery.jpg)

[All FortiGate labs](../README.md)
