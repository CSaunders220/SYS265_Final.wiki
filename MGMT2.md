# Milestone 2

## MGMT2 Ansible Controller

### System Information
- **Hostname:** mgmt2-caw
- **IP Address:** 172.16.1.16
- **Operating System:** Ubuntu Linux
- **Primary Role:** Ansible Controller
- **Secondary Role:** Domain-joined management server

### Installation
#### Ansible Installation
***
* sudo apt update && sudo apt upgrade -y
* sudo apt install -y software-properties-common
* sudo apt-add-repository --yes --update ppa:ansible/ansible
* sudo apt install -y ansible
* ansible --version
***

### Configuration
#### Inventory
Below is our inventory.txt
```ini
[domain_controller]
dc1-caw
dc2-caw

[dhcp_servers]
dhcp1-caw
dhcp2-caw

[dfs_servers]
dfs1-caw
dfs2-caw

[management]
mgmt1-caw

[linux_servers]
util-caw
docker-caw

[windows:children]
domain_controller
dfs_servers
management

[linux:children]
dhcp_servers
linux_servers
```
#### Linux Targets
1. Create ssh keys on anisble
* ```ssh-keygen -t rsa -b 4096```
2. Configure Ansible Targets
* [DCHP1 Ansible Config](https://github.com/CSaunders220/SYS265_Final/wiki/DHCP1#configure-ansible)
* [DHCP2 Ansible Config](https://github.com/CSaunders220/SYS265_Final/wiki/DHCP2#configure-ansible)
* [Docker Ansible Config](https://github.com/CSaunders220/SYS265_Final/wiki/Docker#configure-ansible) 
* [Util Ansible Config](https://github.com/CSaunders220/SYS265_Final/wiki/Util#configure-ansible)
3. Copy key to deployer accounts
```bash
ssh-copy-id deployer@dhcp1-caw
ssh-copy-id deployer@dhcp2-caw
ssh-copy-id deployer@docker-caw
ssh-copy-id deployer@util-caw
```

#### Windows Targets
1. [Create Ansible Domain User](https://github.com/CSaunders220/SYS265_Final/wiki/MGMT1#create-domain-account)
2. Install and Configure OpenSSH
* [MGMT1 Configure SSH](https://github.com/CSaunders220/SYS265_Final/wiki/MGMT1#installing-ssh)
* [DC1 Install SSH](https://github.com/CSaunders220/SYS265_Final/wiki/DC1#installing-ssh)
* [DC2 Install SSH](https://github.com/CSaunders220/SYS265_Final/wiki/DC2#installing-ssh)
* [DFS1 Install SSH](https://github.com/CSaunders220/SYS265_Final/wiki/DFS1#installing-ssh)
* [DFS2 Install SSH](https://github.com/CSaunders220/SYS265_Final/wiki/DFS2#installing-ssh)
3. Assign Windows Variables
```ini
# File: ~/ansible/group_vars/windows
ansible_connection: ssh # Use SSH instead of WinRM
ansible_shell_type: powershell # Use powershell
ansible_user: CAW\\deployer # Use deployer domain account
```
4. Test Windows Boxes
`ansible windows -m win_ping --ask-pass`



