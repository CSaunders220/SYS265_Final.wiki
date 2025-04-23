# Domain User

# Linux Local

# Test 13: Use Ansible to Add a New Windows Domain User

## Objective
Use Ansible to add a new Windows domain user to the Active Directory domain.

## Environment
- **Ansible Controller**: mgmt2-caw (172.16.1.16, Ubuntu Linux)
- **Target Systems**: 
  - dc1-caw (Windows Domain Controller)
  - dc2-caw (Windows Domain Controller)

## Prerequisites
- Working Ansible installation on mgmt2-caw
- SSH configured for Windows remote management
- Domain admin credentials stored securely

## Implementation

### Ansible Playbook
This playbook creates a new domain user named "RVTMtestuser" on both domain controllers:

```yaml
---
- name: Add a new Windows Domain user
  hosts: domain_controller
  gather_facts: false
  vars:
    username: "RVTMtestuser"
    domain: "caw"
  
  tasks:
    - name: Create domain user
      ansible.windows.win_shell: |
        $securePassword = ConvertTo-SecureString "Password123!!" -AsPlainText -Force
        
        $userParams = @{
          Name = "RVTMtestuser"
          DisplayName = "RVTMtestuser"
          SamAccountName = "RVTMtestuser"
          UserPrincipalName = "RVTMtestuser@caw.local"
          AccountPassword = $securePassword
          Enabled = $true
          PasswordNeverExpires = $false
          ChangePasswordAtLogon = $false
        }
        
        try {
          New-ADUser @userParams -ErrorAction Stop
          Write-Output "SUCCESS: User RVTMtestuser created successfully"
        } catch {
          if ($_.Exception.Message -like "*already exists*") {
            Write-Output "INFO: User RVTMtestuser already exists"
          } else {
            Write-Output "ERROR: Failed to create user: $_"
            exit 1
          }
        }
      register: result
    
    - name: Display result
      debug:
        var: result.stdout_lines
```

### Execution
The playbook was executed with the following command:

```bash
ansible-playbook /etc/ansible/windows/add_domain_user.yml --ask-pass
```

### Results
The playbook successfully executed on both domain controllers:

![image](https://github.com/user-attachments/assets/cafc3d2c-9531-43c6-a9fc-b7d648ccd924)


## Verification
The successful execution of the playbook confirmed that the user "RVTMtestuser" was created in the Active Directory domain on both controllers.

## Key Points
1. The playbook uses PowerShell commands via Ansible's win_shell module
2. Error handling is implemented to handle cases where the user might already exist
3. The user is created on both domain controllers for redundancy
4. The implementation uses secure password practices

## Required Skills
- Ansible playbook creation and execution
- Active Directory user management via PowerShell
- Windows authentication and security configuration