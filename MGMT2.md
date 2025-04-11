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

### Directory Structure
```bash
mkdir -p ~/ansible/{inventory,playbooks,roles,group_vars,host_vars,templates}
cat << EOF > ~/ansible/inventory/hosts
[domain_controllers]
dc1-caw.caw.local ansible_host=172.16.1.12
dc2-caw.caw.local ansible_host=172.16.1.13
[dhcp_servers]
dhcp1 ansible_host=172.16.1.10
dhcp2 ansible_host=172.16.1.11
[dfs_servers]
dfs1 ansible_host=172.16.1.17
dfs2 ansible_host=172.16.1.18
[management]
mgmt1 ansible_host=172.16.1.14
[linux_servers]
util ansible_host=172.16.1.15
docker ansible_host=172.16.1.5
EOF

Ansible Configuration

# Create or edit ansible.cfg
cat << EOF > ~/ansible/ansible.cfg
[defaults]
inventory = ~/ansible/inventory/hosts
remote_user = ansible
host_key_checking = False
deprecation_warnings = False

[privilege_escalation]
become = False
become_method = sudo
become_user = root
become_ask_pass = False
EOF

Update the inventory file to include WinRM connection parameters for Windows hosts:
[domain_controllers]
dc1-caw.caw.local ansible_host=172.16.1.12 ansible_connection=winrm ansible_winrm_transport=ntlm ansible_port=5985 ansible_winrm_server_cert_validation=ignore
dc2-caw.caw.local ansible_host=172.16.1.13 ansible_connection=winrm ansible_winrm_transport=ntlm ansible_port=5985 ansible_winrm_server_cert_validation=ignore

Install necessary Python packages for WinRM connectivity:
sudo apt-get install python3-pip
pip3 install pywinrm

Test connectivity to Windows hosts using:
ansible domain_controllers -i inventory.txt -m win_ping --ask-pass

Next Steps
Planned Configuration:

SSH key generation for password-less authentication to Linux hosts
Test playbook creation and execution
Redundant DHCP server implementation with failover
Domain integration for Linux servers
Automated Windows configurations via Ansible

These steps will complete the Ansible implementation for Milestone 2, enabling centralized configuration management and automating key infrastructure services.

