# Milestone 2

## MGMT2 Ansible Controller

### System Information
- **Hostname:** mgmt2-caw
- **IP Address:** 172.16.1.16
- **Operating System:** Ubuntu Linux
- **Primary Role:** Ansible Controller
- **Secondary Role:** Domain-joined management server

### Installation
MGMT2 has been configured as the central Ansible controller for our infrastructure. The installation process involved:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y software-properties-common
sudo apt-add-repository --yes --update ppa:ansible/ansible
sudo apt install -y ansible