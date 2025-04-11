# Milestone 1

## Network Config
- IP: 172.16.1.11
- Hostname: Dhcp-2.caw.local

### Configure AD
* Connected to LAN

### Configure Ansible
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
4. Install Python
```bash
sudo dnf install epel-release # the python version needed for ansible is in this
sudo dnf install python3.9 # Installs python3.9 and all dependencies
python3 --version # Should return Python 3.9 or higher
```