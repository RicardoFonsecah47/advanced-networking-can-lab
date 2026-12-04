# GitHub Copilot Design Log

## Interaction 1 — Wired endpoint requirements

### My prompt
I am designing a Campus Area Network in Cisco Packet Tracer for an Advanced Networking project. Help me calculate the required wired endpoints before choosing switches or subnets.

Building A:
- Two computer labs containing 20 and 10 computers.
- Ten other classrooms with one lecture computer each.
- Eighteen offices with one workstation and one network printer each.

Building B:
- One computer lab containing 15 computers.
- Nine other classrooms with one lecture computer each.
- Fourteen offices with one workstation and one network printer each.

Building C:
- Eight classrooms with one lecture computer each.
- Eleven offices with one workstation and one network printer each.

Each building has two floors and one switch closet per floor.

Show computers, printers, and total endpoints for each building and the campus. Explain what additional connections must be considered when sizing switches, including APs, servers, and uplinks. Do not invent a floor or departmental allocation; identify those as planning decisions.

### Copilot's recommendation
| Building | Computers | Printers | Wired endpoints |
|---|---:|---:|---:|
| A | 58 | 18 | 76 |
| B | 38 | 14 | 52 |
| C | 19 | 11 | 30 |
| Total | 115 | 43 | 158 |

Copilot recommended accounting for APs, servers, infrastructure,
uplink ports, and future growth when sizing switches. It identified
floor and departmental allocation as unresolved planning decisions.

### Decision
Accepted the endpoint calculations and port-planning guidance.
Optional devices such as phones and cameras are not currently
included in the required endpoint count.

### Technical validation
- Building A: 20 + 10 + 10 + 18 + 18 = 76 endpoints.
- Building B: 15 + 9 + 14 + 14 = 52 endpoints.
- Building C: 8 + 11 + 11 = 30 endpoints.
- Campus: 76 + 52 + 30 = 158 endpoints.

These totals match the assignment. They exclude additional
infrastructure connections and do not determine subnet sizes:
VLAN sizing requires allocating endpoints by department and purpose.
GitHub Copilot Design Log

Interaction 1 — Initial VLSM Addressing Design

Date: December 3, 2026

Prompt:

Design a VLSM IPv4 addressing plan using 10.50.0.0/16 for a three-building college campus. Building A has 76 wired endpoints, Building B has 52, and Building C has 30. Include departmental VLANs, servers, wireless clients, management, DMZ, routed backbone links, growth allowances, and subnet calculations.

Copilot Recommendation:

Copilot recommended /26 subnets for all eight departmental and functional VLANs, a /23 wireless subnet, /27 subnets for servers, management, and DMZ, and /31 point-to-point backbone links.

Decision: Modified.

Technical Reason:

Although the subnet calculations were valid, the recommendation assumed approximately 30 endpoints per department without considering the actual building requirements. It also proposed shared wireless and management subnets without explaining how they would operate across routed backbone links. I requested different subnet sizes based on estimated departmental demand and /30 backbone links for Packet Tracer compatibility.

Interaction 2 — Revised VLSM Addressing Design

Date: December 3, 2026

Prompt:

Revise the addressing plan using building-specific departmental endpoint estimates, approximately 25% growth, appropriately sized VLSM subnets, /30 backbone links, a /28 DMZ, separate wireless and management subnets per building, and firewall transit networks. Verify that all subnets are non-overlapping.

Copilot Recommendation:

Copilot produced a revised addressing plan using /26, /27, /29, /28, /24, and /30 subnets. It included host-bit calculations, subnet masks, gateways, usable host ranges, broadcast addresses, and non-overlap verification.

Decision: Accepted with modifications.

Technical Reason:

The revised subnet calculations were correct and reflected the proposed departmental endpoint distribution. However, Copilot changed the existing departmental VLAN IDs. I retained VLANs 10 through 80 to remain consistent with the existing Packet Tracer configuration. I also expanded the IT Sandbox from /29 to /28 to provide additional growth capacity. This modification does not cause overlapping networks.

The common wireless SSID will be maintained across the campus, with separate routed wireless subnets for each building. Seamless IP session roaming is not assumed.

The simulated external ISP addressing will be planned separately.

Validation:

The proposed internal subnet boundaries, host capacities, gateway addresses, and non-overlapping address ranges were reviewed before implementation. Packet Tracer connectivity testing will be performed during the implementation phase.
