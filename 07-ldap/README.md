# LDAP (Lightweight Directory Access Protocol)
- It is an application-layer protocol used to access and manage information stored in a centralized directory.
- In practice, it acts as the "phonebook" protocol for organizations - allowing applications and systems to verify user credentials (authentication) and look up user attributes, group memberships, and device details (authorization and directory lookup).
- Eg: company has 200 employees
  - Without LDAP, you might create 200 separate user accounts on each Linux server.
  - With LDAP, employees are maintained in a centralized directory, and authorized systems can authenticate against that directory.

## How LDAP Organizes Data
- LDAP directory is optimized for high-speed reads and organizes entries in a hierarchical tree structure called a **Directory Information Tree**.
- Entry: A single object in the directory (such as a person, printer, or security group), defined by a collection of attributes.
- Attributes: Key-value pairs attached to an entry (e.g., cn: Jane Doe, mail: jane@example.com, uid: jdoe).
- Schema: The rulebook that defines which object classes exist and which attributes are required or allowed for each entry.
- Distinguished Name (DN): The unique, full path to an entry from the bottom of the tree up to the root—similar to a full file path or postal address:
  ```bash
    uid=jdoe,ou=Engineering,dc=example,dc=com
  ```
  - uid (User ID): The specific user (jdoe)
  - ou (Organizational Unit): The department or container (Engineering)
  - dc (Domain Component): The domain parts (example.com)

# How LDAP Authentication Works
- When a user logs into an internal app, VPN, or workstation backed by LDAP, the application (acting as an **LDAP client**) communicates with the **LDAP server** using a process called **a Bind operation**.
  - User enters username and password.
  - CLIENT01 identifies the LDAP server.
  - Client searches LDAP for the user's DN.
  - Client performs LDAP Bind using the user's credentials.
  - LDAP server verifies the credentials.
  - LDAP returns authentication success or failure.
  - PAM/NSS integration provides the local login session and user information.
- LDAP ports

|Port|	Protocol|	Purpose|
|:---|:---|:---|
|389	|TCP	|LDAP|
|636	|TCP	|LDAPS|
|389	|TCP	|StartTLS upgrade|

# OpenLDAP
- OpenLDAP Software is an open source implementation of the Lightweight Directory Access Protocol.

# OpenLDAP setup steps
- Directory structure:
```text
dc=lab,dc=ankit,dc=home,dc=arpa
|
+-- ou=people
|     +-- uid=ankit
|     +-- uid=rahul
|
+-- ou=groups
|     +-- cn=engineering
|     +-- cn=hr
|     +-- cn=finance
|
+-- ou=services
```
- Install and configure OpenLDAP server.
```bash
# connect to DC01
ssh ankit@10.10.10.10

# Verify hostname
hostnamectl
hostname -f
# expect: dc01.lab.ankit.home.arpa

# if necessary, set hostname
sudo hostnamectl set-hostname dc01.lab.ankit.home.arpa

sudo vi /etc/hosts

# add
10.10.10.10 dc01.lab.ankit.home.arpa dc01
10.10.10.11 dc02.lab.ankit.home.arpa dc02

# install
sudo apt update
sudo apt install slapd ldap-utils -y
sudo systemctl status slapd
```
- Configure LDAP domain
```bash
sudo dpkg-reconfigure slapd

# Use these settings:
# Omit OpenLDAP server configuration? -> No
# DNS domain name -> lab.ankit.home.arpa
# Organization name -> Ankit Enterprise
# Administrator password -> Choose a strong password
# Database backend -> MDB
# Remove database when slapd is purged? -> No
# Move old database? -> Yes, if prompted

sudo systemctl restart slapd
sudo systemctl enable slapd
```
- Your LDAP suffix will now be: `dc=lab,dc=ankit,dc=home,dc=arpa`
- Administrator DN: `cn=admin,dc=lab,dc=ankit,dc=home,dc=arpa`
- Verify LDAP installation
```bash
ldapsearch -x -LLL \
  -H ldap://localhost \
  -b "dc=lab,dc=ankit,dc=home,dc=arpa" dn

# expect
# dn: dc=lab,dc=ankit,dc=home,dc=arpa

ldapwhoami -x \
  -H ldap://localhost \
  -D "cn=admin,dc=lab,dc=ankit,dc=home,dc=arpa" \
  -W

# expect
# dn:cn=admin,dc=lab,dc=ankit,dc=home,dc=arpa
```
- Useful LDAP commands:

