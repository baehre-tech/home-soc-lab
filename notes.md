# NOTES FROM HOME LAB 2026-10-15

##  Replacing the new router and setting up the new acces point
The goals for the day were to replace my home-router from Tele2 (Wifi Hub C2) to my new "Ubiquiti UniFi Dream Machine special edition" (UDM-SE) and also connect my new access point "Ubiquiti U7 Pro" to the new router.

I started of by calling my ISP "Tele2" and asked them how to make a router replacement. They informed me to log into my home routers administration interface (the WiFi Hub C2) and set it into "Bridge mode" - which I did.
So now the home router had turned into a simple "modem", and I connected the Ubiquity router with a CAT6 cable from the WAN port to the old home router (Wifi Hub C2) and started up the UDM-SE router.
The UDM-SE informed me by it's display to go the administration interfaces webbpage (private network IP-adress). At first I had trouble connecting with my Brave-browser on my Ubuntu Desktop, but after I while I switched to my
Brave-webbrowser on Windows 11 (I have dualboot on my laptop) and managed to set up the new router and get internet access from a CAT6-cable.

Afterwards I connected another CAT6-cable (POE+) from the UDM-SE to my new access point (Ubiquiti U7 Pro) and immediatly the router recongized the unit and connected it. The UDM-SE also updated the router and the accesspoint to
its latest firmware. Which I double-checked in the logs.

Now my family was eager to get wifi so I created a new Wi-Fi network and made suret it worked for my familys devices. I also turned of the old Wi-Fi network (the old SSID) on the old home router and changed its default password
to the administration interface.

Every new password I made through this process is strong and stored in my password manager.

After getting this done I started documenting this project on GitHub.

My next steps are to:

- learn to separate devices into VLAN:s
- configure firewall rules between networks
- test
- explore security monitoring and log analysis

# NOTES FROM HOME LAB 2026-10-16

## Network segmentation
Privacy note: The following SSID names used in this documentation are fictional examples. Actual network names have been replaced to protect the privacy of my home network.

Today I continued setting up my home lab. I created three new networks in my new router (UDM-SE) to separate my trusted devices, IoT devices and guest devices.

The networks I made:

- Trusted - VLAN 10 - 192.168.10.0/24
- IoT - VLAN 20 - 192.168.20.0/24
- Guest - VLAN 30 - 192.168.30.0/24

I also connected each network to its own Wi-Fi:

- Tele2_xxxxxx --> Trusted
- Home-IoT --> IoT
- Home-Guest --> Guest

I moved the existing Wi-Fi from Default to Trusted and I was curious what would happen to my laptop because it was connected to the Wi-Fi during the change. But my laptop
kept its connection and still had internet access afterwards.

I finished by enabling network isolation for IoT and Guest and both networks still allow internet access.

# Testing
I connected my phone to the Wi-Fi "Home-IoT" and it received the IP address 192.168.20.x and I also tested the internet access on the smartphone which was working.

My laptop remained on the Trusted with the IP address 192.168.10.x and also had internet access.

I have not yet tested if the isolation blocks traffic between the networks. I still need to verify that the security settings work as intended.

## Next steps
- Test isolation between the networks.
- Connect a device to Home-Guest and test internet access.
- Move my smart home devices to IoT.
- Check if I need any special rules to access these devices from the network "Trusted".
- Continue with firewall rules, security monitoring and log analysis.

This is still a work in progress.

# NOTES FROM HOME LAB 2026-10-17

## Testing network isolation

Today I tested if the guest network was isolated from the "Trusted" network.
I used two laptops for the test:

- Laptop A was connected to the Trusted network with IP-address 192.168.10.x (running Windows 11)
- Laptop B was connected to the Guest network with IP-adress 192.168.30.x (running Windows 11)

I installed "Packet Sender" on both laptops and started a TCP server on the port 8765 on laptop A. I also had to create a temporary inbound rule in Windows Defender Firewall to allow the connection.

First, I tested the connection while the network isolation was enabled on the Guest network, and that TCP-connection failed. So I temporarily disabled the Guest network isolation in the my
routers (UDM-SE) administration interface and tested again. This time the TCP connection succeded!

I then enabled the network isolation again and repeated the test, and as suspected the connection failed. This indicates that the Guest network isolation was blocking the TCP connection from the
Guest network to the Trusted network on port 8765.

After the test, I disabled the temporary Windows Firewall rule and stopped the TCP server in Packet Sender. Guest network isolation was now enabled again.

## What I learned

