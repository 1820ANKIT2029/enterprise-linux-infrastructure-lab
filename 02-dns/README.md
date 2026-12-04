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

# BIND dns for local network setup (primary)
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
# named.conf.options

acl "trusted" {
    localhost;
    10.10.10.0/24;
};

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
        trusted;
    };

    # Restrict cache access
    allow-query-cache {
        trusted;
    };

    # Enables recursive DNS resolution
    recursion yes;

    allow-recursion {
        trusted;
    };

    # Sends external DNS queries to upstream resolvers
    forwarders {
        1.1.1.1;
        8.8.8.8;
    };

    # Enables DNSSEC validation.
    dnssec-validation auto;
    
    auth-nxdomain no;
};
```

```conf
# named.conf.local
zone "lab.ankit.home.arpa" {
    # DC01 owns the original zone files
    type primary;
    file "/etc/bind/db.lab.ankit.home.arpa";

    # Only DC02 can request zone transfers
    allow-transfer {
        10.10.10.11;
    };

    # Notify DC02 when records change
    also-notify {
        10.10.10.11;
    };

    # Enable DNS notifications
    notify yes;
};

# reverse
zone "10.10.10.in-addr.arpa" {
    type primary;
    file "/etc/bind/db.10.10.10";

    allow-transfer {
        10.10.10.11;
    };

    also-notify {
        10.10.10.11;
    };

    notify yes;
};
```
- Create DNS zone records
```bash
sudo vi /etc/bind/db.lab.ankit.home.arpa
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
@       IN  NS      dc02.lab.ankit.home.arpa.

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

; Aliases
www     IN CNAME app01.lab.home.arpa.
```

- Create reverse zone file. The reverse zone converts IP addresses back into hostnames.
```bash
sudo vi /etc/bind/db.10.10.10
```
```conf
$TTL 3600

@ IN SOA dc01.lab.ankit.home.arpa. admin.lab.ankit.home.arpa. (
    2026120301
    3600
    900
    604800
    300
)

@ IN NS dc01.lab.ankit.home.arpa.
@ IN NS dc02.lab.ankit.home.arpa.

10 IN PTR dc01.lab.ankit.home.arpa.
11 IN PTR dc02.lab.ankit.home.arpa.
20 IN PTR app01.lab.ankit.home.arpa.
30 IN PTR storage01.lab.ankit.home.arpa.
31 IN PTR storage02.lab.ankit.home.arpa.
32 IN PTR storage03.lab.ankit.home.arpa.
100 IN PTR client01.lab.ankit.home.arpa.
```

- Validate primary configuration
```bash
sudo named-checkconf
sudo named-checkzone lab.ankit.home.arpa /etc/bind/db.lab.ankit.home.arpa
sudo named-checkzone 10.10.10.in-addr.arpa /etc/bind/db.10.10.10
```

- set ownership and permissions:
```bash
sudo chown root:bind /etc/bind/db.lab.ankit.home.arpa
sudo chmod 640 /etc/bind/db.lab.ankit.home.arpa
sudo chown root:bind /etc/bind/db.10.10.10
sudo chmod 640 /etc/bind/db.db.10.10.10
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
dig @10.10.10.10 -x 10.10.10.30
```

# Configure Secondary server (on DC02)
- Secondary server does not maintain manually edited copies of the zone files. It obtains them from Primary server using DNS zone transfers.
- Configure global options 
```bash
sudo vi /etc/bind/named.conf.options
```

```conf
acl "trusted" {
    localhost;
    10.10.10.0/24;
};

options {
    directory "/var/cache/bind";

    listen-on port 53 {
        127.0.0.1;
        10.10.10.11;
    };

    listen-on-v6 { none; };

    allow-query {
        trusted;
    };

    recursion yes;

    allow-recursion {
        trusted;
    };

    allow-query-cache {
        trusted;
    };

    forwarders {
        1.1.1.1;
        8.8.8.8;
    };

    dnssec-validation auto;

    auth-nxdomain no;
};
```

- Configure secondary zonesx
```bash
sudo vi /etc/bind/named.conf.local
```
```bash
zone "lab.ankit.home.arpa" {
    # This server is a secondary DNS
    type secondary;

    # Local storage for transferred zone
    file "/var/cache/bind/db.lab.ankit.home.arpa";

    # Primary DNS server address
    masters {
        10.10.10.10;
    };
};

zone "10.10.10.in-addr.arpa" {
    type secondary;

    file "/var/cache/bind/db.10.10.10";

    masters {
        10.10.10.10;
    };
};
```

- Validate and restart
```bash
sudo named-checkconf
sudo systemctl restart bind9
sudo systemctl status bind9
sudo journalctl -u bind9 -f
```

- Verify transferred zone files
```bash
sudo ls -lh /var/cache/bind/

# expected
# db.lab.home.arpa
# db.10.10.10
```

- Configure firewall on both DNS servers
```bash
sudo ufw status

# if ufw enabled
sudo ufw allow from 192.168.56.0/24 to any port 53 proto udp
sudo ufw allow from 192.168.56.0/24 to any port 53 proto tcp
```

# Configure CLIENT01
- Client IP: 10.10.10.100/24

```conf
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: true

    ens34:
      dhcp4: false
      addresses:
        - 10.10.10.100/24
      nameservers:
        search:
          - lab.ankit.home.arpa
        addresses:
          - 10.10.10.10
          - 10.10.10.11
```
```bash
sudo netplan generate
sudo netplan try
sudo netplan apply

resolvectl status
```

# Reference
- [BIND documentation](https://bind9.readthedocs.io/en/latest/chapter1.html)
- [named.conf Configuration reference](https://bind9.readthedocs.io/en/latest/reference.html)
- [Ubuntu DNS setup](https://ubuntu.com/server/docs/how-to/networking/install-dns/)
- [Root Server](https://root-servers.org/)