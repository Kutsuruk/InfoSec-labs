# Phase 1: Network Traffic Capture & Analysis

## Lab: DNS, TCP, and TLS

**Status:** Completed for the scope described below. The TLS Certificate handshake message was not decoded by Wireshark and is documented as a limitation.

## Objective

Observe DNS resolution and follow a public HTTPS connection from the TCP three-way handshake through TLS negotiation to encrypted application data.

## Environment and Scope

- **System:** macOS on Apple Silicon
- **Capture interface:** `en0` (Wi-Fi)
- **Tools:** `dig`, Wireshark
- **Target:** `www.youtube.com`
- **Data handling:** Only reviewed, redacted screenshots are included. Raw packet captures are not published.

## 1. DNS Queries

Queried A, AAAA, and CNAME records and ran a `dig +trace` query:

```bash
dig www.youtube.com A
dig www.youtube.com AAAA
dig www.youtube.com CNAME
dig www.youtube.com +trace
```

### Observations

- The A query returned multiple IPv4 addresses.
- The AAAA query returned multiple IPv6 addresses.
- The direct CNAME query returned `NOERROR` with no answer records. This means no CNAME was returned for the queried name in that response.
- In the inspected A response, the selected record had a TTL of 31 seconds and the DNS response time was about 16.4 ms. DNS answers and TTLs can change over time.
- The saved `+trace` screenshot shows a response from the configured resolver; it does not show a complete root-to-authoritative delegation trace.

### DNS Evidence

- [A record query](screenshots/dns-youtube-a-record-redacted.png)
- [A record response details, including TTL](screenshots/dns-youtube-a-response-details.png)
- [AAAA record query](screenshots/dns-youtube-aaaa-record-redacted.png)
- [CNAME query](screenshots/dns-youtube-cname-record-redacted.png)
- [dig +trace output](screenshots/dns-youtube-trace-redacted.png)

## 2. TCP Three-Way Handshake

In Wireshark, isolated one TCP stream to the HTTPS endpoint on port `443`. The capture showed the expected sequence:

1. Client → server: `SYN` (with ECN capability flags `ECE` and `CWR`)
2. Server → client: `SYN, ACK`
3. Client → server: `ACK`

The `ECE` and `CWR` flags in the initial SYN indicate an attempt to negotiate ECN support; they do not mean the handshake failed.

### TCP Evidence

- [TCP handshake for the HTTPS stream](screenshots/tcp-https-three-way-handshake-redacted.png)

## 3. TLS Handshake and Encrypted Data

The same connection showed:

- **ClientHello:** SNI was `www.youtube.com`; the client advertised support for TLS 1.3.
- **ServerHello:** TLS 1.3 was selected, with cipher suite `TLS_CHACHA20_POLY1305_SHA256` and key share `x25519`.
- **Application Data:** TLS 1.3 application-data records were visible. Their contents were encrypted and were not readable in the packet capture.

Wireshark displays `TLS 1.2` in some legacy version fields in the ClientHello and ServerHello. For this exchange, the `supported_versions` extension in ServerHello identifies TLS 1.3 as the selected version.

### TLS Evidence

- [ClientHello](screenshots/tls-clienthello-youtube-redacted.png)
- [ServerHello](screenshots/tls-serverhello-youtube-redacted.png)

## Certificate Message Limitation

The display filter `tls.handshake.type == 11` did not show a Certificate packet. This is expected for a TLS 1.3 capture without session secrets: the server's certificate message is sent after ServerHello and is encrypted, so Wireshark cannot identify it as a separate Certificate handshake message from the capture alone.

This result does **not** mean that the server omitted its certificate. The certificate was simply not decoded in this lab capture. No certificate-chain inspection is claimed in this report.

## Summary

This lab followed a public HTTPS connection through DNS resolution, a complete TCP handshake, TLS 1.3 ClientHello and ServerHello, and encrypted TLS application data. DNS record details and handshake parameters were documented using sanitized screenshots. The TLS 1.3 certificate message could not be inspected in Wireshark without session secrets.
