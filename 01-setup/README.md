# VirtualBox network configuration

Each VM will have two network adapters.

|Adapter|Mode|Purpose|
| :--- | :---: | ---: |
|Adapter 1|NAT|Download packages and access internet|
|Adapter 2|	Host-only|Communication between lab servers|

For the host-only network:

- Network: 10.10.10.0/24
- Host adapter: 10.10.10.1
- Subnet mask: 255.255.255.0
- VirtualBox DHCP server: Disabled
- own DHCP server will handle client leases. (for now DCHP done by host only network)

![Host only network setup 1](images/01-image.png)
![Host only network setup 2 (DHCP)](images/02-image.png)
![NAT setup 1](images/03-image.png)

# VM setup
- Download iso for ubuntu server from website.
- open VMware, select create VM and then select iso image.
- configure properties

![configuration 1](images/04-image.png)
![configuration 2](images/05-image.png)
- create two network interface

![network setup 1](images/06-image.png)
![network setup 2](images/07-image.png)
- select appropriate setting.

![after setup](images/08-image.png)
- network setup in vm
```bash
ip -br addr
```
![ip addr](images/09-image.png)
- Permanent IP via Netplan for NAT first. 
```bash
sudo ip link set ens33 up
sudo netplan set ethernets.ens33.dhcp4=true

sudo apt update
sudo apt install vim
```
- now set up ip address for host only network. Open the config file (filename may vary, e.g., 00-installer-config.yaml or 50-cloud-init.yaml):
```bash
sudo vi /etc/netplan/00-installer-config.yaml

network:
  version: 2
  ethernets:
    ...
    ens34:
      dhcp4: false
      addresses:
        - 10.10.10.10/24
      routes:
        - to: default
          via: 10.10.10.1
```
- save and apply
```bash
sudo netplan try
sudo netplan apply

ip -br addr
```
![ip addr](images/10-image.png)


### Do this same for other Virtual machines also.