| Command | Purpose |
| :--- | :--- |
| `ldapsearch` | Search directory entries |
| `ldapadd` | Add entries |
| `ldapmodify` | Modify entries |
| `ldapdelete` | Delete entries |
| `ldapwhoami` | Verify identity |
| `slappasswd` | Generate password hashes |

- Configure LDAP client defaults. This allows LDAP utilities to use your lab's default directory and server. On DC01. 
```bash
sudo vi /etc/ldap/ldap.conf

# add in file
BASE dc=lab,dc=ankit,dc=home,dc=arpa
URI ldap://dc01.lab.ankit.home.arpa
```

- Create LDAP Organizational Units. Create a file and add
```bash
vi base.ldif
```
```text
dn: ou=people,dc=lab,dc=ankit,dc=home,dc=arpa
objectClass: organizationalUnit
ou: people

dn: ou=groups,dc=lab,dc=ankit,dc=home,dc=arpa
objectClass: organizationalUnit
ou: groups

dn: ou=services,dc=lab,dc=ankit,dc=home,dc=arpa
objectClass: organizationalUnit
ou: services
```
- understanding base.ldif
  - dn identifies the entry.
  - objectClass defines the type of entry.
  - ou specifies the organizational unit name.
- add these entities
```bash
ldapadd -x -W \
  -D "cn=admin,dc=lab,dc=ankit,dc=home,dc=arpa" \
  -f base.ldif

# verify
ldapsearch -x -LLL \
  -b "dc=lab,dc=ankit,dc=home,dc=arpa" \
  "(objectClass=organizationalUnit)" dn
```
- Create enterprise department groups. 
```bash
# create
vi groups.ldif
```
```text
dn: cn=engineering,ou=groups,dc=lab,dc=ankit,dc=home,dc=arpa
objectClass: top
objectClass: posixGroup
cn: engineering
gidNumber: 20001

dn: cn=hr,ou=groups,dc=lab,dc=ankit,dc=home,dc=arpa
objectClass: top
objectClass: posixGroup
cn: hr
gidNumber: 20002

dn: cn=finance,ou=groups,dc=lab,dc=ankit,dc=home,dc=arpa
objectClass: top
objectClass: posixGroup
cn: finance
gidNumber: 20003
```
```bash
# add groups
ldapadd -x -W \
  -D "cn=admin,dc=lab,dc=ankit,dc=home,dc=arpa" \
  -f groups.ldif

# verify
ldapsearch -x -LLL \
  -b "ou=groups,dc=lab,dc=ankit,dc=home,dc=arpa" \
  "(objectClass=posixGroup)" cn gidNumber
```
- Create LDAP employee accounts (actual employee accounts). For Linux authentication, the user entries need POSIX attributes.

| Attribute | Purpose |
| :--- | :--- |
| `uid` | Login username |
| `uidNumber` | Unique numeric user ID |
| `gidNumber` | Primary group ID |
| `homeDirectory` | Home directory |
| `loginShell` | Login shell |
| `userPassword` | Password hash |

- Create Ankit's account. Generate a password hash. 
```bash
slappasswd

# Enter a strong password and copy the resulting {SSHA}... hash.

vi ankit.ldif
```
```text
dn: uid=ankit01,ou=people,dc=lab,dc=ankit,dc=home,dc=arpa
objectClass: top
objectClass: inetOrgPerson
objectClass: posixAccount
objectClass: shadowAccount
uid: ankit01
cn: Ankit Kumar
sn: Kumar
givenName: Ankit
mail: ankit01@lab.ankit.home.arpa
uidNumber: 20001
gidNumber: 20001
homeDirectory: /home/ankit01
loginShell: /bin/bash
userPassword: {SSHA}REPLACE_WITH_GENERATED_HASH
```
```bash
# Add the account
ldapadd -x -W \
  -D "cn=admin,dc=lab,dc=ankit,dc=home,dc=arpa" \
  -f ankit.ldif
```
- repect same to generate other accounts like rahul.
- Never reuse UID numbers for different people. Keep UID and GID allocations consistent across all Linux machines.

- Add employees to department groups
```bash
vi membership.ldif

# add
dn: cn=engineering,ou=groups,dc=lab,dc=ankit,dc=home,dc=arpa
changetype: modify
add: memberUid
memberUid: ankit
memberUid: rahul

# apply
ldapmodify -x -W \
  -D "cn=admin,dc=lab,dc=ankit,dc=home,dc=arpa" \
  -f membership.ldif

# verify
ldapsearch -x -LLL \
  -b "ou=groups,dc=lab,dc=ankit,dc=home,dc=arpa" \
  "(cn=engineering)" cn gidNumber memberUid
```

