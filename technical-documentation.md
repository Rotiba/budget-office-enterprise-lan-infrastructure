# Enterprise LAN Infrastructure - Technical Documentation

## 1. Document Information

| Item | Description |
|---|---|
| Client | Budget Office of the Federation, Nigeria |
| Implementation Company | Heritage Worldwide Synergy Ltd |
| Lead Network Engineer | Rotiba Oluwafemi David |
| Original Project | 2018-2019 |
| Documentation Version | 1.0 |
| Documentation Year | 2026 |
| Document Type | Reconstructed Engineering Reference |
| Validation Status | Pending |

## 2. Executive Summary

This document presents a reconstructed technical reference
for the enterprise LAN infrastructure implementation and
upgrade undertaken for the Budget Office of the Federation
between 2018 and 2019.

The original project incorporated Cisco ASA 5510 firewall
infrastructure, Cisco Catalyst 2960 switches, Cisco wireless
access points, VLAN segmentation and Cat6e structured cabling.

The implementation supported wired and wireless enterprise
network connectivity.

## 3. Confirmed Project Technologies

- Cisco ASA 5510 firewall.
- Cisco Catalyst 2960 switches.
- Cisco wireless access points.
- Local Area Network infrastructure.
- Virtual Local Area Networks.
- Cat6e structured Ethernet cabling.
- Wireless operation without a dedicated WLC.

Exact equipment quantities, firmware versions and original
production configurations are not reproduced.

## 4. Reference Network Architecture

```mermaid
flowchart TD
    ISP["Simulated ISP"]
    ASA["Cisco ASA 5510"]
    CORE["Catalyst 2960 Central Switch"]

    ISP --> ASA
    ASA -->|802.1Q Trunk| CORE

    CORE --> SW1["2960 Access Switch 1"]
    CORE --> SW2["2960 Access Switch 2"]
    CORE --> SW3["2960 Access Switch 3"]

    SW1 --> V10["Administration VLAN 10"]
    SW2 --> V20["Finance VLAN 20"]
    SW3 --> V30["Operations VLAN 30"]
    SW3 --> AP["Standalone Cisco AP"]
    AP --> V50["Wireless VLAN 50"]

    CORE --> V99["Management VLAN 99"]
```

The architecture represents an illustrative reconstruction,
not an original production network diagram.

## 5. Logical Network Design

| VLAN | Purpose | Subnet | Gateway |
|---|---|---|---|
| 10 | Administration | 10.60.10.0/24 | 10.60.10.1 |
| 20 | Finance | 10.60.20.0/24 | 10.60.20.1 |
| 30 | Operations | 10.60.30.0/24 | 10.60.30.1 |
| 50 | Wireless | 10.60.50.0/24 | 10.60.50.1 |
| 99 | Management | 10.60.99.0/24 | 10.60.99.1 |
| 999 | Parking VLAN | None | None |

All VLAN identifiers, departmental names and IP addresses
are illustrative.

## 6. Reference Device Addressing

| Device | Management Address |
|---|---|
| ASA Management Gateway | 10.60.99.1 |
| Central Switch | 10.60.99.11 |
| Access Switch 1 | 10.60.99.12 |
| Access Switch 2 | 10.60.99.13 |
| Access Switch 3 | 10.60.99.14 |
| Standalone Access Point | 10.60.50.10 |
| ASA Outside Interface | 203.0.113.2/30 |
| Simulated ISP Gateway | 203.0.113.1 |

The WAN addresses are reserved for documentation and
require a simulated ISP environment.

## 7. Cisco ASA 5510 Firewall Architecture

The reference design uses the ASA as the perimeter
firewall and VLAN gateway.

The firewall provides:

- Stateful traffic inspection.
- Inside and outside network interfaces.
- IEEE 802.1Q VLAN subinterfaces.
- Inter-VLAN security enforcement.
- Network Address Translation.
- Port Address Translation.
- DHCP services.
- Default routing.
- Access Control Lists.
- Restricted SSH administration.

The configuration uses ASA 8.4-style syntax.