- A firewall rule does not create a listener - an application must listen on the port first.
- Packet Sender can be used to start a TCP server without writing a PowerShell script.
- The command "Test-NetConnection" can be used to check if at TCP connection succeds.
- Testing with isolation both enabled and disabled helped me verify that the test worked and that isolation affected the result.

This test only verified one TCP connection between the Guest and Trusted networks. More testing would be needed to verify other types of traffic and other network rules.

## Screenshots

1. Guest network isolation enabled
Shows the Guest network configuration with network isolation enabled.
![Guest network isolation enabled](screenshots/guest-isolation-enabled.png)

2. Guest network isolation disabled
Shows the configuration used for the comparison test with the network isolation temporarily disabled.
![Guest network isolation disabled](screenshots/guest-isolation-disabled.png)

3. TCP listener verification
Powershell confirms that Packet Sender was listening on port 8765.
![TCP listener verification](screenshots/tcp-listener-powershell.png)

4. Packet sender
Shows Packet Sender configured for the TCP test on port 8765.
![Packet sender](screenshots/packet-sender.png)

5. TCP connectivity test
Shows the connection succeding with Guest isolation disabled and failing after isolation was enabled again.
![TCP connectivity test](screenshots/tcp-test-before-after.png)

6. Windows Defender Firewall rule
Shows the temporary inbound rule used during testing. The rule was disabled after the test.
![Windows Defender Firewall rule](screenshots/windows-firewall-rule-tcp.png)

# NOTES FROM HOME LAB 2026-10-30

## Continue VLAN Isolation Testing

### Goal

The goal was to test how network isolation works between my three VLANs:

- Trusted – VLAN 10
- IoT – VLAN 20
- Guest – VLAN 30

I wanted to verify that isolated networks cannot communicate with each other, while also checking what happens when network isolation is disabled.

### Test setup

Again I used two Windows laptops:

- Laptop A – TCP server using Packet Sender
- Laptop B – TCP client using Packet Sender

Again I used TCP port 8765 for the tests.

Temporary Windows Defender Firewall inbound rules were created on the laptops. These rules allowed the laptop's IP address to connect to the other laptop (the test server).

### Test method

For each network direction, I performed two tests:

1. Network isolation disabled – check if the connection works.
2. Network isolation enabled – check if the connection is blocked.

Again I used Packet Sender to send TCP packets and checked the traffic log.

### Test results

| Test | Direction | Isolation enabled | Result |
|---|---|---|---|
| 1 | Guest → Trusted | Yes | Blocked |
| 2 | IoT → Trusted | Yes | Blocked |
| 3 | Trusted → IoT | Yes | Blocked |
| 4 | Trusted → Guest | Yes | Blocked |
| 5 | IoT → Guest | Yes | Blocked |
| 6 | Guest → IoT | Yes | Blocked |

All six directions were also tested with isolation disabled and the connections worked in those tests.

### Conclusion

The tests showed that UniFi Network Isolation blocks communication between the tested VLANs.

When isolation was disabled, the TCP connections worked. When isolation was enabled, the connections failed as expected.

This confirms that the network segmentation is working as intended in these tests.

### Cleanup

- Network isolation was enabled again on IoT and Guest.
- Temporary Windows Firewall rules were disabled.
- Packet Sender was no longer needed for the tests.

### What I learned

- How VLANs separate devices into different networks.
- How network isolation affects communication between VLANs.
- Why it is important to test both directions of network communication.

This is part of my ongoing Home SOC Lab project.

# NOTES FROM HOME LAB 2026-11-17

## IoT Device Migration

![Home SOC Lab Network Topology](screenshots/network-topology.png)

### Goal

My goal was to move my smart home devices and smart televisions to the IoT network (VLAN 20).

I also wanted to check if I could still control these devices from my smartphone but connected to the Trusted network.

### Devices moved to IoT

I moved the following devices to the IoT network:

- Samsung smart TVs
- Philips smart TVs
- Philips Hue Bridge
- Yale Connect
- X-Sense SBS50 Base Station
- Amazon Echo

One Samsung TV is connected through Ethernet and was moved from Default to IoT by changing the network configuration on port 3 of the UDM-SE. The Philips Hue Bridge was also moved by changing port 4 from Default to IoT.

The other devices were connected to the IoT Wi-Fi network.

### Testing

After moving the devices, I tested their functionality.

The following tests were successful:

- Samsung TV: Tested internet access and 4K streaming.
- Philips Hue: Changed light brightness through the app.
- Yale Connect: Locked and unlocked the door through the app.
- X-Sense: Changed the base station speaker volume and confirmed that it responded.
- Amazon Echo: Confirmed that it could be accessed through the Alexa app.

