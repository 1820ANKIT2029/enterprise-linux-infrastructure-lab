# DHCP
- A network management protocol that automatically assigns IP addresses and network settings—such as subnet masks, default gateways, and DNS servers to devices joining an IP network.
-  It operates over UDP ports 67 (server) and 68 (client) for both IPv4 and IPv6
- DHCP works using a client–server model where the client requests network setting, the server allocates them from an address pool, and the settings are delivered as options for a fixed lease time.

# Kea
- Kea is a modular DHCP server solution.

# Kea DHCP setup steps 
- on 10.10.10.10 DC01
- install Kea DHCP
```bash
sudo apt update
sudo apt install kea -y
```
- This installs the Kea components, including DHCPv4, DHCPv6, Control Agent and DHCP-DDNS.
- Enable it
```bash
sudo systemctl enable kea-dhcp4-server
systemctl status kea-dhcp4-server
```
- Main configuration file: /etc/kea/kea-dhcp4.conf
- copy and paste config for ./kea-dhcp4.conf to /etc/kea/kea-dhcp4.conf
```bash
sudo vi /etc/kea/kea-dhcp4.conf
```
- Understand the configuration

|Parameter|Meaning|
|:---|:---|
|interfaces|Network interface Kea listens on|
|subnet|DHCP-managed subnet|
|pools|Dynamic IP allocation range|
|valid-lifetime|Default lease duration|
|max-valid-lifetime|Maximum lease duration|
|domain-name-servers|DNS servers given to clients|
|domain-name|DHCP domain option|
|omain-search|DNS search suffix|
|lease-database|Persistent lease storage|
|authoritative|Kea is authoritative for this subnet|

- Validate and start Kea
```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```
- If successful, start Kea:
```bash
sudo systemctl restart kea-dhcp4-server
```
- Configure firewall
```bash
sudo ufw status
sudo ufw allow in on enp0s8 \
from 192.168.56.0/24 \
to any port 67 proto udp
```

# Configure CLIENT to use DHCP
- On CLIENT, edit Netplan:
```bash
sudo vi /etc/netplan/00-cloud-init.yaml
```
```conf
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: true

    ens34:
      dhcp4: true
```
- Apply
```bash
sudo netplan generate
sudo netplan try
sudo netplan apply
```
- reboot CLIENT
- Capture DHCP packets
```bash
sudo tcpdump -ni ens34 -vvv 'udp port 67 or udp port 68'
```

# Integrate Kea with BIND DNS (Dynamic DNS)
- now DHCP lease create DNS records.
- Kea DHCP automatically updates BIND DNS records when clients obtain, renew, or release IP addresses.
- How the update works
    - CLIENT01 sends a DHCPDISCOVER request.
    - Kea DHCPv4 assigns an address and records the lease.
    - Kea DHCPv4 sends a DHCP-DDNS request to Kea D2.
    - Kea D2 generates DNS UPDATE messages for the forward and reverse zones.
    - BIND checks the TSIG signature and zone permissions.
    - BIND updates its zone data and increments the SOA serial.
    - DNS02 receives the changes through zone transfer.
- Lab values

|Component|Address / value|
|:---|:---|
|DNS primary|10.10.10.10|
|DNS secondary|10.10.10.11|
|DHCP|10.10.10.10|
|DHCP pool|10.10.10.100–199|
|Forward zone|lab.ankit.home.arpa|
|Reverse zone|10.10.10.in-addr.arpa|
|D2 service|DHCP, UDP 53001|
|DNS update target|DNS, TCP/UDP 53|

- Configure BIND for authenticated updates
  - Generate the TSIG key on DNS (Run on DC01 10.10.10.10)
    ```bash
    sudo apt update

    sudo mkdir -p /etc/bind/keys

    sudo tsig-keygen -a hmac-sha256 kea-ddns. | sudo tee /etc/bind/keys/kea-ddns.key

    sudo chown root:bind /etc/bind/keys/kea-ddns.key
    sudo chmod 640 /etc/bind/keys/kea-ddns.key
    ```
  - Include the key in BIND. On DC01, edit
    ```bash
    sudo vi /etc/bind/named.conf.local
    ```
    ```conf
    include "/etc/bind/keys/kea-ddns.key";
    ```
    - Allow authenticated DNS updates. Inside your existing lab.ankit.home.arpa primary zone declaration, add:
    ```conf
    update-policy {
        grant kea-ddns. zonesub A AAAA PTR;
    };
    ```
    - Do the same inside your existing reverse zone declaration for 10.10.10.in-addr.arpa:
    ```conf
    update-policy {
        grant kea-ddns. zonesub A AAAA PTR;
    };
    ```
    - Validate and reload BIND
    ```bash
    sudo named-checkconf
    sudo systemctl reload named
    sudo systemctl status named
    ```
    
- Install Kea D2 on DC01
```bash
sudo apt update
sudo apt install kea -y
kea-dhcp-ddns -V
systemctl list-unit-files | grep kea
```
- The D2 configuration file is: /etc/kea/kea-dhcp-ddns.conf
- The service is generally named: kea-dhcp-ddns-server
- Copy the TSIG key from DNS server to DHCP server
```bash
sudo mkdir -p /etc/kea/keys
sudo touch /etc/kea/keys/kea-ddns.key
sudo install -o root -g _kea -m 640 /etc/bind/keys/kea-ddns.key /etc/kea/keys/kea-ddns.key
sudo awk -F'"' '/secret/ {print $2}' /etc/bind/keys/kea-ddns.key | sudo tee /etc/kea/keys/kea-ddns.key > /dev/null
sudo chown root:_kea /etc/kea/keys/kea-ddns.key
sudo chmod 640 /etc/kea/keys/kea-ddns.key
```
- Create the D2 configuration. copy from ./kea-dhcp-ddns.conf to /etc/kea/kea-dhcp-ddns.conf
```bash
sudo vi /etc/kea/kea-dhcp-ddns.conf
```
- Validate the D2 configuration
```bash
sudo kea-dhcp-ddns -t /etc/kea/kea-dhcp-ddns.conf
sudo systemctl enable kea-dhcp-ddns-server
sudo systemctl restart kea-dhcp-ddns-server
sudo systemctl status kea-dhcp-ddns-server --no-pager
```
- add delay start
```bash
sudo systemctl edit kea-dhcp4-server.service
```
```bash
[Service]
ExecStartPre=/bin/sleep 15
```
```bash
sudo systemctl daemon-reload
sudo systemctl restart kea-dhcp4-server.service
```

# Reference
- [DHCP protocol](https://www.geeksforgeeks.org/computer-networks/dynamic-host-configuration-protocol-dhcp/)
- [Kea Dhcp](https://www.isc.org/kea/)
- [Kea Documentation](https://kea.readthedocs.io/en/stable/arm/intro.html)