# Secure LDAP using TLS
- Why LDAP needs TLS?
  - Normal LDAP on port 389 does not encrypt the connection by itself.
  - Without TLS, passwords and directory information could be exposed to network monitoring.

- Run on DC01. Create a certificate directory. Generate a self-signed certificate:
```bash
sudo mkdir -p /etc/ldap/tls

sudo openssl req -x509 -nodes \
  -days 365 \
  -newkey rsa:3072 \
  -keyout /etc/ldap/tls/ldap.key \
  -out /etc/ldap/tls/ldap.crt \
  -subj "/CN=dc01.lab.ankit.home.arpa" \
  -addext "subjectAltName=DNS:dc01.lab.ankit.home.arpa,IP:10.10.10.10"

# set permission
sudo chown root:openldap /etc/ldap/tls/ldap.key
sudo chmod 640 /etc/ldap/tls/ldap.key

sudo chown root:root /etc/ldap/tls/ldap.crt
sudo chmod 644 /etc/ldap/tls/ldap.crt

# verify
sudo openssl x509 \
  -in /etc/ldap/tls/ldap.crt \
  -noout -subject -dates -ext subjectAltName
```
- Configure OpenLDAP to use TLS
```bash
vi tls.ldif

# add
dn: cn=config
changetype: modify
replace: olcTLSCACertificateFile
olcTLSCACertificateFile: /etc/ldap/tls/ldap.crt
-
replace: olcTLSCertificateFile
olcTLSCertificateFile: /etc/ldap/tls/ldap.crt
-
replace: olcTLSCertificateKeyFile
olcTLSCertificateKeyFile: /etc/ldap/tls/ldap.key

# Apply configuration
sudo ldapmodify -Y EXTERNAL \
  -H ldapi:/// \
  -f tls.ldif

# restart 
sudo systemctl restart slapd
sudo systemctl status slapd
```
- Configure LDAP listeners
```bash
sudo cat /etc/default/slapd

# For StartTLS, the listener configuration should include: SLAPD_SERVICES="ldap:/// ldapi:///"

# to enable LDAPS as well
# SLAPD_SERVICES="ldap:/// ldapi:/// ldaps:///"
```
- Configure firewall on DC01. Allow LDAP connections from your internal lab network only.
```bash
sudo ufw allow from 10.10.10.0/24 to any port 389 proto tcp
# If you enabled LDAPS
sudo ufw allow from 10.10.10.0/24 to any port 636 proto tcp

sudo ufw status verbose
```
- Test TLS locally.
```bash
ldapwhoami -x -ZZ \
  -H ldap://dc01.lab.ankit.home.arpa
```
# Configure LDAP client authentication
- Until now, we have created LDAP users and groups, but Linux machines do not automatically know how to use those accounts.
- We need two integrations:
  - NSS (Name Service Switch): Allows Linux to look up users and groups from LDAP.
  - PAM (Pluggable Authentication Modules): Allows Linux services to authenticate users using LDAP through an authentication provider.
- Understand NSS, PAM and SSSD

| Component | Responsibility |
| :--- | :--- |
| `NSS` | Resolves UID, GID, usernames and groups |
| `PAM` | Authentication and login-session policies |
| `SSSD` | Communicates with LDAP and caches identity information |
| `OpenLDAP` | Stores employee directory entries |

- Prepare CLIENT01
```bash
ssh ankit@10.10.10.100

# check DNS
getent hosts dc01.lab.ankit.home.arpa

# Test connectivity:
nc -zv 10.10.10.10 389

# If nc is missing
sudo apt install netcat-openbsd -y

# Install SSSD and LDAP client packages
# LDAP communication through SSSD.
# NSS user/group resolution.
# PAM authentication integration.
# LDAP troubleshooting utilities.
sudo apt update
sudo apt install \
  sssd-ldap sssd-tools \
  libnss-sss libpam-sss \
  ldap-utils -y

```

