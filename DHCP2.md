# Milestone 1

## Network Config
- IP: 172.16.1.11
- Hostname: Dhcp-2.caw.local

### Configure AD
* Connected to LAN

### Configure Deployer Account
1. Create Deployer Account
```
adduser deployer
```
2. Give sudo Permissions
```
usermod -aG wheel deployer
```
3. Test Permissions
```bash
su - deployer 
sudo su
# If able to go back to root everything is set
```