Lab: ![[Lab 01 Environment Setup.docx]]
# Summary
This lab is focused on setting up the foundations of a virtual network environment using VMware vSphere. The main tasks included:
1. Familiarization with Lab Environment: Understanding how to use vSphere for remote access and lab environment setup.
2. Firewall Configuration (PfSense): Configuring a virtual firewall (fw01) by assigning network interfaces, setting up IP addresses for WAN and LAN, and adjusting firewall settings to provide the workstation (wks01) internet access.
3. Windows 10 Configuration (wks01): Setting up a Windows 10 virtual machine within the LAN, renaming the computer, creating a local admin account, and assigning an IP address.
# 1. Familiarization with Lab Environment
## Configuring VMs:
In this lab, a secondary network adapter had to be added to the firewall (fw01) and be connected to the LAN network.

| ![[VM hardware config.png]] | ![[VM add hardware device.png]] |
| --------------------------- | ------------------------------- |
# 2. Firewall Configuration (PfSense)
## Assign Network Interfaces:
PfSense requires you to assign each adapter to be either a WAN or LAN adapter. In this case the WAN is set to em0 and the LAN is set to em1.

![[pfsense assign interfaces.png]]
## Set Interface IP Addresses:
The WAN and LAN both need IP addresses, as DHCP is not being used. Both networks use a 24 bit subnet mask.
- Assigned WAN address: 10.0.17.111/24
- Upstream WAN address: 10.0.17.2 << Use for name server as well
- LAN address: 10.0.5.2/24
## Configure PfSense GUI:
Use the workstation to access the PfSense web gui (10.0.5.2)
-  Set DNS servers (1.1.1.1 and 8.8.8.8)
- Disable "Block private networks from entering via WAN"
- Set a root password

![[PfSense block private networks.png]]
# 3. Windows 10 Configuration (wks01)
## Rename the Computer:
Rename the computer to wks01-Aidan.

![[Rename PC.png]]
## Create a New Local Admin Account:
Set up a new local admin account with very easy passwords to avoid using the default Champlain passwords.

![[create new pc account.png]]
## Network Configuration:
Double check that all configuration has saved.

![[pc ipv4 settings.png]]