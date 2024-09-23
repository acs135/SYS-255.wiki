Lab: ![[Lab04 DHCP.docx]]
# Summary
This lab focuses on the Dynamic Host Configuration Protocol (DHCP) and its role in network management. The main objectives include installing and configuring DHCP services on a RockyOS server (`dhcp01-aidan`)
1. [[#1. Install and Configure DHCP Service|Install and Configure DHCP Service]]: Use the `yum` package manager to install DHCP services, then edt the `dhcpd.conf` file. Start and enable the `dhcpd` service.
2. [[#2. Firewall Configuration|Firewall Configuration]]: Configure the firewall with `firewall-cmd` to allow DHCP traffic through the server.
3. [[#3. Configure the DHCP Client|Configure the DHCP Client]]: Reconfigure the networking on `wks01-aidan` to use dynamic addressing (DHCP).
4. [[#4. Log Review|Log Review]]: Check the logs on `dhcp01-aidan` to verify DHCP is working as configured.
# 1. Install and Configure DHCP Service
## Install DHCP:
RockyOS uses the `yum` package manager, however, the system must be updated first.
- `sudo yum update` will update everything on the system.
- `sudo yum install dhcp-server` will install the DHCP services.
## Configure DHCP Services:
DHCP needs to be configured using a text editor like vim or nano. Its configuration is located at `/etc/dhcp/dhcpd.conf`.
![[dhcpd configuration.png]]
- Note: `default-lease-time` and `max-lease-time` are both measured in seconds.
## Starting and Managing DHCP Services:
To start or manage any service in linux, the `systemctl` command must be used.
- `systemctl start dhcpd` will start the `dhcpd` service.
- `systemctl status dhcpd` will view the status of the `dhcpd` service, allowing verification that it started up correctly.
- `systemctl enable dhcpd` will configure the `dhcpd` service to start automatically on boot.
![[dhcpd systemctl status.png]]
# 2. Firewall Configuration
By default, the firewall on Rocky Linux is enabled but only allows basic traffic like ICMP and SSH. It will need to be configured to all DHCP traffic.
- `firewall-cmd --add-service=dhcp --permanent` will add the firewall rule, the `--permanent` flag will make the rule persistent across reboots.
- `firewall-cmd --reload` reloads the firewall, allowing the changes to take effect.
![[dhcp01 firewall-cmd --list-all.png]]
# 3. Configure the DHCP Client
`wks01-aidan` will need to be configured to use dynamic IP addressing via DHCP, rather than static IP addresses.
![[wks01 dhcp config.png]]
- Use the `ipconfig /all` command to verify that `wks01-aidan` has successfully acquired its IP address from `dhcp01-aidan`.
![[wks01 dhcp.png]]
# 4. Log Review
After confirming that `wks01-aidan` has received an IP address, check the DHCP server logs to ensure that the DHCP request from `wks01-aidan` was correctly processed.
- `journalctl -u dhcpd` will print the logs from the `dhcpd` service.
![[dhcpd logs.png]]