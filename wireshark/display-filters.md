# Wireshark display filter guide

Open the provided Phase 2 PCAP. Use the displayed count, not the total packet count. Apply each filter separately.

| Filter | Purpose |
|---|---|
| `ip.addr == 192.168.10.25` | Either direction involving Alex |
| `ip.src == 192.168.10.25` | Outgoing traffic from Alex |
| `ip.dst == 192.168.10.25` | Incoming traffic to Alex |
| `dns` | All DNS packets |
| `dns.flags.response == 0` | DNS queries |
| `dns.flags.response == 1` | DNS responses |
| `dns.qry.name == "update-office.example"` | DNS query and associated response |
| `dns.a == 198.51.100.42` | IPv4 answer |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | Initial SYN |
| `tcp.flags.syn == 1 && tcp.flags.ack == 1` | SYN-ACK |
| `http` | HTTP message packets |
| `http.request.method == "GET"` | GET requests |
| `http.request.method == "POST"` | POST requests |
| `http.response.code == 401` | Unauthorized responses |
| `http.response.code == 403` | Forbidden responses |
| `http.response.code == 200` | Successful HTTP responses (not necessarily authentication) |
| `ip.addr == 203.0.113.77 && ip.addr == 192.168.10.30 && http` | Suspicious login conversation |
| `ip.src == 192.168.10.25 && ip.dst == 198.51.100.42 && http.request.method == "POST"` | Outbound telemetry POST |

## Follow TCP Stream

- Filter `frame.number == 36`; select the telemetry POST packet and use Follow → TCP Stream. Record the displayed stream index and distinguish request headers, body and response.
- Filter `frame.number == 108`; follow the authentication conversation. Check the failed responses, successful authentication body, and the subsequent request denied at frame 114.
- The stream number is assigned by Wireshark. Do not confuse stream index with displayed packet count. In this capture the external telemetry stream is expected to be index 2, and suspicious auth stream index 4 (verify in your own Wireshark installation).
- DNS resolution is not proof of communication; confirm TCP and HTTP separately. An empty TCP stream can still contain a successful handshake.
