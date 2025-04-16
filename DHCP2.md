# Milestone 1

## Network Config
- IP: 172.16.1.11
- Hostname: dhcp2-caw.caw.local

### Install & Configure DHCP
1. Install DHCP Server
```bash
dnf install dhcp-server
```
2. Edit DHCP Config File
```bash
vi /etc/dhcp/dhcpd.conf
````
3. Add Failover Peer
The failover peer is used for redundant DHCP. It will ping DHCP1 to ensure it is up. If DHCP1 is down for some reason DHCP2 will take over. <br>
```bash
failover peer "caw-failover" {
    secondary;
    address 172.16.1.11;
    peer address 172.16.1.10;
    max-response-delay 60;
    max-unacked-updates 10;
    load balance max seconds 3;
```
4. Add Subnet Pool
```bash
subnet 172.16.1.0 netmask 255.255.255.0 {
    option routers 172.16.1.2;
    option subnet-mask 255.255.255.0;
    option domain-search "caw.local";
    option domain-name-servers 172.167.1.12, 172.16.1.13;
    pool {
        failover peer "caw-failover";
        range 172.16.1.100 172.16.1.150;
```
5. Save and Exit Configuration
6. Restart DHCP Service
```bash
systemctl restart dhcpd
```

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