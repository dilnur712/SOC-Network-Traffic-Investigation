# SOC Incident Investigation Report
**Case:** INC-2026-001 | **Environment:** NorthStar Technologies (fictional training lab)  
**Analysis date:** December 19, 2026 | **Event date:** December 18, 2026 (UTC)  
**Recommended triage priority:** High — suspicious successful authentication, with impact not fully established.

## Executive summary

The investigation correlated Wireshark packet evidence with DNS, web, authentication and network connection logs. An example external client, 203.0.113.77, generated 12 failed authentication attempts against the account alex in 44 seconds, then successfully authenticated 15 seconds after the final failure. A subsequent request for /admin/payroll was denied (HTTP 403).

Separately, Alex's workstation resolved update-office.example to 198.51.100.42 and established an HTTP connection one minute later. The connection included a synthetic telemetry POST. No sensitive documents or credentials were observed in that specific outbound conversation. The two activities may be related, but the evidence does not establish that a single attacker caused both. Successful authentication is confirmed in the simulated logs; unauthorized account use is strongly suspected, not independently verified.

## Scope and methodology

- Phase 2 synthetic packet capture: 119 packets.
- Four matching CSV sources: DNSLogs (4 records), WebLogs (19 records), AuthLogs (14 records) and NetworkLogs (5 records).
- Wireshark: basic and compound display filters, DNS queries and responses, TCP and HTTP inspection, Follow TCP Stream.
- KQL: count, summarize, countif, minif/maxif, time arithmetic, projection and inner joins on RequestID or source/destination IP.
- In the student's Azure Data Explorer import, a CSV header apparently became an extra AuthLogs row. The analytical queries exclude non-event results and the correct dataset contains 14 events.

## Incident timeline

All times UTC, 2026-12-18. AuthLogs timestamps are 40 ms after corresponding HTTP request timestamps in the simulated data.

| Time | Event | Evidence |
|---|---|---|
| 14:05:00 | Alex (192.168.10.25) queries update-office.example, resolves to 198.51.100.42 | DNSLogs transaction 3 |
| 14:06:00 | TCP connection to external server on port 80 begins | NetworkLogs C03 |
| 14:06:01 | GET /update | WebLogs NS-003, PCAP frame 32 |
| 14:07:00 | POST /telemetry; server accepts training event | NS-004, frames 36/38 |
| 14:08:06.040 | Alex's workstation authenticates successfully | AuthLogs NS-005 |
| 14:10:01.040 | First failed authentication from 203.0.113.77 | NS-006, frames 60/62 |
| 14:10:45.040 | Twelfth failed authentication | NS-017, frames 104/106 |
| 14:11:00.040 | Suspicious successful login | NS-018, frames 108/110 |
| 14:11:20 | GET /admin/payroll denied with 403 | NS-019, frames 112/114 |

## Packet and log findings

| Metric | Value |
|---|---:|
| Total packets | 119 |
| DNS packets | 8 |
| HTTP message packets | 38 |
| GET / POST requests | 4 / 15 |
| HTTP 200 / 401 / 403 responses | 6 / 12 / 1 |
| Login requests | 14 |
| Authentication failures / successes | 12 / 2 |
| Suspicious source: failures / successes | 12 / 1 |
| Last failure to suspicious success | 15 seconds |
| External HTTP connection: bytes sent / received | 387 / 261 |

### Authentication and attempted resource access

The suspicious source repeatedly sent POST /login requests with synthetic invalid tokens. AuthLogs and WebLogs were matched via RequestID; the 13 suspicious login events corresponded to 12 HTTP 401 responses and 1 HTTP 200 response. The body of the final login response states “Training login accepted” and the matching AuthLogs record reports Success.

The same TCP connection then issued GET /admin/payroll (request NS-019). HTTP 403 and the response body “Access denied” show this particular request was refused. No audit log or broader filesystem evidence is available to establish whether the account accessed other sensitive resources.

### External traffic and data exfiltration assessment

The DNS response and subsequent network connection were correlated by source IP, resolved/destination IP and time. The external connection C03 contained GET /update and POST /telemetry. The latter's X-Request-ID is NS-004; its application body is:

```text
device=TRAINING-PC&event=update_check&sample=synthetic
```

The server returned HTTP 200 OK with “Training event received”. NetworkLogs records 387 sent and 261 received application-payload bytes, including HTTP headers; these are not document sizes. This demonstrates telemetry transmission, but does not establish unauthorized exfiltration of sensitive information.

### Assessment and confidence

| Finding | Assessment |
|---|---|
| Password-guessing pattern | High confidence that the pattern is suspicious; rapid repeated failures for one account followed by success |
| Authentication success | Confirmed by packet and matching AuthLogs evidence |
| Payroll access through NS-019 | Denied; confirmed |
| Telemetry transfer | Confirmed |
| Sensitive data exfiltration through C03 | Not observed in captured traffic |
| Shared cause of external telemetry and suspicious login | Unverified; different external IPs and no linking identity, credential or session evidence |

## Recommended response

1. Preserve the PCAP, logs, relevant timestamps and request IDs; record integrity hashes.
2. Notify the incident-response owner. Temporarily restrict the affected account, revoke active sessions and reset credentials according to policy; review MFA and successful-login history.
3. Investigate the suspicious source and determine whether account use was authorized. Review other authentication events, endpoint activity and resource audit logs. Restrict suspicious sources where appropriate under approved policy.
4. Review the telemetry destination against approved services and inspect endpoint/browser activity. Validate whether the transfer was authorized; do not assume that DNS resolution or an external address alone is proof of malware.
5. Review access controls for the payroll service, identify other attempted or successful resource access, and verify after containment that legitimate users can work normally.
6. Recommend HTTPS for production authentication, rate limiting and time-bounded detection of repeated failed logins followed by success.

## Limitations and closure

This is a synthetic incident investigation, not a real response operation. There are no independent endpoint, VPN, identity-provider, filesystem or resource audit logs. There is no TLS decryption or evidence of sudo use. A denied request does not prove that all other access was prevented. The two suspicious activities cannot be causally connected from the supplied data. Recommended action items are not claimed as completed. The investigation exercise is complete; a real incident would remain open pending containment verification, scope assessment and authorization review.

## Evidence references

- `../packet-captures/SOC-Day2-Web-Auth.pcap`
- `../logs/DNSLogs.csv`
- `../logs/WebLogs.csv`
- `../logs/AuthLogs.csv`
- `../logs/NetworkLogs.csv`
- `../kql/` — reproducible lab queries
- `../wireshark/display-filters.md` — display-filter and stream guide

PCAP SHA-256: `9bdc0c491a318558783b5e79671fb276759497344536376b58155d7473a922ff`.
