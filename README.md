# Budget Office of the Federation - Enterprise LAN Infrastructure

![Networking](https://img.shields.io/badge/Networking-Enterprise_LAN-blue)
![Switching](https://img.shields.io/badge/Technology-Routing_and_Switching-green)
![Infrastructure](https://img.shields.io/badge/Infrastructure-Structured_Cabling-orange)
![Project](https://img.shields.io/badge/Original_Project-2018--2019-blue)
![Documentation](https://img.shields.io/badge/Documentation-2026-green)
![Validation](https://img.shields.io/badge/Reference_Validation-Pending-yellow)

## 1. Project Overview

This repository documents an enterprise Local Area Network
(LAN) infrastructure implementation and upgrade undertaken
for the Budget Office of the Federation, Nigeria, through
Heritage Worldwide Synergy Ltd between 2018 and 2019.

The project focused on implementing and upgrading enterprise
network infrastructure to support organisational connectivity
and reliable communication.

This repository presents reconstructed technical reference
materials based on the original commercial engineering project.

## 2. Project Information

| Item | Description |
|---|---|
| Client | Budget Office of the Federation, Nigeria |
| Implementation Company | Heritage Worldwide Synergy Ltd |
| Engineering Role | Lead Network Engineer |
| Original Project Period | 2018-2019 |
| Portfolio Documentation | 2026 |
| Project Type | Enterprise LAN Infrastructure |
| Reference Architecture | Hierarchical Network Design |
| Engineering Focus | Network Infrastructure Implementation |

## 3. Project Objectives

- Implement reliable enterprise LAN infrastructure.
- Improve organisational network connectivity.
- Support efficient access to network resources.
- Improve physical network infrastructure.
- Provide a scalable network architecture.
- Improve network maintainability.
- Support secure network communication.
- Reduce infrastructure-related connectivity issues.

## 4. Reference Network Architecture

```mermaid
flowchart TD
    ISP["Internet Service Provider"]
    FW["Enterprise Router / Firewall"]
    CORE["Layer 3 Core Switch"]

    ISP --> FW
    FW --> CORE

    CORE --> SW1["Access Switch 1"]
    CORE --> SW2["Access Switch 2"]
    CORE --> SW3["Access Switch 3"]
    CORE --> SRV["Server Network"]

    SW1 --> ADM["Administration VLAN"]
    SW2 --> FIN["Finance VLAN"]
    SW3 --> OPS["Operations VLAN"]
    SW3 --> AP["Wireless Access Point"]
    AP --> WLAN["Wireless Clients"]
```

The architecture is a reconstructed enterprise reference
design rather than the original production network diagram.

Department names, equipment quantities, server infrastructure
and wireless connectivity are illustrative.

## 5. Reference VLAN and IP Addressing Scheme

| VLAN | Name | Subnet | Gateway |
|---|---|---|---|
| 10 | Administration | 10.60.10.0/24 | 10.60.10.1 |
| 20 | Finance | 10.60.20.0/24 | 10.60.20.1 |
| 30 | Operations | 10.60.30.0/24 | 10.60.30.1 |
| 40 | Servers | 10.60.40.0/24 | 10.60.40.1 |
| 50 | Corporate Wireless | 10.60.50.0/24 | 10.60.50.1 |
| 60 | Guest Wireless | 10.60.60.0/24 | 10.60.60.1 |
| 99 | Network Management | 10.60.99.0/24 | 10.60.99.1 |
| 999 | Unused Ports | Not Routed | None |

### Reference Transit Network

| Device | Interface Address |
|---|---|
| Edge Router | 10.60.254.1/30 |
| Core Switch | 10.60.254.2/30 |

### Reference WAN Network

| Item | Address |
|---|---|
| Edge Router WAN | 203.0.113.2/30 |
| ISP Gateway | 203.0.113.1 |

All addresses are illustrative and do not represent
the original government production network.

The WAN addresses are reserved for documentation
and simulated network environments.

## 6. Reference Technologies

### Enterprise Routing

- Cisco IOS routing.
- IPv4 addressing and subnetting.
- Static routing.
- Default routing.
- Inter-VLAN routing.
- Network Address Translation.
- DHCP services.

### Enterprise Switching

- Layer 2 and Layer 3 switching.
- VLAN segmentation.
- IEEE 802.1Q trunking.
- Rapid Spanning Tree.
- Port security.
- BPDU Guard.
- Switch Virtual Interfaces.

### Network Security

- Access control lists.
- SSH device administration.
- Management VLAN isolation.
- Guest network isolation.
- Unused switch port protection.
- Secure device management.

### Physical Infrastructure

- Structured Ethernet cabling.
- Network racks and cabinets.
- Patch panels.
- RJ45 data outlets.
- Cable management.
- Network equipment installation.

### Wireless Infrastructure

- Corporate wireless connectivity.
- Guest wireless connectivity.
- VLAN-based wireless segmentation.
- Wireless access point integration.

These technologies describe the reconstructed reference
design and are not a verified historical equipment inventory.

## 7. Engineering Responsibilities

As Lead Network Engineer, my responsibilities included:

- Enterprise LAN infrastructure planning.
- Network infrastructure implementation.
- Physical network infrastructure upgrades.
- Network connectivity troubleshooting.
- Technical installation and support.
- Infrastructure implementation coordination.

## 8. Reference Equipment Register

| Device | Reference Platform | Quantity |
|---|---|---|
| Edge Router | Cisco IOS Router | 1 |
| Core Switch | Cisco Layer 3 Switch | 1 |
| Access Switches | Cisco Layer 2 Switches | 3 |
| Wireless Access Point | VLAN-capable AP | 1 |
| Server Network | Reference Server Segment | 1 |
| Patch Panels | Structured Cabling | As Required |
| Network Racks | Enterprise Network Cabinets | As Required |

The equipment register is illustrative.

Original equipment manufacturers, models and quantities
have not been confirmed.

## 9. Network Security Architecture

The reference network design incorporates:

- Departmental VLAN segmentation.
- Restricted guest network access.
- Dedicated management VLAN.
- Controlled inter-VLAN communication.
- SSH-based device management.
- Access control policies.
- Spanning Tree protection.
- Switch port security.
- Disabled unused interfaces.
- Secure administrative authentication.

Security policies must be validated before deployment.

## 10. Reference Implementation Methodology

### Phase 1 - Site Assessment

- Inspect existing infrastructure.
- Identify network connectivity requirements.
- Assess network cabinets and cable routes.
- Review existing equipment.
- Identify implementation risks.

### Phase 2 - Network Design

- Develop logical network architecture.
- Prepare VLAN and IP addressing schemes.
- Design network segmentation.
- Identify routing requirements.
- Establish management access policies.

### Phase 3 - Physical Implementation

- Install network infrastructure.
- Organise network racks.
- Install structured cabling.
- Terminate and label network connections.
- Connect network equipment.

### Phase 4 - Device Configuration

- Configure routing and switching.
- Create VLANs and trunk links.
- Configure inter-VLAN routing.
- Configure DHCP services.
- Implement access control policies.
- Configure secure device management.

### Phase 5 - Testing and Validation

- Verify physical connectivity.
- Verify VLAN membership.
- Test inter-VLAN routing.
- Verify DHCP address allocation.
- Test internet connectivity.
- Validate security restrictions.
- Review network performance.

### Phase 6 - Technical Handover

- Prepare network documentation.
- Record device configurations.
- Prepare infrastructure schedules.
- Document verification results.
- Provide maintenance recommendations.

These phases describe a reconstructed implementation
methodology rather than reproduced historical records.

## 11. Consolidated Network Configuration

[Complete Network Configuration](complete-network-configuration.cfg)

All reference device configurations are consolidated
into one file.

The file will include:

- Enterprise edge router configuration.
- Layer 3 core switch configuration.
- Three access switch configurations.
- VLAN creation and assignment.
- Inter-VLAN routing.
- IEEE 802.1Q trunk configuration.
- DHCP configuration.
- Network Address Translation.
- Static routing.
- Access control lists.
- Guest network isolation.
- SSH management.
- Spanning Tree protection.
- Switch port security.
- Wireless integration reference.
- Verification commands.

Each device section must be applied separately.

The entire consolidated file must not be applied
to a single network device.

## 12. Technical Documentation

[Technical Documentation](technical-documentation.md)

The consolidated technical documentation will cover:

- Enterprise LAN architecture.
- VLAN and subnet design.
- Routing and switching principles.
- Structured cabling implementation.
- DHCP and NAT operations.
- Network security.
- Wireless infrastructure.
- Network troubleshooting.
- Infrastructure testing.
- Quality assurance.
- Change management.
- Technical handover.

## 13. Technical Skills Demonstrated

- Enterprise network infrastructure.
- LAN architecture and implementation.
- Cisco routing and switching reference design.
- IPv4 subnetting.
- VLAN segmentation.
- Inter-VLAN routing.
- Network security.
- Structured cabling.
- Network troubleshooting.
- Technical documentation.
- Infrastructure implementation planning.

## 14. Modernisation Recommendations

Future enterprise infrastructure improvements may include:

- Cisco Catalyst 9000 series switching.
- Next-generation firewall integration.
- Software-Defined Networking.
- Network Access Control.
- IEEE 802.1X authentication.
- Wi-Fi 6 and Wi-Fi 7.
- Fibre-optic backbone infrastructure.
- Redundant core switching.
- High-availability internet connectivity.
- Centralised network monitoring.
- SNMPv3 and secure logging.
- Zero Trust network architecture.

These are modern recommendations and do not represent
the original 2018-2019 implementation.

## 15. Repository Structure

```text
budget-office-enterprise-lan-infrastructure/
|
|-- README.md
|-- LICENSE
|-- complete-network-configuration.cfg
|-- technical-documentation.md
```

All device configurations are consolidated into one
file to simplify technical review and maintenance.

## 16. Portfolio Development Status

- [x] Repository creation
- [x] Project overview
- [x] Reference network architecture
- [x] Reference VLAN and IP addressing scheme
- [ ] Consolidated network configuration
- [ ] Consolidated technical documentation
- [ ] Final technical review
- [ ] Laboratory validation

## 17. Documentation Disclaimer

The original commercial engineering project was
undertaken between 2018 and 2019.

This repository was created in 2026 to document
professional engineering experience.

The network architecture, IP addresses, VLANs,
equipment models and configuration examples are
reconstructed reference materials.

No confidential government information, production
credentials or restricted infrastructure records
are included.

This repository is an independent professional
portfolio and is not an official government publication.

Laboratory validation of the reconstructed network
configurations remains pending.

## 18. Author

**Rotiba Oluwafemi David**

Lead Network Engineer

Heritage Worldwide Synergy Ltd

MSc Computer Science and Business Development

Ulster University, United Kingdom

### Professional Focus

- Enterprise Network Infrastructure
- Cisco Routing and Switching
- Network Security
- Data Centre Infrastructure
- Structured Cabling
- Cloud Infrastructure
- Network Troubleshooting
