Lab: ![[Lab03 Linux.docx]]
# Summary
This lab involves configuring the RockyOS operating system in a virtualized environment, focusing on networking, user management, remote access, and basic command-line operations.
1. [[#1. Network Setup|Network Setup]]: Set up the network for the `dhcp01` virtual machine, including configuring an IP address, gateway, DNS, and hostname.
2. [[#2. User Management|User Management]]: Create a new user and add them to the `wheel` group, which grants administrative privileges.
3. [[#3. DNS Configuration|DNS Configuration]]: Add DNS records for the `dhcp01` system.
4. [[#4. Remote Access|Remote Access]]: Access the Linux system remotely using SSH from another machine.
# 1. Network Setup
Use the `nmtui` tool or command-line utilities to set up these configurations.

| IP Address      | 10.0.5.3/24  |
| --------------- | ------------ |
| Default Gateway | 10.0.5.2     |
| DNS             | 10.0.5.5     |
| Search Domain   | aidan.local  |
| Hostname        | dhcp01-aidan |
# 2. User Management
A new user needs to be created with administrative privileges, so they'll need to be added to the `wheel` group, which is the local admin group in RockyOS.
- The command `useradd -mg wheel aidan` will create a new user named aidan, a home directory for the user (`-m`), and assign the user to the wheel group (`-g`).
- The command `passwd aidan` will set a password for the new user.
Because the new user is in the `wheel` group they will be able to execute commands with sudo, allowing them to perform administrative tasks.
# 3. DNS Configuration
Add DNS `A` and `PTR` records for `dhcp01` to the DNS configuration on `ad01`. This step ensures that `dhcp01` can be resolved by its hostname within the network.
![[lab03 ad01 new dns records.png]]
# 4. Remote Access
Using either the built-in SSH client on windows or an external tool like PuTTY, log into `dhcp01`.
- Using the command line on windows, the command `ssh aidan@dhcp01-aidan` will log into the user `aidan` on `dhcp01-aidan`.