Actual software versions, licensing and supported features
must be verified before laboratory implementation.

## 8. Firewall Security Policy

| Source | Destination | Reference Policy |
|---|---|---|
| Administration | Simulated WAN | Permit |
| Finance | Simulated WAN | Permit |
| Operations | Simulated WAN | Permit |
| Wireless | Simulated WAN | Permit |
| User VLAN | Other internal VLANs | Deny |
| Management | Network administration | Restricted |
| Outside | Unsolicited inbound traffic | Deny by default |

The reference design uses inbound ACLs on user interfaces
to restrict access to other internal networks.

Stateful inspection permits appropriate return traffic
for established connections.

Management access must be tested independently.

## 9. Network Address Translation

Dynamic interface PAT allows internal network clients
to communicate through the ASA outside interface.

The reference configuration includes network objects
for each routed VLAN.

Verification commands:

```text
show nat
show xlate
show conn
show route
```

Successful operation requires a reachable simulated
upstream network.

## 10. DHCP Services

The ASA provides reference DHCP address allocation
for the four user VLANs.

| VLAN | DHCP Range |
|---|---|
| 10 | 10.60.10.100 - 10.60.10.199 |
| 20 | 10.60.20.100 - 10.60.20.199 |
| 30 | 10.60.30.100 - 10.60.30.199 |
| 50 | 10.60.50.100 - 10.60.50.199 |

Network infrastructure devices use static addressing.

The management VLAN does not have a DHCP pool in
the reference configuration.

DNS settings must be added using an approved
laboratory DNS resolver.

Verification:

```text
show dhcpd binding
```

## 11. Cisco Catalyst 2960 Switching

The Catalyst 2960 switches operate as Layer 2 devices
in the reconstructed architecture.

Reference features include:

- VLAN creation and assignment.
- Ethernet access ports.
- IEEE 802.1Q trunk ports.
- Rapid Per-VLAN Spanning Tree.
- MAC address learning.
- Management Switch Virtual Interfaces.
- SSH administration.
- Port security.
- BPDU Guard.
- PortFast.

Inter-VLAN routing is performed by the ASA rather
than by the Catalyst switches in this reference design.

## 12. VLAN and Trunk Implementation

The reference trunk links carry VLANs:

10, 20, 30, 50 and 99.

VLAN 999 is used as an unused native VLAN and
parking VLAN on the switches.

The ASA parent trunk interface has no IP address.

Verification commands:

```text
show vlan brief
show interfaces trunk
show interfaces switchport
show mac address-table
```

Native VLAN settings must be consistent between
connected switches.

## 13. Layer 2 Network Security

The reference switching design incorporates:

- Port security on workstation access ports.
- Maximum one MAC address per protected port.
- Restrict violation mode.
- BPDU Guard on endpoint ports.
- PortFast on appropriate access interfaces.
- Disabled unused interfaces.
- Dedicated switch management VLAN.
- Restricted SSH access.

The wireless access point port does not use a
single-MAC port security limit because multiple
wireless client MAC addresses may be bridged.

## 14. Spanning Tree Architecture

Rapid PVST is used in the reference design to
support loop prevention.

The central switch is intended to provide the
preferred spanning tree root.

Verification commands:

```text
show spanning-tree
show spanning-tree root
show spanning-tree vlan 10
show spanning-tree vlan 20
show spanning-tree inconsistentports
```

The original production spanning tree topology
has not been confirmed.

## 15. Standalone Cisco Wireless Infrastructure

The original implementation used Cisco access points
without a dedicated wireless LAN controller.

The reconstructed design assumes autonomous Cisco
IOS access point operation.

Reference wireless settings:

| Parameter | Value |
|---|---|
| SSID | BOF-LAB |
| Authentication | WPA2-PSK |
| Encryption | AES-CCMP |
| Wireless VLAN | 50 |
| AP Address | 10.60.50.10 |
| Default Gateway | 10.60.50.1 |
| Controller | None |
| Administration | Console only |

The access point connects to an access port
assigned to VLAN 50.

Wireless client traffic is bridged into VLAN 50.

