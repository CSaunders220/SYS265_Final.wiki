# Milestone 2

### Network Config
* IP: 172.16.1.5
-Hostname: Docker-1.caw.local

### Configure AD
* Connected to LAN

### Installing Docker
1. Install using apt
```bash
sudo apt update
sudo apt install docker.io docker-compose
```
2. Check <br>
```bash
docker --version
```

### Configure Ansible
1. Create Deployer Account
```
adduser deployer
```
2. Give sudo Permissions
```
usermod -aG sudo deployer
```
3. Test Permissions
```bash
su - deployer 
sudo su
# If able to go back to root everything is set
```

### Deploying Joomla
