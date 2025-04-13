# Milestone 1

## Network Configuration
 - IP: 172.16.1.13
 - Hostname: dc2-caw.caw.local
 - Domain: caw.local


## Installation
Installed AD-DS as a Secondary Domain Controller
DNS Records repopulate and mirror DC1
Domain Joined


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