The reference AP shares its management subnet
with wireless clients. Remote administrative
services are disabled in the example.

Wireless client isolation is not implemented.

A compatible power injector or PoE source is required.

The exact Cisco AP model and radio interface
configuration must be verified.

## 16. Structured Cabling Infrastructure

The original installation used cabling identified
commercially as Cat6e.

Reference physical implementation considerations:

- Cable route planning.
- Network cabinet installation.
- Patch panel termination.
- RJ45 data outlet termination.
- Cable labelling.
- Patch cord management.
- Separation from electrical interference.
- Cable bend radius.
- Network rack organisation.
- Equipment ventilation.

Cat6e is not a formally recognised TIA cable category.

No Cat6 or Cat6A certification is claimed without
supporting manufacturer specifications and test records.

## 17. Physical Infrastructure Testing

Recommended verification activities include:

- Cable continuity testing.
- Wiremap verification.
- Open and short circuit detection.
- Split-pair detection.
- Link speed verification.
- Duplex verification.
- Interface error monitoring.
- Cable length measurement.
- Standards-based certification where required.

Switch verification commands:

```text
show interfaces status
show interfaces counters errors
show interfaces FastEthernet0/1
```

Original cable test records are not included.

## 18. Reference Implementation Sequence

1. Conduct infrastructure assessment.
2. Prepare logical and physical network designs.
3. Install structured cabling.
4. Terminate and label network connections.
5. Install network equipment.
6. Configure ASA firewall interfaces.
7. Configure VLAN gateways and security policies.
8. Configure central and access switches.
9. Configure VLANs and trunk links.
10. Configure standalone access points.
11. Verify wired and wireless connectivity.
12. Validate firewall security policies.
13. Record configurations and test results.
14. Prepare technical handover documentation.

This sequence is a reconstructed engineering methodology.

## 19. Network Troubleshooting Guide

### No Physical Connectivity

Check:

- Ethernet cable condition.
- Patch panel connections.
- Switch port administrative status.
- Link indicators.
- Speed and duplex settings.

Commands:

```text
show interfaces status
show interfaces counters errors
```

### Incorrect VLAN Assignment

Check:

- Access port VLAN membership.
- VLAN existence.
- Trunk allowed VLAN list.
- Native VLAN consistency.

Commands:

```text
show vlan brief
show interfaces trunk
show interfaces switchport
```

### DHCP Failure

Check:

- Client VLAN membership.
- ASA subinterface status.
- DHCP pool configuration.
- Available addresses.
- DHCP packet forwarding.

Commands:

```text
show interface ip brief
show dhcpd binding
```

### External Connectivity Failure

Check:

- Client IP address.
- Default gateway.
- ASA routing table.
- NAT configuration.
- Firewall ACLs.
- Simulated ISP connectivity.
- DNS configuration.

Commands:

```text
show route
show nat
show xlate
show access-list
show conn
```

### Wireless Connectivity Failure

Check:

- Access point power.
- Ethernet uplink.
- Radio interface status.
- SSID configuration.
- WPA2 authentication.
- Wireless VLAN assignment.
- DHCP address allocation.

Commands:

```text
show dot11 associations
show interfaces
show bridge
```

### Switch Management Failure

Check:

- Management VLAN status.
- Management IP address.
- Default gateway.
- SSH configuration.
- VTY access control list.
- Management workstation connectivity.

Commands:

```text
show ip interface brief
show ip ssh
show access-lists
```

## 20. Firewall Packet-Tracer Verification

Example permitted traffic:

```text
packet-tracer input admin tcp 10.60.10.100 12345 203.0.113.1 443 detailed
```

Expected result:

Traffic permitted toward the simulated WAN,
subject to routing and firewall configuration.

Example restricted traffic:

```text
packet-tracer input admin tcp 10.60.10.100 12345 10.60.20.100 443 detailed
```

Expected result:

Traffic denied between departmental VLANs.

These are expected outcomes, not recorded test results.

## 21. Network Acceptance Test Plan

