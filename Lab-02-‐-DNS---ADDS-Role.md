Lab: ![[Lab 02 - DNS + ADDS Role.docx]]
# Summary
This lab focuses on configuring a Windows Server 2019 virtual machine to provide Domain Name System (DNS) service and Active Directory Services (ADDS) for the 10.0.5.0/24 network.
1. [[#1. Server Configuration|Server Configuration]]: Configure the server's network settings and set passwords.
2. [[#2. Active Directory and DNS Installation|Active Directory and DNS Installation]]: Install ADDS and configure the server as the primary domain controller for a new domain named aidan.local.
3. [[#3. DNS Configuration|DNS Configuration]]: Add DNS records, including a forward and reverse lookup zone for the 10.0.5.0/24 network. Also create host (A) and pointer (PTR) records for both ad01 and fw01.
4. [[#4. User Accounts|User Accounts]]: Create a domain administrator account (aidan.stewart-adm) and a non-privileged user account (aidan.stewart) in the Active Directory.
5. [[#5. Workstation Setup|Workstation Setup]]: Prepare WKS01 to join the domain by setting its DNS to point to the domain controller and join WKS01 to the aidan.local domain.
# 1. Server Configuration
## Network Configuration:
- IP Address: 10.0.5.5/24 (will be the address of domain controller)
- Gateway: 10.0.5.2 (the address of the firewall, fw01), which ensures proper routing of external network traffic.
- DNS: 10.0.5.2 (this will change once the DNS service is installed, meaning ad01 will point back to itself for DNS resolution)
![[ad01 network config.png]]
## System Config:
- Rename the machine to ad01-aidan, this is required as the domain controller needs to be uniquely identifiable.
- Administrator Password: Set a strong local password, this will become the Domain Administrator's password, so it must be secure.
- System reboot to finalize changes.
# 2. Active Directory and DNS Installation
## Installing ADDS:
- Using the Server Manager, select "Add Roles and Features" and choose "Active Directory Domain Services" (ADDS). This will also install the DNS server because Active Directory relies on DNS for functionality.
- Promote the server to a domain controller (DC) using the option in post-installation configuration tasks.
- Since this is the first DC in the domain, a new forest needs to be created. The forest name will be aidan.local.
- Set a Directory Services Restore Mode (DSRM) password, which is used for recovery in case of AD corruption or other serious issues.
- There will be a DNS error because .local is not a valid top-level domain for external use, however it is okay for an internal network.
![[ad01 install adds.png]]
# 3. DNS Configuration
After the server is promoted to a domain controller, the DNS configuration will change:
- It will now point to 127.0.0.1 (loopback) as its DNS server, meaning it resolves DNS queries locally.
- Any queries that cannot be resolved locally (queries for external domains) will be forwarded to the firewall (fw01) for further resolution.
## Forward Lookup Zone:
- Create a new Forward Lookup Zone for your domain (aidan.local), which allows DNS queries for this domain to be resolved.
- Add a new Host (A) record for fw01 (10.0.5.2), so that systems can resolve fw01-aidan.aidan.local to its IP address.
- Check the option to create an associated PTR record for reverse lookups (this will allow you to resolve IP addresses back to hostnames).
## Reverse Lookup Zone:
- Create a new Reverse Lookup Zone for the 10.0.5.0/24 network.
- Add PTR records for fw01 and ad01 to ensure they can be resolved in both directions.

| ![[ad01 dns forward lookup records.png]] | ![[ad01 dns reverse lookup records.png]] |
| -------------------------------------------- | -------------------------------------------- | 
# 4. User Accounts
## Create Domain Users:
- Open "Active Directory Users and Computers" from the ADDS tools in Server Manager.
- Under the domain's user folder, create two new users:
	1. Adminstrator User (aidan.stewart-adm): This account will be a Domain Adminstrator, and the -adm suffix is used to differentiate it from the standard user account.
	2. Non-privileged User (aidan.stewart): This is a regular user account with no special administrative privileges.
- Make sure the Domain Admin account is added to the "Domain Admins" group, which gives it full control over the entire domain.
- For both accounts, uncheck "User must change password at next login".
![[ad01 adds users.png]]
# 5. Workstation Setup (WKS01)
## DNS Configuration:
- Change the DNS settings to point to the ADDS server (10.0.5.5), which is now functioning as the DNS server for the domain.
![[wks01 netconfig.png]]
## Joining WKS01 to the Domain:
- Ensure WKS01 is named wks01-aidan
- Join WKS01 to the domain (aidan.local) using the domain admin credentials created earlier.
![[wks01 join domain.png]]