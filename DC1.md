# Configurations

### Networking
- IP: 172.16.1.12 (static)
- Hostname: dc1-caw

### Services

- Installed AD-DS as Primary Domain Controller
```
Add-WindowsFeature -name AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName caw.local -InstallDNS
```
- Domain Joined (through the creation process)

### DNS Configurations

- Created a forward lookup zone called "caw.local"
  - Enabled zone transfers with all other domain controllers on the LAN
  - Added dc2 to the list of known name servrs for the domain for the caw.local zone
- Created a reverse lookup zone for 1.16.172
  - Enabled zone transfers with all other domain controllers on the LAN
  - Added dc2 to the list of known name servrs for the domain for the caw.local zone

### Installing SSH for Ansible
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