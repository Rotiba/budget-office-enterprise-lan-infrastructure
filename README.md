# Budget Office of the Federation - Enterprise LAN Infrastructure

![Cisco](https://img.shields.io/badge/Vendor-Cisco-blue)
![Firewall](https://img.shields.io/badge/Firewall-ASA_5510-red)
![Switching](https://img.shields.io/badge/Switching-Catalyst_2960-blue)
![Wireless](https://img.shields.io/badge/Wireless-Cisco_AP-green)
![Cabling](https://img.shields.io/badge/Cabling-Cat6e-orange)
![Project](https://img.shields.io/badge/Project-2018--2019-blue)
![Validation](https://img.shields.io/badge/Lab_Validation-Pending-yellow)

## 1. Project Overview

This repository documents an enterprise Local Area Network
(LAN) infrastructure implementation and upgrade undertaken
for the Budget Office of the Federation, Nigeria, through
Heritage Worldwide Synergy Ltd between 2018 and 2019.

The project involved Cisco enterprise networking equipment,
firewall infrastructure, VLAN segmentation, wireless access
points and Cat6e structured cabling.

This repository presents a reconstructed technical reference
design based on the original commercial engineering project.

## 2. Project Information

| Item | Description |
|---|---|
| Client | Budget Office of the Federation, Nigeria |
| Implementation Company | Heritage Worldwide Synergy Ltd |
| Engineering Role | Lead Network Engineer |
| Original Project Period | 2018-2019 |
| Portfolio Documentation | 2026 |
| Project Type | Enterprise LAN Infrastructure |
| Firewall | Cisco ASA 5510 |
| Switching | Cisco Catalyst 2960 |
| Wireless | Cisco Access Points |
| Wireless Controller | Not Used |
| Structured Cabling | Cat6e, as originally designated |
| Network Segmentation | VLAN-based |

## 3. Project Objectives

- Implement reliable enterprise LAN infrastructure.
- Improve organisational network connectivity.
- Establish secure network segmentation.
- Support wired and wireless connectivity.
- Implement enterprise firewall infrastructure.
- Improve physical network infrastructure.
- Support scalable network expansion.
- Improve network maintainability.

## 4. Reference Network Architecture

```mermaid
flowchart TD
    ISP["Internet Service Provider"]
    ASA["Cisco ASA 5510 Firewall"]
    CORE["Cisco Catalyst 2960 Central Switch"]

    ISP --> ASA
    ASA -->|802.1Q Trunk| CORE

    CORE -->|Trunk| SW1["Cisco 2960 Access Switch 1"]
    CORE -->|Trunk| SW2["Cisco 2960 Access Switch 2"]
    CORE -->|Trunk| SW3["Cisco 2960 Access Switch 3"]

    SW1 --> ADM["Administration VLAN 10"]
    SW2 --> FIN["Finance VLAN 20"]
    SW3 --> OPS["Operations VLAN 30"]
    SW3 --> AP["Cisco Standalone Access Point"]
    AP --> WLAN["Wireless VLAN 50"]

    CORE --> MGMT["Management VLAN 99"]
```

The equipment types reflect the original project.

Device quantities, departmental names, interface assignments,
gateway placement and logical topology are reconstructed
reference examples.

## 5. Confirmed Equipment Register

| Equipment | Manufacturer / Model | Purpose |
|---|---|---|
| Firewall | Cisco ASA 5510 | Network security |
| Network Switches | Cisco Catalyst 2960 | Enterprise LAN switching |
| Wireless Access Points | Cisco | Wireless connectivity |
| Structured Cabling | Cat6e | Physical network connectivity |

No wireless LAN controller was used.

Exact access point models, switch variants, software versions
and equipment quantities have not been confirmed.

Cat6e is recorded as the original commercial cable designation,
not as a formal TIA cable certification.

## 6. Reference VLAN and IP Addressing Scheme

| VLAN | Name | Subnet | Gateway |
|---|---|---|---|
| 10 | Administration | 10.60.10.0/24 | 10.60.10.1 |
| 20 | Finance | 10.60.20.0/24 | 10.60.20.1 |
| 30 | Operations | 10.60.30.0/24 | 10.60.30.1 |
| 50 | Corporate Wireless | 10.60.50.0/24 | 10.60.50.1 |
| 99 | Network Management | 10.60.99.0/24 | 10.60.99.1 |
| 999 | Unused Ports | Not Routed | None |

### Reference WAN Addressing

| Device | Address |
|---|---|
| Cisco ASA Outside Interface | 203.0.113.2/30 |
| ISP Gateway | 203.0.113.1 |

All IP addresses and VLAN identifiers are illustrative.

The WAN addresses are reserved for documentation purposes.

## 7. Cisco ASA 5510 Firewall

The reconstructed firewall design demonstrates:

- Inside and outside security interfaces.
- IEEE 802.1Q VLAN subinterfaces.
- Network Address Translation (NAT).
- Port Address Translation (PAT).
- Stateful firewall inspection.
- Access Control Lists (ACLs).
- Default routing.
- Inter-VLAN security policies.
- Secure administrative access.
- Network connectivity troubleshooting.

The ASA is used as the VLAN gateway in this reference
design, while the Catalyst 2960 switches operate at Layer 2.

Configuration syntax will depend on the ASA software version.

## 8. Cisco Catalyst 2960 Switching

The reference switching infrastructure demonstrates:

- Layer 2 Ethernet switching.
- VLAN creation and assignment.
- IEEE 802.1Q trunking.
- Access port configuration.
- Rapid Per-VLAN Spanning Tree.
- BPDU Guard.
- PortFast.
- Switch port security.
- Management VLAN configuration.
- SSH device administration.
- Unused interface protection.
- MAC address table verification.

## 9. Cisco Wireless Infrastructure

The original project used Cisco wireless access points
without a dedicated wireless LAN controller.

The reconstructed wireless design assumes standalone
autonomous access point operation.

Reference configuration includes:

- Wireless SSID configuration.
- WPA2-AES wireless security.
- Wireless VLAN integration.
- Ethernet uplink configuration.
- Access point management.
- Wireless connectivity verification.
- Wireless troubleshooting.

Exact access point models and firmware remain unconfirmed.

## 10. Cat6e Structured Cabling

The physical network infrastructure included cabling
identified commercially as Cat6e.

Reference implementation documentation covers:

- Cable route planning.
- Ethernet cable installation.
- RJ45 termination.
- Patch panel termination.
- Network cabinet organisation.
- Cable labelling.
- Cable management.
- Continuity and wiremap testing.
- Ethernet connectivity verification.

Original cable certification records are not reproduced.

## 11. Engineering Responsibilities

As Lead Network Engineer, my responsibilities included:

- Enterprise LAN infrastructure planning.
- Network infrastructure implementation and upgrades.
- Cisco networking equipment installation.
- Firewall and network integration.
- VLAN-based network segmentation.
- Wireless access point integration.
- Structured cabling implementation.
- Network connectivity troubleshooting.
- Technical implementation coordination.

## 12. Network Security Design

The reconstructed security architecture includes:

- Stateful perimeter firewall protection.
- VLAN-based network segmentation.
- Controlled inter-VLAN communication.
- Restricted management access.
- Secure SSH administration.
- Wireless authentication.
- Switch port security.
- Disabled unused switch interfaces.
- Spanning Tree protection.

Security policies require laboratory validation before use.

## 13. Reference Implementation Methodology

### Phase 1 - Infrastructure Assessment

- Review existing network infrastructure.
- Identify connectivity requirements.
- Inspect network equipment and cable routes.
- Establish implementation requirements.

### Phase 2 - Physical Infrastructure

- Install structured cabling.
- Organise network cabinets.
- Terminate network connections.
- Install network switches and access points.
- Label network connections.

### Phase 3 - Firewall Implementation

- Configure ASA network interfaces.
- Configure VLAN subinterfaces.
- Implement routing and NAT.
- Configure network security policies.

### Phase 4 - Switching Implementation

- Create VLANs.
- Configure access interfaces.
- Configure trunk interfaces.
- Implement Layer 2 security.
- Configure switch management.

### Phase 5 - Wireless Implementation

- Install Cisco access points.
- Configure wireless network access.
- Integrate wireless connectivity with the LAN.
- Verify wireless client connectivity.

### Phase 6 - Testing and Handover

- Verify physical connectivity.
- Verify VLAN membership.
- Test network routing.
- Test firewall policies.
- Verify wireless connectivity.
- Document configurations.
- Prepare technical handover records.

These phases represent a reconstructed implementation
methodology rather than reproduced historical records.

## 14. Consolidated Network Configuration

[Complete Network Configuration](complete-network-configuration.cfg)

All reference device configurations are consolidated
into one file, including:

- Cisco ASA 5510 firewall.
- Cisco Catalyst 2960 central switch.
- Cisco Catalyst 2960 access switches.
- VLAN and trunk configuration.
- Firewall ACLs and NAT.
- Standalone Cisco access point reference.
- DHCP and IP addressing.
- Network management security.
- Verification and troubleshooting commands.

Each device configuration must be applied separately.

Do not apply the entire consolidated file to one device.

## 15. Technical Documentation

[Technical Documentation](technical-documentation.md)

The technical documentation covers:

- Enterprise LAN architecture.
- Cisco ASA firewall operations.
- Cisco Catalyst 2960 switching.
- VLAN and subnet design.
- Firewall routing and security.
- Wireless access point integration.
- Structured cabling.
- Network troubleshooting.
- Infrastructure testing.
- Quality assurance.
- Technical handover.

## 16. Technical Skills Demonstrated

- Enterprise network engineering.
- Cisco ASA firewall configuration.
- Cisco Catalyst switching.
- VLAN segmentation.
- IPv4 addressing and subnetting.
- IEEE 802.1Q trunking.
- Network security.
- NAT and PAT.
- Wireless network integration.
- Structured cabling.
- Network troubleshooting.
- Technical documentation.

## 17. Modernisation Recommendations

The Cisco ASA 5510 is a legacy firewall platform.

Modern infrastructure improvements may include:

- Supported next-generation firewall platforms.
- Cisco Catalyst 9000 series switches.
- Wi-Fi 6 or Wi-Fi 7 infrastructure.
- Centralised wireless management.
- Network Access Control.
- IEEE 802.1X authentication.
- Fibre-optic backbone connectivity.
- Redundant network architecture.
- Centralised network monitoring.
- SNMPv3 and secure logging.
- Zero Trust network security.

These recommendations do not represent the original
2018-2019 implementation.

## 18. Repository Structure

```text
budget-office-enterprise-lan-infrastructure/
|
|-- README.md
|-- LICENSE
|-- complete-network-configuration.cfg
|-- technical-documentation.md
```

## 19. Portfolio Development Status

- [x] Repository creation
- [x] Project overview
- [x] Confirmed equipment identification
- [x] Reference network architecture
- [x] Reference VLAN and IP addressing scheme
- [x] Consolidated network configuration
- [x] Consolidated technical documentation
- [ ] Final technical review
- [ ] Laboratory validation


## 20. Documentation Disclaimer

The original commercial engineering project was undertaken
between 2018 and 2019.

This repository was created in 2026 to document professional
network engineering experience.

The Cisco ASA 5510, Cisco Catalyst 2960 switches, Cisco
wireless access points, VLAN implementation and Cat6e
cabling are based on the original project.

IP addresses, VLAN identifiers, device quantities,
interface assignments and configuration examples are
reconstructed reference materials.

No confidential government information, production
credentials or restricted infrastructure records
are included.

This is an independent professional portfolio and
not an official government publication.

The reconstructed configurations have not yet been
laboratory validated and are not intended for direct
production deployment.

## 21. Author

**Rotiba Oluwafemi David**

Lead Network Engineer

Heritage Worldwide Synergy Ltd

MSc Computer Science and Business Development

Ulster University, United Kingdom

### Professional Focus

- Enterprise Network Infrastructure
- Cisco Routing and Switching
- Enterprise Firewall Security
- Wireless Networking
- Data Centre Infrastructure
- Structured Cabling
- Cloud Infrastructure
- Network Troubleshooting