| Test | Expected Result | Status |
|---|---|---|
| Physical Ethernet connectivity | Link established | Pending |
| VLAN assignment | Correct membership | Pending |
| Trunk connectivity | Required VLANs carried | Pending |
| DHCP allocation | Valid client address | Pending |
| Default gateway | Reachable as permitted | Pending |
| Simulated WAN access | Permitted traffic succeeds | Pending |
| NAT translation | Translation created | Pending |
| Departmental isolation | Restricted traffic denied | Pending |
| Wireless association | Successful authentication | Pending |
| Wireless DHCP | Correct VLAN 50 address | Pending |
| Management SSH | Authorised access only | Pending |
| Unused switch ports | Administratively disabled | Pending |
| Port security | Policy enforced | Pending |
| Spanning Tree | Stable topology | Pending |
| Configuration persistence | Validated settings retained | Pending |

No laboratory test results have been fabricated.

## 22. Change Management and Rollback

Before implementing configuration changes:

- Record the current configuration.
- Obtain change approval.
- Confirm the maintenance window.
- Establish console access.
- Prepare a rollback procedure.
- Verify equipment compatibility.
- Identify affected network services.

If a change fails:

- Stop further configuration changes.
- Identify the failure.
- Restore the approved configuration.
- Verify network service recovery.
- Record the incident and corrective actions.

Save configurations only after successful validation.

## 23. Technical Handover

Recommended handover deliverables:

- Network topology diagram.
- Equipment inventory.
- IP addressing schedule.
- VLAN schedule.
- Firewall security policy.
- Switch port allocation schedule.
- Wireless configuration summary.
- Cable labelling schedule.
- Approved configuration backups.
- Network acceptance test results.
- Maintenance recommendations.

Production credentials must be transferred securely
and must never be included in public documentation.

## 24. Modernisation Recommendations

The original Cisco ASA 5510 and Catalyst 2960
equipment represents legacy enterprise technology.

Recommended modern improvements include:

- Supported next-generation firewall platforms.
- Modern enterprise switching platforms.
- Redundant network architecture.
- Centralised wireless management.
- Wi-Fi 6 or Wi-Fi 7.
- IEEE 802.1X authentication.
- Network Access Control.
- Dedicated wireless management networks.
- Wireless client isolation where required.
- Centralised monitoring and logging.
- SNMPv3.
- Secure configuration backup.
- Standards-certified structured cabling.

These recommendations are separate from the original
2018-2019 project implementation.

## 25. Configuration Reference

All reconstructed device configurations are contained in:

[Complete Network Configuration](complete-network-configuration.cfg)

The consolidated file contains:

1. Cisco ASA 5510 firewall.
2. Cisco Catalyst 2960 central switch.
3. Administration access switch.
4. Finance access switch.
5. Operations access switch.
6. Autonomous Cisco AP reference.
7. Verification commands.

Apply each device section independently.

Do not apply the complete file to a single device.

Replace all credential placeholders and verify
software compatibility in an isolated laboratory.

## 26. Engineering Competencies

This portfolio demonstrates knowledge of:

- Enterprise LAN infrastructure.
- Cisco ASA firewall technology.
- Cisco Catalyst switching.
- VLAN segmentation.
- IPv4 subnetting.
- Network Address Translation.
- Access Control Lists.
- Wireless networking.
- Structured cabling.
- Network security.
- Network troubleshooting.
- Technical documentation.
- Infrastructure implementation planning.

## 27. Documentation Disclaimer

The original project was undertaken between 2018 and 2019.

This document was prepared in 2026 as an independent
professional engineering portfolio.

The confirmed equipment types and cabling designation
reflect the original project.

The logical topology, IP addresses, device quantities,
departmental names, security policies and configuration
examples are reconstructed reference materials.

No original government production credentials or
confidential infrastructure records are included.

Laboratory validation remains pending.

This repository is not an official publication of
the Budget Office of the Federation.

## 28. Author

Rotiba Oluwafemi David

Lead Network Engineer

Heritage Worldwide Synergy Ltd

MSc Computer Science and Business Development

Ulster University, United Kingdom
