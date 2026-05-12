# Full Analysis — Bandook RAT C2 Traffic

## Environment

- Tool: Wireshark
- PCAP: 2023-08-01-Bandook-infection-traffic.pcap
- Source: malware-traffic-analysis.net/2023/08/01/index.html
- Total packets: 2,038

---

## What is Bandook?

Bandook is a commercial Remote Access Trojan (RAT) sold on underground markets.
It gives attackers full control over an infected machine — keylogging, screenshots,
file access, and remote command execution. It communicates over raw TCP using a
proprietary base64-encoded protocol, making it harder to detect with
signature-based rules tuned to HTTP or other standard protocols.

This PCAP was carved — meaning it contains only the C2 traffic, no infection
delivery. Every packet in this file is malicious.

---

## Step 1 — Protocol Hierarchy

![Protocol Hierarchy](screenshots/01-protocol-hierarchy.png)

**Finding:** TCP accounts for 99.9% of traffic. DNS is 0.1% (2 packets only).
Zero HTTP, FTP, SMTP, or any application-layer protocol.

**Why it matters:** A host generating sustained TCP traffic with no recognisable
application protocol is an immediate red flag. Legitimate traffic almost always
shows HTTP/HTTPS. The absence here confirms this is not normal browsing or
application activity.

---

## Step 2 — TCP Conversations

![TCP Conversations](screenshots/02-tcp-conversations.png)

**Finding:** Five TCP sessions, all between `10.8.1.101` and two external IPs
— `185.10.68.52` and `185.10.68.127` — all on port 6591.

| Session | Bytes | Duration |
|---------|-------|----------|
| 10.8.1.101 → 185.10.68.52 | 9 KB | 2220s |
| 10.8.1.101 → 185.10.68.52 | 1 MB | 3.5s |
| 10.8.1.101 → 185.10.68.127 | 30 KB | 8091s |
| 10.8.1.101 → 185.10.68.127 | 473 bytes | 1.3s |
| 10.8.1.101 → 185.10.68.127 | 1 KB | 3.7s |

Port 6591 is non-standard. Malware uses non-standard ports to avoid
detection rules tuned to common service ports (80, 443, 22).

---

## Step 3 — DNS Query (vrunabo.su)

![DNS Query](screenshots/03-dns-query-vrunabo.png)

**Finding:** At `19:16:32 UTC`, infected host `10.8.1.101` sent a DNS A query
for `vrunabo.su` to local DNS server `10.8.1.1`.

**Why .su matters:** The `.su` TLD (originally assigned to the Soviet Union,
now defunct) is heavily abused by cybercriminals due to minimal takedown
cooperation from the registry. A DNS query to a `.su` domain is a strong
indicator of malicious activity in enterprise environments.

---

## Step 4 — DNS Response

![DNS Response](screenshots/04-dns-response-resolved.png)

**Finding:** DNS server responded with `vrunabo.su → 185.10.68.127`.

This is the pivot point — the malware used a domain name instead of a
hardcoded IP for C2 #2. This allows the operator to update the DNS record
and point to new infrastructure without recompiling the malware binary.

---

## Step 5 — C2 #1 TCP Stream (185.10.68.52)

![C2 #1 TCP Stream](screenshots/05-c2-1-tcp-stream.png)

**Finding:** Raw encoded payload — random ASCII characters with no readable
structure. This is Bandook's proprietary C2 protocol over raw TCP.

**Key observation:** The first SYN to this IP was at `18:39:23 UTC` — **37 minutes
before the DNS query for vrunabo.su**. This means `185.10.68.52` was hardcoded
in the malware binary. The malware already knew this IP without needing DNS.

C2 #1 handled approximately 1 MB of data — indicating this was the primary
channel for active RAT communication (command execution, data exfiltration).

---

## Step 6 — C2 #2 TCP Stream (185.10.68.127)

![C2 #2 TCP Stream](screenshots/06-c2-2-tcp-stream-base64.png)

**Finding:** Base64-encoded payload with `&&` delimiters between command blocks.
Pattern: `pXqIPDjvAlCc...==&&rm6NPC/oCw==`

The `=` and `==` padding confirms base64 encoding. The `&&` characters are
Bandook's custom packet delimiters within the TCP stream — separating individual
C2 commands and responses.

C2 #2 handled only 32 KB — consistent with a backup/secondary C2 role,
likely used for check-ins or failover when C2 #1 was unreachable.

---

## Step 7 — Endpoints Summary

![Endpoints Summary](screenshots/07-endpoints-ipv4.png)

All four actors in this infection:

| IP | Role | Packets | Bytes |
|----|------|---------|-------|
| `10.8.1.1` | Local DNS server | 2 | 156 bytes |
| `10.8.1.101` | Infected host | 2,038 | 2 MB |
| `185.10.68.52` | C2 server #1 (hardcoded) | 1,601 | 1 MB |
| `185.10.68.127` | C2 server #2 (via DNS) | 435 | 32 KB |

---

## Step 8 — Absence of Legitimate Protocols

![Absence of Legitimate Protocols](screenshots/08-http-filter-empty.png)
![Absence of Legitimate Protocols](screenshots/09-ftp-filter-empty.png)
![Absence of Legitimate Protocols](screenshots/10-smtp-filter-empty.png)

No HTTP, FTP, or SMTP traffic exists in this capture. This confirms the
PCAP contains only C2 communication — no legitimate application activity
mixed in. Every packet is part of the malware's command and control channel.

---

## Step 9 — Attack Timeline

![Attack Timeline](screenshots/11-dns-timeline-utc.png)
![Attack Timeline](screenshots/12-first-syn-c2-1.png)
![Attack Timeline](screenshots/13-first-syn-c2-2.png)

| Time (UTC) | Event |
|------------|-------|
| `18:39:23` | First TCP SYN to C2 #1 `185.10.68.52:6591` — hardcoded IP, no DNS needed |
| `19:16:32` | DNS query for `vrunabo.su` sent to `10.8.1.1` |
| `19:16:32` | DNS response — `vrunabo.su` resolves to `185.10.68.127` |
| `19:16:32` | First TCP SYN to C2 #2 `185.10.68.127:6591` |
| `20:45:26` | Additional reconnections to C2 #2 (beaconing behaviour) |

The 37-minute gap between C2 #1 contact and DNS activity confirms dual
C2 architecture: primary hardcoded IP + secondary domain-based server.

---

## Conclusion

This PCAP demonstrates a fully operational Bandook RAT C2 session with:
- Dual C2 infrastructure for redundancy
- Custom base64-encoded proprietary protocol
- Non-standard port (6591) to evade signature detection
- Domain-based C2 (#2) for operational resilience
- Hardcoded IP C2 (#1) as primary high-bandwidth channel

Blocking the domain `vrunabo.su` alone is insufficient for defence.
Both IPs must be blocked at the firewall level, and outbound TCP to
non-standard ports should be alerted on in the SIEM.
