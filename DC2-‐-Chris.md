
### Network Configuration
 - IP: 172.16.1.13
 - Hostname: dc2-caw.caw.local
 - Domain: caw.local


### Installation

- Installed AD-DS as a Secondary Domain Controller<br>
- DNS Records repopulate and mirror DC1<br>
- Domain Joined<br>


### DNS Configurations

- Created a forward lookup zone called "caw.local"
  - Enabled zone transfers with all other domain controllers on the LAN
  - Added dc1 to the list of known name servrs for the domain for the caw.local zone
- Created a reverse lookup zone for 1.16.172
  - Enabled zone transfers with all other domain controllers on the LAN
  - Added dc1 to the list of known name servrs for the domain for the caw.local zone

- Verified the replication of DNS records by creating a test record for a non-existent machine on DC1 and checking if it replicated to DC2
- Did the same test in reverse to verify dual direction zone transfers.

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