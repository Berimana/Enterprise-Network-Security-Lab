# Enterprise Network Architecture & Security Lab
### Cisco Packet Tracer | Network Engineering | Infrastructure Security

> Designing, segmenting, and securing a multi-floor enterprise network through practical network engineering, Cisco infrastructure configuration, and security controls.

## Project Overview

What does it take to design a secure, scalable, and reliable network infrastructure for a growing company?

This project explores that challenge through the design and simulation of a three-floor corporate network supporting 32 employees, four functional groups and approximately 95 network endpoints.

The proposed architecture integrates departmental network segmentation, inter-VLAN routing, enterprise IP telephony, wireless connectivity, centralized services and isolated video surveillance infrastructure.

Rather than placing every device on a single network, the design applies structured segmentation and access-control policies to separate business departments, voice communications, cameras, servers, wireless clients and network management.

The network is built around a Layer-3 core switch, supported by dedicated access switches, Cisco ASA firewalls and an edge router.

**The objective:** demonstrate practical knowledge of enterprise network architecture, infrastructure configuration, network security, troubleshooting and technical documentation.

## Project at a Glance

| Component | Scope |
|---|---:|
| Corporate floors | 3 |
| Employees | 32 |
| Departments / functional groups | 4 |
| Network VLANs | 10 |
| IP phones | 34 |
| Surveillance cameras | 18 |
| Printers | 5 |
| Wireless access points | 3 |
| Core switch | 1 |
| Access switches | 3 |
| Per-floor firewalls | 3 |
| Edge router | 1 |

## Network Architecture

The infrastructure follows a collapsed-core architecture, appropriate for the scale of this simulated three-floor environment.

### Main infrastructure components

- **Core layer:** Cisco Catalyst 3560 multilayer switch handling Layer-3 routing through Switched Virtual Interfaces (SVIs).
- **Access layer:** Three Cisco Catalyst 2960 switches, one per floor, providing endpoint connectivity.
- **Security layer:** Three Cisco ASA 5506-X firewalls, designed to enforce floor-level security policies.
- **Network edge:** Cisco 2911 router providing the internet boundary and Call Manager Express services.
- **Server infrastructure:** Dedicated company server and Network Video Recorder (NVR).
- **Wireless infrastructure:** Three access points providing wireless connectivity.

### Simplified topology

```mermaid
flowchart TD
    Internet((Internet))
    Edge["Cisco 2911 Edge Router<br/>CME / Internet Gateway"]
    Core["Cisco 3560 Layer-3 Core<br/>SVIs / Inter-VLAN Routing"]
    Internet --> Edge
    Edge --> Core

    Core --> ASA1["ASA Firewall - Floor 1"]
    Core --> ASA2["ASA Firewall - Floor 2"]
    Core --> ASA3["ASA Firewall - Floor 3"]

    ASA1 --> SW1["2960 Access Switch - Floor 1"]
    ASA2 --> SW2["2960 Access Switch - Floor 2"]
    ASA3 --> SW3["2960 Access Switch - Floor 3"]

    SW1 --> L1["Direction / IT<br/>PCs / Phones / Cameras / AP"]
    SW2 --> L2["Management / Employees<br/>PCs / Phones / Cameras / AP"]
    SW3 --> L3["Employees / Common Areas<br/>PCs / Phones / Cameras / AP"]

    Core --> Servers["Server VLAN<br/>Company Server / NVR"]
```

*Conceptual architecture. See the Packet Tracer topology and interface-level configuration for the actual implementation.*

## Network Segmentation & VLAN Architecture

The network uses 10 dedicated VLANs to separate traffic according to operational responsibilities.

