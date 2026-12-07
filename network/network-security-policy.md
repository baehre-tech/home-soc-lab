**Version:** 1.1  
**Status:** Draft  
**Last reviewed:** 2026-12-07

# Network Security Policy

This document describes the intended network structure, security principles and communication rules for my home lab.

The policy may change as the lab develops and new requirements are identified.

## 1. Purpose

This document describes the security principles and communication policy for my Home SOC Lab.

The goal is to separate trusted devices, IoT devices, guest devices and network infrastructure.

The policy follows the principle of least privilege. Devices should only have access to the networks and services they need.

## 2. Network Overview

| Network | VLAN | Subnet | Purpose |
|---|---:|---|---|
| Default | 1 | 192.168.1.0/24 | Network infrastructure |
| Trusted | 10 | 192.168.10.0/24 | Computers and smartphones |
| IoT | 20 | 192.168.20.0/24 | Smart home devices and TVs |
| Guest | 30 | 192.168.30.0/24 | Guest devices |

### Default

Used for network infrastructure such as the UniFi Dream Machine SE and U7 Pro access point.

Regular client devices should not use this network.

### Trusted

Used for trusted computers and smartphones.

This is also the initial location for the Wazuh server.

Network administration should be limited to selected trusted devices. A backup administration device should also be available.

### IoT

Used for smart home devices, televisions and other connected equipment.

IoT devices should have internet access but should not have unrestricted access to other internal networks.

### Guest

Used for guest devices.

Guest devices should only have internet access and no access to internal networks.

## 3. Security Principles

- Use network segmentation to separate different device types.
- Follow the principle of least privilege.
- Block unnecessary communication between VLANs.
- Allow access only when there is a clear functional need.
- Keep IoT devices separated from Trusted.
- Isolate IoT devices from each other by default.
- Document all exceptions.
- Restrict access to network administration.

## 4. Communication Matrix

The following matrix describes the intended communication policy.

| Source / Destination | Default | Trusted | IoT | Guest | Internet |
|---|---|---|---|---|---|
| Default | Same network | Blocked by default | Blocked by default | Blocked by default | Necessary network traffic |
| Trusted | Allowed when needed | Same network | Allowed when needed | Blocked | Allowed |
| IoT | Blocked | Blocked | Allowed when needed | Blocked | Allowed |
| Guest | Blocked | Blocked | Blocked | Same network | Allowed |

**Important:** This matrix describes the intended policy. It does not mean that all these rules have already been implemented.

Same network refers to communication within the same VLAN. Client isolation within a VLAN is a separate topic.

## 5. Required Exceptions

### Trusted to IoT

Trusted devices may communicate with selected IoT devices when required.

Examples include:

- Philips Hue Bridge
- Yale Connect
- X-Sense Base Station
- Amazon Echo

These devices have been tested with smartphone applications while the smartphone was connected to Trusted.

The applications worked as expected.

The exact communication methods have not yet been investigated. Some communication may use cloud services.

### IoT to IoT

IoT devices should be isolated from each other by default.

One known exception is:

- Samsung 55-inch TV
- Philips Hue Bridge

These devices need to communicate for the Philips Hue TV Sync integration.

The required ports and communication methods still need to be investigated.

## 6. Network Infrastructure

The Default network contains network infrastructure.

Important principles:

- Trusted devices should be able to administer network equipment when authorized.
- IoT and Guest should not have access to network administration.
- Required infrastructure services such as DHCP, DNS and time synchronization must continue to work.
- Network equipment should not have unrestricted access to other networks.
- A backup administration device should be available.

## 7. Wazuh

The Wazuh server runs as an Ubuntu Server virtual machine in VirtualBox on a dedicated lab laptop connected to the Trusted network.

The host laptop provides:
- Windows 11 Pro
- 32 GB RAM
- 1 TB SSD

The current virtual machine is configured with:
- Ubuntu Server 24.04.5 LTS
- 8 GB RAM
- 4 CPU cores
- 80 GB dynamically allocated virtual disk
- Bridged network connection on the Trusted network

Wazuh 4.14.11 has been deployed as an all-in-one installation, including:

- Wazuh Indexer
- Wazuh Manager
- Wazuh Dashboard
- Filebeat

The installation was completed successfully. All four services were verified as active, and the Indexer cluster reported a green health status.

A Windows 11 Pro endpoint has also been enrolled as a Wazuh agent. The agent is reporting to the server and has been confirmed active in the Dashboard.

The Wazuh server and the enrolled endpoint currently reside on the Trusted network.

A separate server VLAN may be considered in the future.

## 8. Implementation Status

The following work has been completed:

- Network segmentation into Default, Trusted, IoT and Guest VLANs.
- Initial VLAN isolation tests in both communication directions.
- TCP connectivity tests using Packet Sender.
- Migration of selected smart home devices to the IoT network.
- Functional testing of selected IoT devices from a smartphone connected to Trusted.
- Initial review of existing UniFi Zone-Based Firewall policies.
- Deployment of Wazuh 4.14.11 on Ubuntu Server 24.04.5 LTS.
- Verification of Wazuh services and Indexer cluster health.
- Installation and enrollment of a Windows 11 Pro Wazuh agent.
- Verification of active agent communication and initial system inventory collection.
- Initial CIS Security Configuration Assessment of the Windows endpoint.

The VLAN isolation tests confirmed that the tested connections were successful when isolation was disabled and blocked when isolation was enabled.

The existing UniFi firewall policies have been reviewed, but no custom firewall rules have been created or modified.

The communication principles in this document describe the intended policy. They have not yet been fully implemented as custom firewall rules.

### Next steps

1. Compare the current firewall configuration with this policy.
2. Identify required changes and exceptions.
3. Implement and test the required firewall rules.
4. Investigate client isolation within the IoT network.
5. Investigate the communication requirements for the Hue TV Sync integration.
6. Review selected CIS benchmark findings on the Windows endpoint.
7. Test File Integrity Monitoring and investigate generated security events.
8. Continue exploring Wazuh alert analysis and MITRE ATT&CK mapping.

## 9. Project Status

The network foundation, initial IoT migration and initial VLAN isolation tests have been completed.

Wazuh is now deployed and operational, with a Windows endpoint successfully enrolled for security monitoring.

The next major project phase is to refine and test the firewall policy while continuing to develop endpoint monitoring and security event analysis.