- Configure certificate trust on CLIENT01. Copy the LDAP certificate from DC01. From CLIENT01:
```bash
scp ankit@10.10.10.10:/etc/ldap/tls/ldap.crt \
  /tmp/dc01-ldap.crt

sudo cp /tmp/dc01-ldap.crt \
  /usr/local/share/ca-certificates/dc01-ldap.crt

# Update trusted certificates
sudo update-ca-certificates

# Expected output should indicate that one certificate was added
```
- Configure OpenLDAP client utilities.
```bash
sudo vi /etc/ldap/ldap.conf
```
```conf
BASE dc=lab,dc=ankit,dc=home,dc=arpa

URI ldap://dc01.lab.ankit.home.arpa

TLS_CACERT /etc/ssl/certs/ca-certificates.crt
TLS_REQCERT demand
```
- Test StartTLS
```bash
ldapwhoami -x -ZZ \
  -H ldap://dc01.lab.ankit.home.arpa

# Expected: anonymous
```
- note: This confirms that an anonymous LDAP identity was established over a verified TLS connection. It does not mean an employee has authenticated yet.

# Configure SSSD
- on client01
- Create the configuration file:
```bash
sudo vi /etc/sssd/sssd.conf
```
- Add
```conf
[sssd]
config_file_version = 2
services = nss, pam
domains = lab.ankit.home.arpa

[domain/lab.ankit.home.arpa]

id_provider = ldap
auth_provider = ldap
access_provider = permit

ldap_uri = ldap://dc01.lab.ankit.home.arpa
ldap_search_base = dc=lab,dc=ankit,dc=home,dc=arpa
ldap_schema = rfc2307
ldap_id_use_start_tls = true

ldap_tls_cacert = /etc/ssl/certs/ca-certificates.crt
ldap_tls_reqcert = demand

cache_credentials = true

enumerate = false
use_fully_qualified_names = false
fallback_homedir = /home/%u
default_shell = /bin/bash
```
```bash
# Set ownership and permissions
sudo chown root:root /etc/sssd/sssd.conf
sudo chmod 600 /etc/sssd/sssd.conf

# Enable and start SSSD
sudo systemctl enable --now sssd

# Check
sudo systemctl status sssd

# Validate
sudo sssctl config-check

# Expected: Issues identified by validators: 0
```
- note: access_provider = permit will change to department-based login restrictions

# Configure NSS
- on client01
```bash
sudo vi /etc/nsswitch.conf

# Ensure these entries include sss:
# passwd:         files systemd sss
# group:          files systemd sss
# shadow:         files systemd sss

# This tells Linux to check its local databases and then query SSSD for additional users and groups.
```

# Configure PAM and automatic home directories
- Run
```bash
sudo pam-auth-update

# In the interactive screen, ensure:
### SSS Authentication is enabled.
### Create home directory on login is enabled.

sudo pam-auth-update --enable sss --enable mkhomedir
# Check that the PAM configuration contains the pam_mkhomedir module
grep -R mkhomedir /etc/pam.d/common-session*

# Restart SSSD:
sudo systemctl restart sssd
```

# Test LDAP authentication
- Verify LDAP users from CLIENT01
```bash
getent passwd ankit01

# Expected output similar to:
# ankit01:x:20001:20001:Ankit Kumar:/home/ankit:/bin/bash
```
```bash
getent passwd rahul

# Check user identity
id ankit01

# Expected: uid=20001(ankit01) gid=20001(engineering) groups=20001(engineering)

# Check group
getent group engineering

# Expected: engineering:x:20001:ankit01,rahul
```
- These tests confirm that NSS can retrieve LDAP user and group information.

# Test actual login
- test whether an LDAP employee can log into CLIENT01.
```bash
su - ankit01
# Enter Ankit01's LDAP password.

# If successful, check:
whoami
# Expected: /home/ankit01

#Check groups:
groups
# Expected: ankit01 engineering

#Exit
exit
```
- Test SSH login, From another VM or terminal.
```bash
ssh ankit01@client01.lab.ankit.home.arpa
# or
ssh ankit01@10.10.10.100
```
- If authentication succeeds, your LDAP integration with SSH is working.

