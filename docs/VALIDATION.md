# Network validation record

**Status: NOT RUN.** This file supplies a procedure and expected outcomes; it contains no fabricated pass results.

## Test metadata

| Field | Value |
|---|---|
| Tested repository commit | Not recorded |
| Packet Tracer version | Not recorded |
| Test date / operator | Not recorded |
| Saved simulation copy | Not recorded |

## Address and device inventory

Populate these fields directly from the simulation. The conceptual diagram is not an addressing specification.

| Site | Device/model | Interface | IP/prefix | Peer or gateway | NAT role / service |
|---|---|---|---|---|---|
| ISP core | To inspect | To inspect | To inspect | To inspect | OSPF |
| HQ / Branch A | To inspect | To inspect | To inspect | To inspect | PAT / published services |
| Branch B | To inspect | To inspect | To inspect | To inspect | Local DHCP / DNS |
| Branch C | To inspect | To inspect | To inspect | To inspect | Local DHCP / DNS |

Add one row per interface/server. Record VLAN IDs only if VLANs actually exist in the .pkt file.

## Tests

| ID | Procedure | Expected outcome | Result |
|---|---|---|---|
| T01 | Open the project; inventory devices and links | File opens; inventory reflects actual topology | NOT RUN |
| T02 | Inspect router interface states and endpoint settings | Used interfaces and address/mask assignments agree | NOT RUN |
| T03 | Obtain/renew a DHCP lease at each branch | Address, gateway and DNS match that branch's pool | NOT RUN |
| T04 | Ping the local gateway from a client at each site | Local connectivity after startup/ARP convergence | NOT RUN |
| T05 | Inspect OSPF neighbors and route tables on the three core routers | Intended neighbors form and intended routes appear | NOT RUN |
| T06 | Test HQ ↔ B, HQ ↔ C, and B ↔ C using permitted, routable endpoints | Traffic follows the documented routing/NAT/ACL policy | NOT RUN |
| T07 | Resolve www.globalsecure.com at each branch | Correct lab DNS answer; no reliance on public Internet DNS | NOT RUN |
| T08 | Open http://www.globalsecure.com in each simulated client browser | Intended HQ lab page loads over HTTP | NOT RUN |
| T09 | Generate outbound branch traffic; inspect NAT tables | Expected inside-to-outside translation appears | NOT RUN |
| T10 | Inspect HQ forwarding and test HTTP/DNS from another branch | Rules match intended public IP and internal services | NOT RUN |
| T11 | On the saved copy, disconnect one active core link; repeat traffic checks | Alternate route converges; record failures and recovery time | NOT RUN |
| T12 | Restore the link; recheck routes and services | Original/valid routing returns and services remain reachable | NOT RUN |
| T13 | Inspect ACL rules/attachments and try an explicitly disallowed flow | Traffic is denied only if a documented filtering policy exists | NOT RUN |

T06 is not a demand that every private client be reachable from every other site: PAT, routing, and ACL policy may intentionally prevent that. Record the exact source/destination, expected policy, and observed outcome.

For T11, use the simulation time and event list to record disruption/recovery. A single successful failover demonstration is not an annual availability measurement.

## Evidence to retain

For each completed test, record:

- Source device, destination IP/name, and protocol.
- Exact command or GUI action.
- Observed output, packet counts, and timing where applicable.
- PASS / FAIL / NOT SUPPORTED, with the expected policy.
- Any configuration change and the result after repeating the test.

Suggested future evidence filenames: docs/evidence/t05-ospf.txt, docs/evidence/t08-hq-web.png, and docs/evidence/t11-failover.txt. These files are not yet supplied.

Capture actual Packet Tracer screenshots only after running the relevant action. Do not use the reconstructed SVG as evidence of successful connectivity.
