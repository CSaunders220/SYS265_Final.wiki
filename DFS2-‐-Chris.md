# Milestone 3

### Network Config
- IP: 172.16.1.18
- dfs2-caw.caw.local

### Configure AD
* Connected to LAN
* Domain Joined

### Configure DFS

<p>Once domain joined, the machine could be managed through MGMT1-CAW so server manager on that machine was used from this point on for all configurations. the steps taken for creating and configuring the DFS Service can be shown below. You will note that they are the same steps taken for DFS1 because all DFS related configurations were done through the DFS Management tool through MGMT1-CAW:

- Added the DFS Namespace, DFS Replication, and File Server roles to the machine via MGMT1.
- Logged onto the machine locally and created four file:
  - C:/DFSShares
  - C:/DFSShares/Profiles
  - C:/DFSShares/Profiles/UserProfiles
  - C:/DFSShares/Profiles/ReplicatedFolders
- Created a new SMB Share for the Profiles folder and subfolders, added as a network mounted share through AD-GP
- Added the following permissions for the folders:
  - Domain Admin, Full Control
  - SYSTEM, Full Control
  - Domain Users, Read & Write
- Created a new DFS Namespace with the following settings
  - Type: Domain-based
  - Folder targets: \DFS1\Profiles\UserProfiles
  - Added DFS2 as a secondary target
- Created a new replication group called Profiles-RG
  - Added both DFS servers to the server list
  - Type: Multipurpose
  - Selected Full Mesh
  - Left default timing and chron settings
  - Added the local path for DFS1 and 2 as replication targets for both Userprofiles and ReplicatedFolders (C:\DFSShare\Profiles\*)
  - Set DFS1 as Primary member

All remaining configurations for DFS were done through group policy. See the documentation for MGMT for the actions taken for domain wide group policy configurations.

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