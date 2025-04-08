# Milestone 2

## MGMT2 Ansible Controller

### System Information
- **Hostname:** mgmt2-caw
- **IP Address:** 172.16.1.16
- **Operating System:** Ubuntu Linux
- **Primary Role:** Ansible Controller
- **Secondary Role:** Domain-joined management server

### Installation
Ansible Installation

***
> > sudo apt update && sudo apt upgrade -y
> > sudo apt install -y software-properties-common
> > sudo apt-add-repository --yes --update ppa:ansible/ansible
> > sudo apt install -y ansible
> > ansible --version
***


# Directory Structure

> mkdir -p ~/ansible/{inventory,playbooks,roles,group_vars,host_vars,templates}
> Inventory Configuration

> cat << EOF > ~/ansible/inventory/hosts
> [domain_controllers]
> dc1-caw.caw.local ansible_host=172.16.1.12
> dc2-caw.caw.local ansible_host=172.16.1.13

> [dhcp_servers]
> dhcp1 ansible_host=172.16.1.10
> dhcp2 ansible_host=172.16.1.11

> [dfs_servers]
> dfs1 ansible_host=172.16.1.17
> dfs2 ansible_host=172.16.1.18

> [management]
> mgmt1 ansible_host=172.16.1.14

> [linux_servers]
> util ansible_host=172.16.1.15
> docker ansible_host=172.16.1.5
> EOF

### Next Steps

Planned Configuration
The following configurations will be implemented next:

Custom Ansible configuration file
SSH key generation for password-less authentication
Test playbook creation and execution
Redundant DHCP server implementation with failover
Domain integration for Linux servers

These steps will complete the Ansible implementation for Milestone 2, enabling centralized configuration management and automating key infrastructure services.