# Test LDAP queries directly
- You can also query LDAP without using Linux NSS.
- From CLIENT01: 
```bash
# Search for all employees
ldapsearch -x -LLL -ZZ \
  -H ldap://dc01.lab.ankit.home.arpa \
  -b "ou=people,dc=lab,dc=ankit,dc=home,dc=arpa" \
  "(objectClass=inetOrgPerson)" \
  uid cn mail

# Search for ankit01
ldapsearch -x -LLL -ZZ \
  -H ldap://dc01.lab.ankit.home.arpa \
  -b "dc=lab,dc=ankit,dc=home,dc=arpa" \
  "(uid=ankit01)"

# Search for Engineering group
ldapsearch -x -LLL -ZZ \
  -H ldap://dc01.lab.ankit.home.arpa \
  -b "ou=groups,dc=lab,dc=ankit,dc=home,dc=arpa" \
  "(cn=engineering)"

# Authenticate as Ankit directly
ldapwhoami -x -ZZ \
  -H ldap://dc01.lab.ankit.home.arpa \
  -D "uid=ankit01,ou=people,dc=lab,dc=ankit,dc=home,dc=arpa" \
  -W
# expected: dn:uid=ankit,ou=people,dc=lab,dc=ankit,dc=home,dc=arpa
```

# Enterprise LDAP administration
- Add a new employee.Suppose a new employee joins the Finance department.
- Employee:
```
Name: Aman Kumar
Username: aman
Department: Finance
UID: 20003
GID: 20003
```
```bash
# Generate password hash
slappasswd

# Create aman.ldif: copy content from ./aman.ldif and paste 
vi aman.ldif

# add
ldapadd -x -W \
  -D "cn=admin,dc=lab,dc=ankit,dc=home,dc=arpa" \
  -f aman.ldif

# Add Aman to Finance
vi aman-group.ldif

# add
dn: cn=finance,ou=groups,dc=lab,dc=ankit,dc=home,dc=arpa
changetype: modify
add: memberUid
memberUid: aman

# apply
ldapmodify -x -W \
  -D "cn=admin,dc=lab,dc=ankit,dc=home,dc=arpa" \
  -f aman-group.ldif

# Verify from CLIENT01
getent passwd aman
id aman
```

# Change an employee password. 
- Use ldappasswd.
```bash
ldappasswd -x -ZZ \
  -H ldap://dc01.lab.ankit.home.arpa \
  -D "cn=admin,dc=lab,dc=ankit,dc=home,dc=arpa" \
  -W \
  -S \
  "uid=ankit01,ou=people,dc=lab,dc=ankit,dc=home,dc=arpa"
```

# Disable an employee account
- Suppose Ankit leaves the organization
- We can temporarily disable his account by replacing the password hash with a random unusable value or by applying an account-locking policy.
- replace the password with a random unknown value.
```bash
slappasswd

# then create
vi disable-ankit.ldif
```
```conf
dn: uid=ankit,ou=people,dc=lab,dc=ankit,dc=home,dc=arpa
changetype: modify
replace: userPassword
userPassword: {SSHA}REPLACE_WITH_RANDOM_HASH
```
```bash
# apply
ldapmodify -x -W \
  -D "cn=admin,dc=lab,dc=ankit,dc=home,dc=arpa" \
  -f disable-ankit.ldif
```

# Backup LDAP database
- LDAP data is critical enterprise infrastructure.
- Create a backup directory.
```bash
sudo mkdir -p /backup/ldap

# Export directory data
sudo slapcat \
  -b "dc=lab,dc=ankit,dc=home,dc=arpa" \
  -l /backup/ldap/directory.ldif

# Export configuration
sudo slapcat -n 0 \
  -l /backup/ldap/config.ldif

# Check
ls -lh /backup/ldap/
```
- Protect backups because they contain sensitive directory information, including password hashes.
- For disaster recovery, also protect the backup files, encryption keys and TLS private keys, and test restoration on a separate server.

# What comes after basic LDAP?
| Phase | Topic | implement |
| :--- | :--- | :--- |
| `1` | OpenLDAP | Primary directory |
| `2` | SSSD | Centralized Linux login |
| `3` | LDAP ACL | Fine-grained access permissions |
| `4` | LDAP replication | DC01 → DC02 |
| `5` | Failover | Multiple LDAP servers |
| `6` | Group-based authorization | Engineering, HR, Finance access |
| `7` | SSH integration | LDAP-based SSH authentication |
| `8` | Apache integration | LDAP-backed web authentication |
| `9` | Samba integration | Centralized identity for file sharing |
| `10` | Backup and recovery | Directory disaster recovery |

# Reference
- [LDAP](https://en.wikipedia.org/wiki/Lightweight_Directory_Access_Protocol)
- [For understanding and learning LDAP](https://ldap.com/)
- [OpenLDAP website](https://www.openldap.org/)
- [LDAP System Administration](https://www.oreilly.com/library/view/ldap-system-administration/1565924916/)