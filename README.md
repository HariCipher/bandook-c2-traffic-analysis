# Bandook RAT — C2 Traffic Analysis

**PCAP source:** malware-traffic-analysis.net — 2023-08-01   
**Tools:** Wireshark, tshark  
**Malware family:** Bandook RAT (commercial remote access trojan)

## Summary

Analysis of a carved PCAP containing Bandook RAT C2 traffic.
The infected host communicated with two C2 servers over raw TCP
on port 6591 using a custom base64-encoded protocol with no HTTP.
C2 #1 was hardcoded in the malware binary. C2 #2 was resolved via DNS.

## Key Findings

| Type | Value | Notes |
|------|-------|-------|
| Infected host | `10.8.1.101` | Victim machine |
| DNS server | `10.8.1.1` | Local resolver |
| C2 #1 (hardcoded) | `185.10.68.52:6591` | Primary — 1 MB transferred |
| C2 #2 (via DNS) | `185.10.68.127:6591` | Secondary — resolved via vrunabo.su |
| C2 domain | `vrunabo.su` | .su TLD abused by threat actors |
| C2 port | `6591` | Non-standard, Bandook-specific |
| Encoding | Base64 + custom delimiters (&&) | Proprietary C2 protocol |

## Notable Observations

- C2 #1 IP was hardcoded — contacted 37 minutes before any DNS activity
- C2 #2 resolved via DNS — allows operators to swap infrastructure without recompiling
- Zero HTTP, FTP, or SMTP traffic — entire PCAP is malicious C2 communication
- Base64-encoded payloads with `&&` delimiters indicate Bandook's proprietary protocol
- Two C2 servers provide redundancy — blocking one domain is insufficient

## Detection Recommendations

- Block outbound TCP to non-standard ports (6591) at the perimeter firewall
- Alert on DNS queries to `.su` TLD — heavily abused, rare in legitimate traffic
- SIEM rule: outbound TCP connections sustaining >100KB to single external IP on non-standard port

## Files

- [`analysis.md`](analysis.md) — full step-by-step Wireshark walkthrough with screenshots
- [`iocs.txt`](iocs.txt) — all IOCs in plain text

## MITRE ATT&CK Mapping

| Technique | ID | Description |
|-----------|----|-------------|
| Command and Control | T1071 | Application layer protocol abuse |
| Non-Standard Port | T1571 | C2 over port 6591 |
| Encrypted Channel | T1573 | Base64-encoded C2 protocol |
| Dynamic Resolution | T1568 | Domain used to locate C2 #2 |
