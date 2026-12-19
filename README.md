# SOC Network Traffic & Authentication Investigation

A hands-on, simulated SOC investigation using Wireshark and Kusto Query Language (KQL) in Azure Data Explorer. The exercise investigates suspicious authentication, DNS resolution, HTTP requests, resource access and potential data exfiltration.

## Findings at a glance

| Finding | Evidence |
|---|---|
| Capture scope | 119 packets; 38 HTTP message packets (19 requests and 19 responses) |
| Authentication | 12 failed attempts from 203.0.113.77 against alex, then 1 successful login 15 seconds after the last failure |
| Resource access | GET /admin/payroll returned HTTP 403 Forbidden |
| External communication | Alex's workstation resolved update-office.example to 198.51.100.42, connected one minute later and submitted synthetic telemetry |
| Exfiltration | No sensitive data transfer observed in the captured external conversation; broader impact remains unverified |

## Lab architecture

```mermaid
flowchart LR
  A["Alex workstation<br/>192.168.10.25"]
  D["DNS server<br/>192.168.10.10"]
  W["Internal portal<br/>192.168.10.20"]
  S["Authentication service<br/>192.168.10.30"]
  E["Example external server<br/>198.51.100.42"]
  R["Suspicious example client<br/>203.0.113.77"]
  A --> D
  A --> W
  A --> S
  A --> E
  R --> S
```

## Reproduce the investigation

1. Open the included PCAP in Wireshark. Use [the display-filter guide](wireshark/display-filters.md) to isolate DNS, TCP, HTTP requests and responses. Follow the relevant TCP streams.
2. In Azure Data Explorer, import each CSV into a table named after its filename (excluding .csv). Skip the header row. Use [the table schema guide](logs/schema.md) for correct data types.
3. Run each query individually from the [KQL folder](kql/), beginning with authentication analysis, then authentication-to-web and DNS-to-network correlation.
4. Compare results with the [final incident report](reports/SOC-Incident-Report.md).
5. Add your own screenshots of Wireshark and Azure Data Explorer results to the screenshots folder (optional checklist included).

## Repository structure

```text
packet-captures/   Phase 2 synthetic PCAP
logs/              Four matching CSV log sources and schema guide
wireshark/         Display filters and stream analysis
kql/               Reusable lab detection and correlation queries
reports/           Final incident report
screenshots/       Checklist for analyst screenshots
```

## Skills demonstrated

- Network packet inspection, source/destination filtering, DNS resolution, TCP handshake and stream analysis.
- HTTP GET/POST, status codes, request IDs and payload interpretation.
- KQL filtering, aggregation, conditional counts, timestamp arithmetic and inner joins across logs.
- Evidence-based incident triage, impact assessment and recommended containment.

## Scope and limitations

All data are synthetic and all external addresses are documentation-range examples. The project is educational, not evidence of an incident at a real organization. No investigation actions were performed against real systems. No containment was actually executed. The included capture covers Phase 2; the separate 20-packet introductory capture can be added if desired. The lab uses plaintext HTTP and simulated authentication tokens; it does not demonstrate decryption of TLS or collection of real credentials. The KQL queries are written for this small dataset, not production-ready detection rules.
