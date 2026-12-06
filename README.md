# Home SOC Lab

I am building a home lab to develop practical skills in network security and Security Operations Center (SOC) operations.

The goal is to create an environment where I can learn, experiment, test security concepts and document my progress.

## Areas of focus

- Network segmentation and VLANs
- Firewall rules and network access control
- Security monitoring and log analysis
- Wazuh SIEM
- Incident detection and response
- Troubleshooting and security documentation

## Lab environment

The lab is built around a UniFi network infrastructure with separate networks for trusted devices, IoT devices and guest devices.

A dedicated lab laptop runs VirtualBox and is used to host the Linux-based Wazuh server environment.

## Completed work

- Created separate VLANs for Trusted, IoT and Guest networks.
- Tested network isolation between VLANs in both directions.
- Migrated smart home devices to the IoT network.
- Reviewed existing UniFi firewall policies.
- Prepared an Ubuntu Server virtual machine for Wazuh.

## Work in progress

- Reviewing and refining firewall policies.
- Completing the Wazuh installation.
- Planning log collection and endpoint monitoring.
- Learning security event analysis and incident response.

## Documentation

Project notes, test results, lessons learned and implementation details are documented in this repository.

The intended network communication rules are described in [Network Security Policy](network/network-security-policy.md).

This project is a work in progress. Both successful results and unsuccessful attempts are documented as part of the learning process.
