# Milestone 2

## MGMT2 Ansible Controller

### System Information
- **Hostname:** mgmt2-caw
- **IP Address:** 172.16.1.16
- **Operating System:** Ubuntu Linux
- **Primary Role:** Ansible Controller
- **Secondary Role:** Domain-joined management server

### Installation
Ansible Installation Process
The Ansible controller was set up on our MGMT2 server to provide centralized configuration management across our infrastructure. The installation was completed with the following steps:
bash# Update system packages
sudo apt update && sudo apt upgrade -y

# Install prerequisites
sudo apt install -y software-properties-common

# Add Ansible repository
sudo apt-add-repository --yes --update ppa:ansible/ansible

# Install Ansible
sudo apt install -y ansible

# Verify installation
ansible --version
Ansible Directory Structure Setup
To maintain a well-organized Ansible environment, a structured directory layout was created following best practices:
bashmkdir -p ~/ansible/{inventory,playbooks,roles,group_vars,host_vars,templates}
This established the following directory hierarchy:

~/ansible/inventory: Contains host definitions
~/ansible/playbooks: Stores all playbook files
~/ansible/roles: Holds role-based configurations
~/ansible/group_vars: Contains variables applied to groups of hosts
~/ansible/host_vars: Holds variables specific to individual hosts
~/ansible/templates: Stores Jinja2 templates for configuration files

Inventory Configuration
The inventory file defines all managed nodes in our infrastructure, organized into logical groups based on server functions:
bashcat << EOF > ~/ansible/inventory/hosts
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

[workstations]
w1 ansible_host=172.16.1.100
w2 ansible_host=172.16.1.101
EOF
This inventory organization allows us to target specific server types when running playbooks, enabling efficient management of similar systems.
Custom Ansible Configuration
A custom ansible.cfg file was created to define environment-specific settings:
bashcat << EOF > ~/ansible/ansible.cfg
[defaults]
inventory = ~/ansible/inventory/hosts
remote_user = ansible
host_key_checking = False
deprecation_warnings = False

[privilege_escalation]
become = True
become_method = sudo
become_user = root
become_ask_pass = False
EOF
The configuration includes:

Setting the inventory file path
Defining the remote user as "ansible"
Disabling host key checking to streamline automation
Configuring privilege escalation to allow running commands with root privileges

SSH Key Generation for Secure Authentication
To enable password-less authentication to managed nodes, SSH keys were generated:
bashssh-keygen -t rsa -b 4096
The public key was then distributed to all managed hosts using:
bashssh-copy-id ansible@[target-server-ip]
This secure authentication method allows Ansible to connect to hosts without requiring password input, which is essential for automated operations.