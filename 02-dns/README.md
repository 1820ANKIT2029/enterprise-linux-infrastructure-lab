# DNS (Domain Name System)
- A way to map or translate an unfriendly numerical IP address into a human-friendly format.
- DNS naming system is organized as a tree structure comprised of multiple levels (Root Domain, Top-Level Domains (TLDs), Second-Level Domains (SLDs), Country Code Top-Level Domains (ccTLDs))

![DNS tree image](https://bind9.readthedocs.io/en/latest/_images/dns-tree.png)
- The process of converting a domain name to a result (typically an IP address, though other types of data may be obtained) is generically called **name resolution**, and is handled by **resolvers** (also known as **caching name servers** and many other terms).

![Authoritative Name Servers and Name Resolution](https://bind9.readthedocs.io/en/latest/_images/name-resolution.png)

## DNS Protocol and Queries
- DNS queries use the UDP protocol over the reserved port 53
- Query type: **Recursive query** and **Iterative query**


# BIND
- The Berkeley Internet Name Domain (BIND) software implements a domain name server for a number of operating systems.
- BIND 9 can be configured (using its named.conf file) as **an authoritative name server**, **a resolver**, and, on supported hosts, **a stub resolver**.
- 

# BIND dns for local network setup
- according to netork topology defined
- Install Bind. Name of Dns service is named.
```bash
sudo apt update

sudo apt install bind9 bind9-utils dnsutils -y

sudo systemctl enable --now named
```
- Configure BIND. The named.conf file is the main BIND configuration file.
- The general format of the named.conf file is as follows:
```conf
statement {
    clauses; // comments
};
```
- The following are some of the more frequently used statement keywords.

|Keyword|Description|
|:---|:---|
|acl|Access Control List—determines what kind of access others have to your DNS server.|
|include|Allows you to include another file and have that file treated as part of the normal named.conf file.|
|logging|Specifies what information gets logged and what gets ignored. For logged information, you can also specify where the information is logged.|
|options|Specifies configuration directives that affect the overall server operations.|
|controls|Allows you to declare control channels for use by the rndc utility.|
|server|Sets server-specific configuration options.|
|zone|Defines a DNS zone.|

```bash
sudo vi /etc/bind/named.conf
```
```conf
# named.conf 

options {
    directory "/var/cache/bind";

    # BIND listens on the DNS server's IP
    listen-on port 53 {
        127.0.0.1;
        10.10.10.10;
    };

    listen-on-v6 { none; };

    # Only local network clients can query it
    allow-query {
        localhost;
        10.10.10.0/24;
    };

    # Enables recursive DNS resolution
    recursion yes;

    allow-recursion {
        localhost;
        10.10.10.0/24;
    };

    # Sends external DNS queries to upstream resolvers
    forwarders {
        1.1.1.1;
        8.8.8.8;
    };

    # Enables DNSSEC validation.
    dnssec-validation auto;
};

zone "lab.ankit.home.arpa" {
    type master;
    file "/etc/bind/db.lab.ankit.home.arpa";
};
```
- Create DNS zone records
```bash
sudo nano /etc/bind/db.lab.ankit.home.arpa
```
```db
$TTL 86400

@   IN  SOA dc01.lab.ankit.home.arpa. admin.lab.ankit.home.arpa. (
        2026120301
        3600
        1800
        604800
        86400
)

; Name Server
@       IN  NS      dc01.lab.ankit.home.arpa.

; Primary DNS/LDAP/DHCP Server
dc01   IN  A       10.10.10.10

; Secondary  DNS Server
dc02   IN  A       10.10.10.11

; Application Server
app01   IN  A      10.10.10.20

; Storage servers
storage01    IN  A      10.10.10.30
storage02    IN  A      10.10.10.31
storage03    IN  A      10.10.10.32

; Client
client01 IN A       10.10.10.100
```
- set ownership and permissions:
```bash
sudo chown root:bind /etc/bind/db.lab.ankit.home.arpa
sudo chmod 640 /etc/bind/db.lab.ankit.home.arpa
```
- Restart
```bash
sudo systemctl restart named
sudo systemctl status named
```
- if UFW is enabled
```bash
sudo ufw allow from 10.10.10.0/24 to any port 53
```
- Test DNS resolution
```bash
dig @10.10.10.10 app01.lab.ankit.home.arpa
```

# Reference
- [BIND documentation](https://bind9.readthedocs.io/en/latest/chapter1.html)
- [named.conf Configuration reference](https://bind9.readthedocs.io/en/latest/reference.html)
- [Root Server](https://root-servers.org/)