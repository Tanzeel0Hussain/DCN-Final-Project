# Setup and inspection

## Requirements

- Cisco Packet Tracer desktop application. Original project slides say 8.x; exact version is unknown.
- The repository's DCN-LAB-Project.pkt file.
- Optional: a compatible PPTX viewer.

Obtain Packet Tracer through [Cisco Networking Academy](https://www.netacad.com/cisco-packet-tracer). No Python, Node.js, web server, or backend deployment is needed for this lab.

## Open the existing network

1. Download the repository using **Code → Download ZIP**, then extract it.
2. Launch Packet Tracer and use **File → Open** to open DCN-LAB-Project.pkt.
3. Keep the original file intact; save an inspection copy before changing configurations.
4. Inspect the **Logical** workspace. Record the Packet Tracer version, device names/models, links, and actual interface labels.
5. Allow link startup and routing convergence before interpreting initial failed pings.
6. Read the existing settings; do not paste guessed IP addresses or overwrite router configurations.

## Record the configuration

On each router, use the CLI and privileged EXEC mode where available:

```text
enable
show version
show ip interface brief
show running-config
show ip route
show ip ospf neighbor
show ip protocols
show ip nat statistics
show ip nat translations
show access-lists
```

Command availability varies with the simulated device/software. Record unsupported commands as **Not supported**, not as a failed network test. Do not reset credentials if a device requires a password not documented in the project.

Record actual LAN/WAN interfaces, addressing, route advertisements, NAT roles, translation rules, and ACL attachments. An empty NAT translation table before traffic is generated does not by itself mean NAT is broken.

On each client, inspect **Desktop → IP Configuration** and **Desktop → Command Prompt**. Record its IP, subnet mask, default gateway, and DNS server. On each server, inspect the enabled services and record DHCP pools, DNS records, and HTTP settings.

## Troubleshooting sequence

| Symptom | Inspect first |
|---|---|
| Project will not open | Full file download, supported Packet Tracer version; exact authoring version remains unknown |
| Red/down link | Power, cable endpoints, interface state, modules, and startup/convergence |
| Client has no address | DHCP service/pool, subnet, available leases, and relay configuration if the design uses relay |
| Gateway unreachable | Client IP/mask/gateway, local switch path, and gateway interface |
| Remote network unreachable | Route table on both ends, OSPF neighbors, return route, and ACLs |
| IP works but hostname fails | Client DNS setting, DNS record, and reachability/translation of DNS service |
| Hostname resolves but HTTP fails | HTTP service, TCP 80 forwarding, routes, and ACLs |
| Failover does not work | Alternate path, OSPF participation, route changes, and link recovery |

Use the actual project addresses in tests. The slide domain www.globalsecure.com is a **lab DNS name**; do not assume it is an owned public domain or use its real Internet endpoint as proof of lab functionality.