I also connected my smartphone to the Trusted network and tested the smart home applications again.

All tested functions worked as expected.

![Trusted Network](screenshots/trusted-network.png)

No custom firewall rules were created during these tests.

### Network Observations

All the migrated devices received IP addresses from the IoT subnet (192.168.20.0/24).

The UDM-SE and U7 Pro remain on the Default network.

My FTX ventilation unit is normally disconnected from the network. It is only connected temporarily manually with ethernet cable for software updates or configuration.

![IoT Network](screenshots/iot-network.png)

### Hue Sync Integration

The Samsung 55-inch TV uses the Philips Hue Sync TV app together with the Philips Hue Bridge.

This integration requires communication between the TV and the Hue Bridge.

The exact ports and protocols have not yet been investigated.

### Result

The main smart home devices and televisions are now connected to the IoT network.

The smart home-applications were tested from the Trusted network and worked as expected.

This is an important step in improving network segmentation in my Home SOC Lab.

## Network Security Planning

Today I also started defining the communication policy for the different VLANs.

The main principles are:

- Trusted devices should only access IoT devices when needed.
- IoT devices should not initiate communication to Trusted.
- IoT devices should be isolated from each other by default.
- Guest devices should only have internet access.
- Network administration should be restricted to selected trusted devices.

A communication matrix was created as the basis for future firewall configuration.

The policy is documented separately in `network/network-security-policy.md`.

### Next Steps

- Review existing UniFi firewall rules.
- Compare the current configuration with the communication matrix.
- Implement and test the required firewall rules.
- Start planning the Wazuh installation.

The Wazuh server will initially run on a separate laptop connected to the Trusted network.

# NOTES FROM HOME LAB 2026-11-22

## Firewall Review

- Reviewed the existing UniFi Zone-Based Firewall policies.
- Confirmed that all networks are assigned to the Internal zone.
- Reviewed the automatically generated isolation policy for IoT and Guest networks.
- No custom firewall policies were created or changed.

# NOTES FROM HOME LAB 2026-11-23

## Wazuh Server Setup

Today I started setting up my Wazuh server.

I created a virtual machine in VirtualBox and installed Ubuntu Server 26.04.1 LTS.

### VM Configuration

- Ubuntu Server 26.04.1 LTS
- 8 GB RAM
- 4 CPU cores
- 80 GB virtual disk
- Bridged network connection
- Trusted network (VLAN 10)

![Wazuh VM configuration](screenshots/2026-11-23-wazuh-vm-configuration.png)

### Setup

After the installation, I updated Ubuntu and installed the VirtualBox guest utilities.

I also installed and enabled OpenSSH Server.

### Testing SSH

I connected to the Ubuntu server from Windows PowerShell using SSH.

The connection worked successfully.

![SSH connection from Windows PowerShell](screenshots/2026-11-23-ssh-connection-windows-powershell.png)

This confirmed that:

- The VM had network access.
- The VM was connected to the Trusted network.
- SSH was working.

### Network Configuration

The server received the IP address 192.168.10.111 through DHCP.

I tried to find the VM in the UniFi client list to create a DHCP reservation, but it did not appear.

I will review the IP configuration before continuing.

### Next Steps

- Configure a stable IP address.
- Install Wazuh.
- Configure log collection.
- Start testing security monitoring.

The Wazuh installation has not started yet.

- Reviewed the existing UniFi Zone-Based Firewall policies.
- Confirmed that all networks are assigned to the Internal zone.
- Reviewed the automatically generated isolation policy for IoT and Guest networks.
- No custom firewall policies were created or changed.

# NOTES FROM HOME LAB 2026-11-30

## SSD Upgrade and Windows Migration

### Goal

Today I upgraded the SSD in my lab-laptop.

The old SSD was a 256 GB Samsung NVMe drive. I wanted to replace it with a new 1 TB Ediloca NVMe SSD.

I also wanted to keep my existing Windows 11 installation instead of installing Windows again.

### Hardware

- Old SSD: Samsung PM991 NVMe 256 GB
- New SSD: Ediloca EN680E NVMe 1 TB
- USB enclosure: AXFEE M.2 NVMe USB 3.1

### Preparation

Before starting, I checked Windows Update and installed the available updates.

I also made sure that BitLocker was not enabled on the laptop.

I installed Macrium Reflect Home and started a 30-day trial.

The new SSD was connected through the USB enclosure.

### Disk Cloning

On my main-laptop I had done this sane procedure a couple of months before so I knew what to do.
I used Macrium Reflect to clone the old SSD to the new SSD.

