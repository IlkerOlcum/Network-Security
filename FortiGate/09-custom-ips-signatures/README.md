# 09 · Custom IPS signatures

**Critical drop confirmed**

I used a harmless URI marker to distinguish the custom rule LAB.HTTP.Test from built-in HTTP signatures. The IPS-KALI-LAB sensor capture shows Monitor with packet logging enabled.

| FortiGate time | Action | Interpretation |
|---|---|---|
| 11 Dec 2026 17:15:41 | detected | Critical event, signature name outside the visible detail |
| 13 Dec 2026 14:06:56 | dropped | Critical event explicitly names LAB.HTTP.Test |

The client established TCP and sent the request, then received zero bytes in ten seconds. The named event establishes a drop. The client capture lacks a timestamp for an exact session match.

## Evidence

![Critical LAB.HTTP.Test event with dropped action](evidence.jpg)

### Additional screenshots

Monitor settings, custom signature list, earlier detection and the client timeout.

![Monitor settings, custom signature list, earlier detection and the client timeout](gallery.jpg)

[All FortiGate labs](../README.md)
