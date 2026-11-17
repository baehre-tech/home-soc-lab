**Version:** 1.0
**Status:** Draft
**Last reviewed:** 2026-11-17

# Network Security Policy

This document describes the intended network structure,
security principles and communication rules for my home lab.

The policy may change as the lab develops and new requirements
are identified.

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

The initial Wazuh server will run on a separate laptop connected to the Trusted network.

The laptop will have at least:

- Windows 11 Pro
- 32 GB RAM
- 256 GB SSD

A Linux virtual machine is planned for the Wazuh installation.

A separate server VLAN may be considered in the future.

## 8. Implementation Status

Network segmentation and initial VLAN isolation tests have been completed.

The communication principles have been defined, but the corresponding firewall policy has not yet been fully implemented.

The next steps are:

1. Review existing UniFi firewall rules.
2. Compare the current configuration with this policy.
3. Identify required changes and exceptions.
4. Implement and test the changes.
5. Investigate client isolation within the IoT network.
6. Update this document when the implementation is complete.

## 9. Project Status

The network foundation and initial IoT migration are completed.

The next major project phase is firewall review, followed by Wazuh installation and security monitoring.