The original disk contained four partitions:

- EFI – 100 MB
- MSR – 16 MB
- Windows (C:) – 237.73 GB
- Recovery – 644 MB

I copied all four partitions to the new SSD.

I also moved the Recovery partition to the end of the disk using the "Float Right" option.

This allowed me to use "Fill Space" to extend the Windows partition.

The new partition layout became:

- EFI – 100 MB
- MSR – 16 MB
- Windows (C:) – 953.13 GB
- Recovery – 644 MB

![Macrium partition layout](screenshots/2026-11-30-macrium-partition-layout.png)

### Clone Result

Macrium Reflect completed the cloning successfully.

The cloning took 12 minutes and 16 seconds.

![Macrium clone completed](screenshots/2026-11-30-macrium-clone-completed.png)

### SSD Replacement

After the cloning was finished, I shut down the laptop and replaced the old Samsung SSD with the new Ediloca SSD.

I started the laptop and Windows 11 booted successfully.

### Verification

I checked the new SSD in Windows Disk Management.

The new disk was detected correctly and all partitions were present.

![Windows Disk Management](screenshots/2026-11-30-disk-management-after-upgrade.png)

I also checked Task Manager and Device Manager.

Task Manager showed:

- EDILOCA EN680E 1TB
- SSD (NVMe)
- System disk: Yes
- Page file: Yes
- Capacity: 954 GB

![New SSD in Task Manager](screenshots/2026-11-30-task-manager-new-ssd.png)

Device Manager also detected the new SSD without any visible warning symbols.

### Conclusion

The SSD upgrade and Windows migration were successful.

Windows 11 is now running from the new 1 TB NVMe SSD.

The Windows partition was extended from 237.73 GB to 953.13 GB.

I kept the original Samsung SSD as a backup.

### What I practiced and reinforced

- Practiced cloning a Windows system disk using Macrium Reflect.
- Reinforced my understanding of EFI, MSR, Windows and Recovery partitions.
- Practiced moving partitions and managing available disk space.
- Verified that Windows was running successfully from the new NVMe SSD.

This was a useful hardware upgrade for my Home SOC Lab laptop.

### Next Steps

- Continue with the Wazuh server setup.
- Install Wazuh.
- Configure log collection.
- Start testing security monitoring.

# NOTES FROM HOME LAB 2026-12-02

## Wazuh Installation Attempt

### Goal

The goal was to install Wazuh as an All-in-One deployment on my Ubuntu Server virtual machine.

The installation was intended to provide a central platform for security monitoring and log analysis in my Home SOC Lab.

### Test environment

- Ubuntu Server 26.04.1 LTS
- Wazuh version 4.14.11
- VirtualBox virtual machine
- 8 GB RAM
- 4 CPU cores
- 80 GB virtual disk
- Bridged network connection on the Trusted network
- SSH access from the Windows 11 lab laptop

### Installation

I downloaded the official Wazuh Installation Assistant for version 4.14 and verified that it reported version 4.14.11.

I started the All-in-One installation over SSH using:

sudo bash wazuh-install.sh -a

The installation proceeded through several stages:

- Wazuh Indexer installation and configuration
- Wazuh Manager installation
- Filebeat installation and configuration
- Wazuh Dashboard installation and configuration

The Indexer started successfully. The OpenSearch cluster reported a GREEN status with one node.

The Wazuh Manager service also started and reported that startup was completed.

### Installation issue

The installation assistant eventually reported the following error:

"ERROR: User wazuh is not registered in Wazuh API"

After this error, the installation assistant automatically started removing the installed components.

The cleanup completed and removed:

- Wazuh Manager
- Wazuh Indexer
- Filebeat
- Wazuh Dashboard

The installation was therefore unsuccessful, and no working Wazuh Dashboard was established.

### Troubleshooting

I reviewed the installation log and the systemd journal for the Wazuh Manager service.

The logs confirmed that:

- The OpenSearch cluster had reached GREEN status.
- The internal users configuration was updated successfully.
- The Wazuh Manager service started and reported "Completed".
- The installation assistant subsequently failed its API user check.

I also observed Linux kernel messages in the VM console reporting RCU stalls and CPU soft lockups.

These messages may indicate a virtual machine or kernel responsiveness issue. However, I have not established whether they contributed to the Wazuh API error.

Opening a second SSH session did not itself provide evidence of a connection conflict.

### Result

The Wazuh installation did not complete successfully.

The troubleshooting identified the API user registration check as the point where the installation assistant stopped. The exact root cause remains unknown.

The failed installation was automatically removed by the installation assistant.

