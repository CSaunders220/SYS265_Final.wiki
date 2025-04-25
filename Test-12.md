# Ansible and YUM

## Install Fortune Playbook
This playbook automatically installs the Fortune package on RedHat-based systems while safely handling non-RedHat machines in our inventory.
```yaml
- name: Install Fortune On RedHat Machines
  hosts: linux
  become: yes
  tasks:
    - name: Ensure RedHat
      ansible.builtin.setup:
        filter: ansible_os_family
      register: os_check
    
    - name: Update Cache and Install Fortune (RedHat)
      ansible.builtin.raw: "yum install -y fortune-mod"
      when: os_check.ansible_facts.ansible_os_family == "RedHat"
    
    - name: Display Error if not RedHat
      debug:
        msg: Not RedHat
      when: os_check.ansible_facts.ansible_os_family == "Debian"
```

## Confirm Fortune Playbook
```yaml
  - name: Confirm Fortune On RedHat
    become: yes
    hosts: linux
    tasks:
      - name: Ensure RedHat
        ansible.builtin.setup:
          filter: ansible_os_family
        register: check_os
    
      - name: Run Fortune On RedHat
        ansible.builtin.raw: "fortune"
        register: fortune_output
        when: check_os.ansible_facts.ansible_os_family == "RedHat"
    
      - name: Display Fortune
        debug:
          msg: "{{ fortune_output.stdout }}"
        when: check_os.ansible_facts.ansible_os_family == "RedHat"
```
## Use Install Playbook
Execute the playbook with the linux inventory group to target only Linux machines:
![image](https://github.com/user-attachments/assets/d6ceb9e4-d7bb-4bb8-a497-ffb96625def8)

## Confirm Results
We will use the [Confirm Fortune Playbook](https://github.com/CSaunders220/SYS265_Final/wiki/Test-12/_edit#confirm-fortune-playbook) to confirm fortune is installed on all RedHat hosts.
```bash
ansible-playbook playbooks/confirm_fortune_yum.yaml -l linux
```
![image](https://github.com/user-attachments/assets/f1b66d35-4bff-4542-9a24-feb879d0d51b)

When the command successfully runs and displays a random fortune message, this confirms the package was properly installed and is functioning correctly.
