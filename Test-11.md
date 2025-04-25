# Ansible and APT

## Install Fortune Playbook
This playbook automatically installs the Fortune package on Debian-based systems while safely handling non-Debian machines in your inventory.

```yaml
- name: Install Fortune On Debian Machines
  hosts: linux
  become: yes
  tasks:
    - name: Ensure Debian
      ansible.builtin.setup:
        filter: ansible_os_family
      register: os_check
    - name: Update Cache and Install Fortune
      apt:
        name: fortune
        state: present
        update_cache: yes
        cache_valid_time: 3600
      when: os_check.ansible_facts.ansible_os_family == "Debian"
    - name: Display Error if not Debian
      debug:
        msg: Not Debian
      when: os_check.ansible_facts.ansible_os_family == "RedHat"
```

## Using Playbook
Execute the playbook with the linux inventory group to target only Linux machines:
```bash
ansible-playbook playbooks/install_apt_package.yaml -l linux
```

The playbook intelligently identifies and installs Fortune on Debian systems while skipping non-Debian machines.

![image](https://github.com/user-attachments/assets/c046f32a-6942-432d-aa74-546c28023e70)

## Confirm Results
Connect to your Debian-based machines to verify the successful installation:
```bash
ssh depoyer@docker-caw
fortune
```

When the command successfully runs and displays a random fortune message, this confirms the package was properly installed and is functioning correctly.

![image](https://github.com/user-attachments/assets/131aceeb-788a-4f24-85ed-ecbb28f72051)