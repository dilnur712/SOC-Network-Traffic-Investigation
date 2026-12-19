# Azure Data Explorer table schemas

Import each CSV with the first row treated as column headers. Use the exact names below. If automatic inference does not assign the types correctly, adjust the mapping before importing. For existing tables, verify the schema before importing again to avoid duplicate rows. All times UTC. Each field is string unless another type is shown.

| Table | Fields in CSV order |
|---|---|
| AuthLogs | TimeGenerated (datetime), SourceIP, DestinationIP, User, Result, Service, RequestID |
| DNSLogs | TimeGenerated (datetime), SourceIP, DNSServer, Domain, ResolvedIP, QueryType, Result, TransactionID (long) |
| WebLogs | TimeGenerated (datetime), SourceIP, DestinationIP, DestinationPort (long), Host, Method, Path, StatusCode (long), RequestID, ConnectionID |
| NetworkLogs | TimeGenerated (datetime), EndTime (datetime), SourceIP, DestinationIP, SourcePort (long), DestinationPort (long), Protocol, BytesSent (long), BytesReceived (long), ConnectionID |

Expected raw counts: AuthLogs 14, DNSLogs 4, WebLogs 19, NetworkLogs 5. If AuthLogs contains 15 records, check `AuthLogs | where Result !in ("Failed", "Success")` for an accidentally ingested header. Do not silently delete evidence. Re-import into a clean lab table if necessary.

Network byte fields contain TCP application payload, including HTTP headers, excluding TCP/IP/Ethernet headers and ACK-only packets. RequestID links individual HTTP and auth events, while ConnectionID identifies an entire network conversation.
