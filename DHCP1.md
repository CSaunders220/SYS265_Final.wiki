# Milestone 2

### Network Config
* IP: 172.16.1.10
* Hostname: Dhcp-1.caw.local

### Configure DHCP
1. Use nmtui to assign IP address, gateway, DNS, and hostname.
2. Install the DHCP Server `dnf install dhcp-server`
3. Open the configuration file at `/etc/dhcp/dhcpd.conf`
4. Inside the configuration file, add a failover peer
```dhcp.conf
failover peer `caw-failover` {
    primary;
    address 172.16.1.10;
    peer address 172.16.1.11;
    max-response-delay 60;
    max-unacked-updates 10;
    split 128;
    mclt 1800;
    load balance max seconds 3;
}
```
5. Now add the subnet configuration
```
subnet 172.16.1.0 netmask 255.255.255.0 {
   option routers 172.16.1.2;
   option subnet-mask 255.255.255.0;
   option domain-search "caw.local";
   option domain-name-servers 172.16.1.12 172.16.1.13;
   pool {
       failover peer "caw-failover";
       range 172.16.1.100 172.16.1.150;
```
6. Start DHCP Service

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
