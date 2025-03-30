# Build Documentation

## Initial Routing

### Setting up the firewall
1. Add another network adapter to firewall.
2. Assign the LAN to the new adapter.
3. Power on the firewall
4. Select Assign Interfaces
* Do not setup Vlans
* Assign the correct interface to both WAN and LAN
5. Set WAN Interface IP address's
* Select the WAN interface
* Do NOT configure the WAN through DHCP
* Enter WAN IP address for us `10.0.17.75`
* The subnet mask is /24
* Enter the upstream gateway `10.0.17.2`
6. Set LAN Interface
* Select the LAN interface
* Do not configure through DHCP
* The IP address is 172.16.1.2
* Subnet Mask /24
7. On a machine with a browser visit `10.0.17.2` to finish the setup
8. Log into pfsense using `admin` as user and `pfsense` as password
9. Select Next
10. In General Information change the hostname to fw-caw and use 8.8.8.8 as primary dns. Select Next

### Networking Docker Machine



