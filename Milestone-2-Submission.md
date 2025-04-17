# GitHub and Network Diagram

For this submission, the links for the needed pages in GitHub can be found below. At the time of submission for this milestone, some aspects may be in development (wiki and board)
* [Project Page](https://github.com/CSaunders220/SYS265_Final/projects)
* [Wiki Page](https://github.com/CSaunders220/SYS265_Final/wiki)
* [Issues Page](https://github.com/CSaunders220/SYS265_Final/issues)
* [Board View Page](https://github.com/users/CSaunders220/projects/4/views/1)
* [Labels Page](https://github.com/CSaunders220/SYS265_Final/labels)

The network diagram for our environment can also be seen below

![image](https://github.com/user-attachments/assets/fabea167-3426-47d6-95ed-e8185e3ed1e5)

# Ansible
Our Ansible controller is configured on the MGMT02 server and manages both Linux and Windows hosts across our environment.

Inventory Structure

We're using a custom inventory file located at /home/caw-adm/ansible/inventory.txt

![image](https://github.com/user-attachments/assets/914f3b26-dcfb-4449-9bf2-9fa42cc39d2e)

**Host Communication Verification**

**Linux Hosts Communication**

We can verify communication with our Linux hosts using the ping module:

caw-adm@ubuntu:~/ansible$ ansible linux -m ping

![image](https://github.com/user-attachments/assets/f5274cc7-7fc8-451e-a17c-d3bd240d72da)

All Linux servers are properly configured with Python 3.9/3.10 for Ansible management.

**Windows Hosts Communication**

Windows hosts are configured to use WinRM for Ansible management and can be tested with:

caw-adm@ubuntu:~/ansible$ ansible windows -m win_ping --ask-pass

![image](https://github.com/user-attachments/assets/3fae500f-8518-4ae0-8c2a-3476912f917d)

# Util is Domain Joined

**Util Server Domain Join**

**Overview**
Our Util server (util-caw) has been successfully joined to the Windows Active Directory domain (caw.local). This integration enables centralized user management and authentication, allowing domain users to access the Linux server with their domain credentials.

**Environment Details**

Server Name: util-caw

Operating System: Rocky Linux 8.10 (Green Obsidian)

Kernel: 4.18.0-372.9.1.el8.x86_64

Domain: caw.local (Active Directory)

**Domain Join Status**
As demonstrated in our video, the server has been successfully joined to the domain:

![image](https://github.com/user-attachments/assets/4b0cc2a9-f626-4f91-abc9-1eb343f6d4f5)

**User Authentication**
As shown in our video, domain users can now log in using their domain credentials with the format username@caw.local. The successful login of user chris.saunders-adm@caw.local demonstrates that:

Domain authentication is working properly

The user's home directory is created automatically on first login

User attributes and group memberships are properly synchronized from Active Directory

# DHCP redundency

**Redundant DHCP Configuration**
**Overview**
Our environment implements a high-availability DHCP solution using two Linux servers configured in a failover relationship. 
This ensures continuous IP addressing services even if one DHCP server becomes unavailable.
**Server Configuration**
**Primary DHCP Server (dhcp1-caw)**

IP Address: 172.16.1.10

Role: Primary DHCP server

DHCP Service: isc-dhcp-server

**Secondary DHCP Server (dhcp2-caw)**

IP Address: 172.16.1.11

Role: Failover DHCP server

DHCP Service: isc-dhcp-server

**Failover Verification**
Our video demonstration confirms the redundancy is functioning properly:

**Initial State**

Windows client receives IP address (172.16.1.125) from primary DHCP server (172.16.1.10)
Client shows proper network configuration:

Subnet: 255.255.255.0

Default Gateway: 172.16.1.2

DNS Servers: 172.16.1.12, 172.16.1.15


**Primary Server Failure Simulation**

When attempting to ping dhcp1-caw.caw.local (172.16.1.10), responses show "Destination host unreachable"
This indicates the primary DHCP server is unavailable


Client Lease Release and Renewal

Client releases IP address: ipconfig /release

Client requests new IP address: ipconfig /renew


**Failover Success Verification**

Client receives the same IP address (172.16.1.125)

DHCP Server field now shows 172.16.1.11 (secondary server)

DNS Server configuration updated to 172.16.1.12, 172.16.1.13

New lease obtained with extended expiration time (Thursday, April 17, 2025 2:35:27 AM)


This demonstrates successful DHCP failover - when the primary server became unavailable, the client was able to obtain a lease from the secondary server with minimal disruption.

![image](https://github.com/user-attachments/assets/30372e0f-3f7f-48a8-9a9d-4e8f9745ecf1)

![image](https://github.com/user-attachments/assets/aa7832e3-e271-4c1a-9cd6-54ce9bfafc87)


# Recording

[Milestone 2 Recorded Submission Video](https://drive.google.com/file/d/1VJgzEtUnXTzWd3RcCAUumaEsUXwpFl37/view?usp=sharing)