### Lessons learned

- How the Wazuh All-in-One installation process is structured.
- How to inspect installation logs and systemd service logs.
- How to check OpenSearch cluster health.
- How an installation assistant can automatically roll back an unsuccessful installation.
- Why it is important to distinguish between observed errors and confirmed root causes.

### Next steps

- Review the installation findings.
- Prepare a new virtual machine using another version of Ubuntu Server (24.04 LTS.)
- Review VirtualBox configuration and VM resource allocation.
- Attempt a fresh Wazuh installation.
- Verify that all Wazuh components start correctly.
- Continue with agent deployment and security monitoring.

# NOTES FROM HOME LAB 2026-12-07

## Wazuh Server Deployment and Windows Endpoint Onboarding

### Goal

The goal was to deploy a working Wazuh server in my Home SOC Lab and connect a Windows endpoint for centralized security monitoring.

I created a separate virtual machine for the new installation, keeping the previous Wazuh VM unchanged.

### Wazuh Server VM Configuration

The new virtual machine was configured with:

- Ubuntu Server 24.04.5 LTS
- 8 GB RAM
- 4 CPU cores
- 80 GB dynamically allocated virtual disk
- Bridged network connection
- Trusted network (VLAN 10)

The server hostname is `wazuh-server-24`.

The server received an IP address through DHCP on the Trusted network.

### Wazuh Installation

I updated the Ubuntu system and installed the required dependencies before downloading the official Wazuh installation assistant.

I installed the Wazuh all-in-one deployment, including:

- Wazuh Indexer
- Wazuh Manager
- Wazuh Dashboard
- Filebeat

The installation completed successfully and the Dashboard became accessible from my Windows laptop.

### Server Verification

After installation, I verified that all four services were running:

- Wazuh Indexer
- Wazuh Manager
- Wazuh Dashboard
- Filebeat

All services reported `active`.

![Wazuh server services](screenshots/2026-12-07-wazuh-server-health.png)

I also checked the Indexer cluster health. The cluster returned the status `green`, with one active node and no unassigned shards.

![Wazuh Indexer cluster health](screenshots/2026-12-07-wazuh-cluster-health.png)

The Wazuh API was also shown as `Online` in the Dashboard.

### Windows Endpoint Onboarding

I used the Wazuh Dashboard deployment wizard to generate the Windows agent installation command.

I installed Wazuh Agent 4.14.11 on my Windows 11 Pro lab laptop.

The agent was configured with:

- Agent name: `lab-laptop`
- Group: `default`
- Wazuh server: Trusted network

After installation, I started the Wazuh service and verified the connection in the Dashboard.

The agent appeared with status `Active`.

![Wazuh Windows agent active](screenshots/2026-12-07-wazuh-agent-active.png)

### Initial Endpoint Inventory

The agent successfully reported system information to the Wazuh server.

The collected inventory included:

- Operating system
- CPU information
- Memory
- Host information

This confirmed that the endpoint was communicating with the Wazuh server and that system inventory collection was working.

### Initial Security Configuration Assessment

I opened the Configuration Assessment section for the Windows endpoint.

Wazuh had completed an initial scan using:

`CIS Microsoft Windows 11 Enterprise Benchmark v3.0.0`

The initial results were:

| Result | Count |
|---|---:|
| Passed | 116 |
| Failed | 357 |
| Not applicable | 9 |
| Total checks | 482 |
| Compliance score | 24% |

![Wazuh CIS assessment](screenshots/2026-12-07-wazuh-cis-assessment.png)

These results provide an initial security configuration baseline for the Windows endpoint.

The failed checks have not yet been investigated or remediated. They will be reviewed in a separate session.

### Other Initial Observations

- Vulnerability Detection currently showed zero findings in the Dashboard.
- File Integrity Monitoring showed no recent events at the time of the check.

These are initial observations, not proof that the endpoint is free from vulnerabilities or that all monitoring scenarios have been tested.

### Result

The Wazuh all-in-one server was successfully deployed on Ubuntu Server 24.04.5 LTS.

A Windows 11 Pro endpoint was installed, enrolled and confirmed active in the Wazuh Dashboard.

System inventory collection and the initial CIS Security Configuration Assessment were also verified.

This establishes the first working endpoint monitoring setup in my Home SOC Lab.

### Next Steps

- Review selected failed CIS benchmark checks.
- Investigate and document relevant security configuration findings.
- Test File Integrity Monitoring by monitoring selected files and observing changes.
- Generate and investigate controlled security events.
- Continue exploring Wazuh alert analysis and MITRE ATT&CK mapping.
