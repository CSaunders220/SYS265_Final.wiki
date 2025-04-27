# Milestone 1
## Configurations

* IP: 172.16.1.14
* Added both Domain Controllers to server manager
* Added both DHCP servers to Server Manager
* Domain Joined
* Installed remote management tools for AD-DS, DNS, File Services

# Milestone 2

edited all the windows boxes
removed firewall from W1


## Ansible Configuration
### Create Domain Account
1. In Active Directory User and Computers create a new OU called Services
2. In that OU create a new user
* First Name: Ansible
* Last Name: Deployer
* User Name: deployer
* Password Never Expires
* Do NOT change password at next logon
3. Add Deployer User to Domain Admins group

### Installing SSH
1. Install Using PowerShell
```powershell
# Install OpenSSH Server
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0

# Start sshd
Start-Service sshd

# Set to automatic startup
Set-Service -Name sshd -StartupType 'Automatic'
```
2. Set default shell 
```powershell
# Edit Registry Key
New-ItemProperty -Path "HKLM:\SOFTWARE\OpenSSH" -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force

# Restart sshd 
Restart-Service sshd
```