# Milestone 1

### Network Config
- IP: 172.16.1.12
- Hostname: dc1-caw.caw.local

### Configure AD
- Installed AD-DS as Primary Domain Controller


- Domain Joined


- Installed OpenSSH Server

`Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0`

`Start-Service sshd`

`Set-Service -Name sshd -StartupType 'Automatic'`

- 