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
#### Linux Targets
1. Create ssh keys on anisble
* ```ssh-keygen -t rsa -b 4096```
2. Create `deployer` accounts on target
* [DCHP1](https://github.com/CSaunders220/SYS265_Final/wiki/DHCP1#configure-deployer-account)
* [DHCP2](https://github.com/CSaunders220/SYS265_Final/wiki/DHCP2#configure-deployer-account)
* [Docker](https://github.com/CSaunders220/SYS265_Final/wiki/Docker#configure-deployer-account) 
* [Util](https://github.com/CSaunders220/SYS265_Final/wiki/Util#configure-deployer-account)
3. Copy key to deployer accounts
```bash
ssh-copy-id deployer@dhcp1-caw
ssh-copy-id deployer@dhcp2-caw
ssh-copy-id deployer@docker-caw
ssh-copy-id deployer@util-caw
```
