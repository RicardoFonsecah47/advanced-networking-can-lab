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
