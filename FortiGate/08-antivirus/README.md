# Lesson 08: Antivirus

[All labs](../README.md)

## Lab objective

I wanted to verify that FortiGate could inspect an HTTPS download and identify the harmless EICAR antivirus test file.

## Network topology

My Ubuntu client sent the request through outbound policy 1. I compared the client’s TLS output with the FortiGate antivirus log.

## Apply antivirus and deep inspection

I selected both profiles on the policy that handled the download.

![08 Antivirus · 1](screenshots/01.webp)

**1.** I applied LAB-ANTIVIRUS and deep SSL inspection to the outbound policy so I could test an HTTPS download from Ubuntu.

## Separate certificate trust from file inspection

I checked where each request stopped. A certificate error alone cannot tell me whether antivirus inspected a file.

![08 Antivirus · 2](screenshots/02.webp)

**2.** I requested the EICAR test file. Curl stopped with error 60 because it could not verify the certificate issuer.

![08 Antivirus · 3](screenshots/03.webp)

**3.** I repeated the request while allowing the test to continue past the trust warning. I saw a Fortinet-issued certificate followed by a connection reset.

## Verify the antivirus action

I looked for the test filename, protocol and recorded action in the security log.

![08 Antivirus · 4](screenshots/04.webp)

**4.** I checked the antivirus log to identify the cause of the reset. FortiGate recorded EICAR_TEST_FILE over HTTPS with the action Blocked.

## Results

The first request stopped during certificate verification. The second connection reset after the HTTP request. The **EICAR_TEST_FILE** event with action **Blocked** confirmed that FortiGate blocked the test file.
