# GlobalSecure Net
### Three-country enterprise WAN lab · Cisco Packet Tracer

A Data Communication and Networks project covering a three-router ISP backbone, headquarters, two regional branches, OSPF routing, address translation, and branch network services.

**Project contributors:** Tanzeel Hussain and Muhammad Daniyal, as credited in the original presentation.

[Download Packet Tracer project](./DCN-LAB-Project.pkt) · [Download presentation](./GlobalSecure%20Net.pptx) · [Setup guide](./docs/SETUP.md) · [Validation checklist](./docs/VALIDATION.md)

![GlobalSecure Net conceptual topology reconstructed from the presentation](./assets/topology-overview.svg)

> **Evidence status:** The diagram reconstructs the architecture described in the presentation. It is not a Packet Tracer screenshot. The binary simulation has not been opened or executed during this documentation review. Actual device configuration, IP addressing, connectivity, and failover remain unverified.

## Architecture

| Layer / site | Design described in the presentation |
|---|---|
| ISP backbone | Three Cisco ISR 4331 routers in a triangular mesh; OSPF area 0 |
| Branch A — headquarters | Gateway router, switch, clients, and a server farm providing HTTP, DNS, and DHCP |
| Branch B and Branch C | Regional office networks with local DHCP and DNS services |
| WAN access | GigabitEthernet / Metro-E links described for regional branches |
| Address translation | PAT for outbound traffic; HQ static NAT / port forwarding for services |
| HQ application | www.globalsecure.com; HTTP TCP 80 and DNS UDP 53 forwarding described in the slides |

Router labels and branch attachments in the illustration are conceptual. Exact names, interfaces, network prefixes, VLANs, and NAT addresses have not been extracted from the simulation. No invented addressing plan is presented as existing configuration.

## Get started

1. Install Cisco Packet Tracer from [Cisco Networking Academy](https://www.netacad.com/cisco-packet-tracer). The original slides reference **Packet Tracer 8.x**; the exact authoring version is not recorded.
2. Download the repository ZIP, or clone it:

   ```bash
   git clone https://github.com/Tanzeel0Hussain/DCN-Final-Project.git
   cd DCN-Final-Project
   ```

3. In Packet Tracer, select **File → Open** and choose **DCN-LAB-Project.pkt**.
4. Inspect the logical workspace and let the simulated links/protocols converge.
5. Follow the [setup guide](./docs/SETUP.md) and record results using the [validation checklist](./docs/VALIDATION.md).

The .pkt file requires Packet Tracer; GitHub cannot run it as a browser demo. The presentation can be downloaded and opened with PowerPoint or another compatible presentation viewer.

## What the lab demonstrates

- Enterprise WAN organization across three sites.
- OSPF-based route selection and redundant core paths.
- Outbound PAT and inbound HQ service publication.
- Local DHCP allocation and DNS-based application access.
- A structured approach to connectivity and failover verification.

These are the documented design goals, not a claim that every configuration has passed validation.

## Security scope

- NAT/PAT performs address translation; it does **not** establish a firewall policy or Zero Trust architecture.
- HTTP on TCP 80 is **unencrypted**. NAT forwarding does not make HTTP confidential.
- An OSPF mesh provides alternate paths, but a **99.9% uptime guarantee** cannot be established from topology alone.
- VPN integration and firewall deployment are **future work**, not completed controls.
- Ping success, DNS resolution, HTTP access, and failover must be supported by recorded tests.

## Repository contents

| File | Purpose |
|---|---|
| DCN-LAB-Project.pkt | Original binary simulation |
| GlobalSecure Net.pptx | Six-slide project presentation, with unsupported outcome claims corrected |
| assets/topology-overview.svg | Reconstructed, scalable architecture illustration |
| docs/SETUP.md | Opening, inspection, and troubleshooting instructions |
| docs/VALIDATION.md | Address inventory template and reproducible verification checklist |
| docs/REVIEW.md | Review scope, corrections, and remaining verification work |

## Next milestone

Complete the device/address inventory, save actual CLI output and simulation screenshots, and execute the validation checklist. Until that happens, this repository should be described as a **documented network lab awaiting runtime verification**.

No license file is currently supplied. Contributor agreement is needed before assigning a license to the shared project.
