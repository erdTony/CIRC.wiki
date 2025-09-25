## EIRC CIRC Wiki
# Hales Network Setup

## Fixed IP Addresses

The preference for each of the entries in the [Host List](Host%20List) 
is for them to set their own fixed IP address. 
The remainder will be set by the fixed DHCP records on the BEC Router.

For Hales-itself (and other Ubuntu-based hosts):

* $ `ip a` _to list the network interfaces_
* $ `cd /etc/netplan` _look for a network configuration file_
* $ `sudo cp 01-network-manager-all.yaml 01-network-manager-all.yaml.000` _back it up_
* $ `sudo nano 01-network-manager-all.yaml`
* Enter the text below: **Indentation is important**
```
    network:
      version: 2
      renderer: networkd
      ethernets:
        eno1: # Network Identified Above
          dhcp4: no
          addresses: [192.168.2.12/24] # Your static IP and netmask
          gateway4: 192.168.2.1 # Your router's IP
          nameservers:
            addresses: [192.168.2.1, 8.8.8.8, 8.8.4.4] # DNS server IPs
```
* $ `sudo netplan apply`
* $ 'ip a' # to test

_NOTE: Gateway4 is depricated. Address as a Default Route instead_