| VLAN | Name | Purpose | Subnet |
|---:|---|---|---|
| 10 | DIRECTION | HR and management direction | 192.168.10.0/24 |
| 20 | MANAGERS | Managers' workstations | 192.168.20.0/24 |
| 30 | EMPLOYEES | Employee workstations | 192.168.30.0/24 |
| 40 | IT | IT department | 192.168.40.0/24 |
| 50 | VOICE | IP telephony | 192.168.50.0/24 |
| 60 | PRINTERS | Network printers | 192.168.60.0/24 |
| 70 | CAMERAS | Surveillance infrastructure | 192.168.70.0/24 |
| 80 | SERVERS | Company server and NVR | 192.168.80.0/24 |
| 90 | WIFI | Wireless clients and APs | 192.168.90.0/24 |
| 99 | MGMT | Network device management | 192.168.99.0/24 |

Each VLAN has a dedicated /24 subnet and a gateway configured through the corresponding Layer-3 core SVI.

### Why segmentation matters

Network segmentation provides:

- Separation of business departments.
- Reduced broadcast-domain size.
- More granular access-control policies.
- Isolation of surveillance infrastructure.
- Separation of voice and data traffic.
- A dedicated management network.
- Better control over interdepartmental communication.

## Technical Implementation

### 1. Layer-2 Switching

Configure the access and core switching infrastructure using:

- VLAN creation and naming.
- Access-port assignments.
- IEEE 802.1Q trunking.
- Allowed VLAN lists.
- Voice VLAN configuration.
- Department-based port allocation.

### 2. Layer-3 Routing

Configure the multilayer core switch to provide:

- IP routing.
- Switched Virtual Interfaces (SVIs).
- Inter-VLAN routing.
- Default routing towards the edge router.
- Gateway configuration for all departmental subnets.

### 3. DHCP Services

Configure DHCP pools for the different network segments, including:

- Network and subnet definitions.
- Default gateway assignment.
- Excluded address ranges.
- Dynamic address allocation.
- DHCP Option 150 for IP phone provisioning.

Servers, printers and other designated infrastructure devices use static addressing according to the addressing plan.

### 4. VoIP & IP Telephony

Implement Cisco Call Manager Express on the Cisco 2911 router.

The telephony environment supports 34 IP phones through:

- Dedicated voice VLAN (VLAN 50).
- DHCP-based phone addressing.
- DHCP Option 150.
- CME telephony-service configuration.
- IP phone registration.
- Extension assignment and dialing plans.

**Extension allocation:**

| Department | Extension range |
|---|---|
| Direction / HR | 1001–1004 |
| Management | 2001–2004 |
| Employees | 3001–3020 |
| IT | 4001–4004 |
| Common-area phones | 9001–9002 |

### 5. Network Security & Access Control

Security is implemented through network segmentation, access-control policies, and firewall enforcement.

**Surveillance isolation**

The camera VLAN (VLAN 70) is designed to communicate with the NVR at `192.168.80.10` while restricting access to other network destinations.

This demonstrates the principle of limiting the impact of a potentially compromised endpoint.

**Per-floor firewall architecture**

Cisco ASA firewalls are positioned between floor-level access networks and the core infrastructure.

The objective is to provide additional security boundaries and restrict unauthorized traffic between network segments.

**Additional security principles**

- Least-privilege network access.
- Department-level traffic separation.
- Dedicated management network.
- Voice and data separation.
- Defense in depth.
- Controlled inter-VLAN communication.

## Technologies & Tools

| Technology | Application |
|---|---|
| Cisco Packet Tracer | Network design and simulation |
| Cisco IOS CLI | Router and switch configuration |
| Cisco Catalyst 3560 | Layer-3 switching |
| Cisco Catalyst 2960 | Layer-2 access switching |
| Cisco ASA 5506-X | Firewall configuration |
| Cisco 2911 | Edge routing and CME |
| IEEE 802.1Q | VLAN trunking |
| IPv4 / CIDR | Addressing and subnetting |
| SVIs | Inter-VLAN routing |
| DHCP | Dynamic IP allocation |
| Access Control Lists | Traffic filtering |
| Call Manager Express | IP telephony |

## Testing & Validation

Network functionality should be demonstrated through measurable tests rather than configuration alone.

The validation plan includes:

| Test | Expected result |
|---|---|
| DHCP assignment | Devices receive addresses from their designated subnet |
| Gateway connectivity | Devices can reach their VLAN gateway |
| Inter-VLAN routing | Authorized cross-VLAN communication works |
| IP phone registration | Phones register with CME |
| Voice communication | Extensions can call one another |
| Camera isolation | Cameras reach the NVR but not restricted workstations |
| Printer connectivity | Authorized departments can reach printers |
| Server accessibility | Required company server services are reachable |
| Firewall enforcement | Configured firewall restrictions are applied |

Screenshots, command outputs, and Packet Tracer simulation evidence should accompany the final repository.

## Engineering Decisions

This project also explores why particular network architectures are selected.

**Collapsed core architecture:** A separate distribution layer is unnecessary at the scale of this simulated network.

**Layer-3 core routing:** SVIs provide inter-VLAN routing directly on the multilayer switch.

**Dedicated departmental VLANs:** Departments and infrastructure services are separated to support more granular network policies.

**Voice VLAN:** IP telephony receives a dedicated network segment rather than sharing the workstation data VLAN.

**Camera isolation:** Surveillance endpoints have restricted network access to reduce opportunities for lateral movement.

**Staged implementation:** The design is developed incrementally, testing the core and one floor before expanding to the remaining floors.

## Repository Structure

```text
enterprise-network-security-lab/
│
├── README.md
│
├── packet-tracer/
│   └── company-network.pkt
│
├── diagrams/
│   ├── network-topology.png
│   ├── physical-topology.png
│   ├── logical-topology.png
│   └── vlan-architecture.png
│
├── configurations/
│   ├── edge-router-config.txt
│   ├── core-switch-config.txt
│   ├── asa-floor-1.txt
│   ├── asa-floor-2.txt
│   ├── asa-floor-3.txt
│   ├── access-switch-floor-1.txt
│   ├── access-switch-floor-2.txt
│   └── access-switch-floor-3.txt
│
├── documentation/
│   ├── ip-addressing-plan.md
│   ├── vlan-segmentation.md
│   ├── voip-dialing-plan.md
│   ├── security-policies.md
│   └── testing-and-validation.md
│
└── screenshots/
    ├── topology-overview.png
    ├── vlan-configuration.png
    ├── routing-tests.png
    ├── voip-registration.png
    ├── camera-isolation.png
    └── firewall-validation.png
```

## Skills Demonstrated

**Network Engineering**
- Enterprise network design.
- Network topology planning.
- IPv4 addressing and subnetting.
- VLAN configuration and segmentation.
- Layer-2 and Layer-3 switching.
- Inter-VLAN routing.
- Trunk and access-port configuration.

**Network Security**
- Network isolation.
- Access Control Lists.
- Firewall policies.
- Defense-in-depth architecture.
- Least-privilege access design.
- Infrastructure security planning.

**Infrastructure & Systems**
- DHCP configuration.
- IP telephony.
- Cisco Call Manager Express.
- Wireless infrastructure.
- Server and NVR network integration.
- Network device management.

**Professional Engineering Practices**
- Technical documentation.
- Configuration management.
- Structured implementation.
- Network troubleshooting.
- Connectivity testing.
- Architecture justification.

## Limitations & Scope

This project is implemented as a Cisco Packet Tracer simulation.

The surveillance cameras are represented by generic or IoT endpoints because of Packet Tracer's camera-device limitations. The project demonstrates network connectivity and isolation, not actual video surveillance functionality.

The simulation is intended to demonstrate network engineering concepts and configuration practices. It is not a production deployment or a substitute for testing on physical Cisco infrastructure.

## Project Status

**Status:** [In progress / Testing / Validated]

The repository should distinguish configured components from components that have passed their validation tests. Screenshots, exported configurations, and the Packet Tracer file provide supporting evidence.

## Author

**Alain David Berimana**

Interested in cybersecurity, network infrastructure, infrastructure security and practical systems engineering.

This project reflects a hands-on approach to understanding how enterprise networks are designed, configured, segmented, secured and validated.
