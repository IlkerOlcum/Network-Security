# Lesson 09: Web Filtering

[All labs](../README.md)

## Lab objective

I wanted to compare two URL filter actions on the same outbound policy. One request should be blocked and the other should pass while leaving a log entry.

## Network topology

Both requests used policy 1. I kept the same inspection settings and used different URL entries to compare the actions.

## Choose the URL actions

I used two recognizable domains so I could match each rule to its event.

![09 Web Filtering · 1](screenshots/01.webp)

**1.** I created wildcard entries for Facebook and Wikipedia. I chose Block for Facebook and Monitor for Wikipedia to compare the two actions.

## Attach the profile

I checked that the policy carrying the requests referenced my web filter profile.

![09 Web Filtering · 2](screenshots/02.webp)

**2.** I applied LAB-WEBFILTER to policy 1 alongside LAB-ANTIVIRUS and deep inspection.

## Compare the logged decisions

I matched each domain to the action in the Web Filter log.

![09 Web Filtering · 3](screenshots/03.png)

**3.** I checked the web filter events after visiting both sites. Facebook appeared as Blocked and Wikipedia as Passthrough, matching the actions I selected.

## Results

FortiGate blocked Facebook and logged Wikipedia as **Passthrough**. This showed how Monitor let me record a visit while still allowing access.
