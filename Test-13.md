# Test 13: Use Ansible to Add a New Linux Local User

## Objective
Use Ansible to add a new local user to Linux systems.

## Environment
- **Ansible Controller**: mgmt2-caw (172.16.1.16, Ubuntu Linux)
- **Target Systems**: 
  - util-caw (Linux server)
  - docker-caw (Linux server)
  - dhcp1-caw (Linux server)

## Prerequisites
- Working Ansible installation on mgmt2-caw
- SSH access to Linux servers
- Sudo privileges on target systems

## Implementation

### Ansible Playbook
This playbook creates a new local user named "linuxtestuser" on the Linux servers:

```yaml
---
- name: Add a new Linux local user
  hosts: dhcp_servers,linux_servers
  become: yes
  
  tasks:
    - name: Create local user
      user:
        name: linuxtestuser
        comment: "Test User for SYS-265"
        shell: /bin/bash
        state: present
        
    - name: Set user password
      shell: echo "linuxtestuser:Password123!" | chpasswd
      
    - name: Confirm user was created
      debug:
        msg: "User 'linuxtestuser' has been created successfully"
```

### Execution
The playbook was executed with the following command:

```bash
ansible-playbook /etc/ansible/linux/add_linux_user.yml --ask-become-pass
```

### Results
The playbook successfully executed on the target Linux systems:
![image](https://github.com/user-attachments/assets/5598f62d-3832-490a-9583-2faa6d26a36d)

![image](https://github.com/user-attachments/assets/d92c4e56-30ae-46e7-8457-d675d8561352)


## Verification
The successful execution of the playbook confirmed that the user "linuxtestuser" was created on all required Linux systems.

## User Details
- **Username**: linuxtestuser
- **Password**: Password123!
- **Shell**: /bin/bash

## Key Points
1. The playbook uses the Ansible user module to create the Linux user
2. A password is set using the chpasswd command
3. The user is created with bash as the default shell
4. Elevated privileges (sudo) are used to create the user

## Required Skills
- Ansible playbook creation and execution
- Linux user management
- Understanding of sudo privileges