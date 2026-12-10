# Samba
- Samba is open-source software that lets Linux and Unix servers share files and printers with Windows (and macOS/Linux) computers over a network.
- NFS vs. Samba: Quick Comparison

| Feature | NFS | Samba (SMB/CIFS) |
| :--- | :--- | :--- |
| **Primary Clients** | Linux / Unix | Windows (also works on macOS & Linux) |
| **Authentication** | Matches Linux UID/GID numbers (or Kerberos) | Dedicated Samba passwords (`smbpasswd`) or Active Directory |
| **Configuration File** | `/etc/exports` | `/etc/samba/smb.conf` |
| **Performance** | Very fast for Linux-to-Linux workloads | Slightly higher overhead, optimized for Windows semantics & file locking |

# Samba Server setup steps
- Log in to STORAGE01.
```bash
ssh ankit@10.10.10.10
```
- Install Samba
```bash
sudo apt update
sudo apt install samba smbclient -y

# Check version
smbd --version

# Check service
sudo systemctl status smbd

# Enable Samba at boot
sudo systemctl enable --now smbd
```
- Configure Samba users. Samba maintains its own password database. A Linux user must exist before that user can be added to Samba's database.
- Add users to Samba:
```bash
sudo smbpasswd -a ankit01
sudo smbpasswd -a aman
sudo smbpasswd -a rahul

# Enable accounts
sudo smbpasswd -e ankit01
sudo smbpasswd -e aman
sudo smbpasswd -e rahul

# List Samba users
sudo pdbedit -L
```
- Configure Samba shares
```bash
sudo vi /etc/samba/smb.conf
```
- Replace the existing configuration with
```text
[global]
   workgroup = WORKGROUP
   server string = Enterprise File Server
   netbios name = STORAGE01

   security = user
   map to guest = Never

   server min protocol = SMB3_00

   interfaces = lo ens33
   bind interfaces only = yes

   log file = /var/log/samba/log.%m
   max log size = 1000

   server role = standalone server

   unix extensions = no

[Engineering]
   path = /srv/nfs/engineering
   browseable = yes
   read only = no

   valid users = @engineering

   force group = engineering
   create mask = 0660
   directory mask = 2770

[HR]
   path = /srv/nfs/hr
   browseable = yes
   read only = no

   valid users = @hr

   force group = hr
   create mask = 0660
   directory mask = 2770

[Finance]
   path = /srv/nfs/finance
   browseable = yes
   read only = no

   valid users = @finance

   force group = finance
   create mask = 0660
   directory mask = 2770
```
- Validate Samba configuration
```bash
testparm -s
```
- Restart Samba services
```bash
sudo systemctl restart smbd

# Enable it at boot
sudo systemctl enable smbd

# Check
sudo systemctl status smbd

# Verify TCP port 445
sudo ss -tlnp | grep 445
```
- Configure firewall
```bash
sudo ufw allow from 10.10.10.0/24 to any port 445 proto tcp
sudo ufw status
```

# Configure Linux Clients
- Configure Ubuntu CLIENT01
```bash
sudo apt update
sudo apt install smbclient cifs-utils -y
smbclient --version
mount.cifs -V
```
- Discover available shares
```bash
smbclient -L //10.10.10.30 -U ankit01

# Expected:
# Sharename       Type
# ---------       ----
# Engineering     Disk
# HR              Disk
# Finance         Disk
```
- Connect interactively
```bash
smbclient //10.10.10.30/Engineering -U ankit01
```
- Inside the SMB prompt
```bash
smb: \> ls
smb: \> mkdir linux-test
smb: \> exit
```
- Verify on STORAGE01
```bash
ls -l /srv/nfs/engineering/

# You should see linux-test
```
- Create Linux mount points. On CLIENT01
```bash
sudo mkdir -p /mnt/samba/engineering
sudo mkdir -p /mnt/samba/hr
sudo mkdir -p /mnt/samba/finance
```
- Configure Samba credentials securely
```bash
sudo mkdir -p /etc/samba/credentials
sudo chmod 700 /etc/samba/credentials

# Create the Engineering credentials file
sudo vi /etc/samba/credentials/engineering
# Add
username=ankit01
password=YOUR_SAMBA_PASSWORD

# Create HR credentials
sudo vi /etc/samba/credentials/hr
# Add
username=aman
password=YOUR_SAMBA_PASSWORD

# Create Finance credentials
sudo vi /etc/samba/credentials/finance
# Add
username=aryan
password=YOUR_SAMBA_PASSWORD

# Protect all files
sudo chmod 600 /etc/samba/credentials/*
```
- Mount Samba shares
```bash
# Mount Engineering
sudo mount -t cifs //10.10.10.30/Engineering \
/mnt/samba/engineering \
-o credentials=/etc/samba/credentials/engineering,vers=3.1.1,uid=1001,gid=1004,file_mode=0660,dir_mode=2770

# Mount HR
sudo mount -t cifs //10.10.10.30/HR \
/mnt/samba/hr \
-o credentials=/etc/samba/credentials/hr,vers=3.1.1,uid=1002,gid=1005,file_mode=0660,dir_mode=2770

# Mount Finance
sudo mount -t cifs //10.10.10.30/Finance \
/mnt/samba/finance \
-o credentials=/etc/samba/credentials/finance,vers=3.1.1,uid=1003,gid=1006,file_mode=0660,dir_mode=2770
```
- Replace the UID/GID values with the actual IDs on CLIENT01
- Configure persistent Samba mounts
```bash
sudo vi /etc/fstab
```
```text
# Samba Engineering
//10.10.10.30/Engineering /mnt/samba/engineering cifs credentials=/etc/samba/credentials/engineering,vers=3.1.1,uid=1001,gid=1004,file_mode=0660,dir_mode=2770,_netdev,nofail,x-systemd.automount 0 0

# Samba HR
//10.10.10.30/HR /mnt/samba/hr cifs credentials=/etc/samba/credentials/hr,vers=3.1.1,uid=1002,gid=1005,file_mode=0660,dir_mode=2770,_netdev,nofail,x-systemd.automount 0 0

# Samba Finance
//10.10.10.30/Finance /mnt/samba/finance cifs credentials=/etc/samba/credentials/finance,vers=3.1.1,uid=1003,gid=1006,file_mode=0660,dir_mode=2770,_netdev,nofail,x-systemd.automount 0 0
```
- Replace the example IDs with actual client IDs.
```bash
# Reload systemd
sudo systemctl daemon-reload

# Start automount
sudo systemctl start mnt-samba-engineering.automount
sudo systemctl start mnt-samba-hr.automount
sudo systemctl start mnt-samba-finance.automount

# Check
systemctl list-units --type=automount

# Test
ls /mnt/samba/engineering
findmnt /mnt/samba/engineering
```
- Test department access from Linux
```bash
# Engineering
sudo -iu ankit01
touch /mnt/samba/engineering/client01.txt
exit

# HR
sudo -iu aman
touch /mnt/samba/hr/client01.txt
exit

# Finance
sudo -iu finance1
touch /mnt/samba/finance/client01.txt
exit
```
```bash
# On STORAGE01
ls -l /srv/nfs/engineering/
ls -l /srv/nfs/hr/
ls -l /srv/nfs/finance/
```

# Configure Windows Clients
- Verify Windows network connectivity
```powershell
ipconfig

# Find the VirtualBox Host-Only Ethernet Adapter
# Its address should be: 10.10.10.1

# Test connectivity
ping 10.10.10.30

# Test SMB
Test-NetConnection 10.10.10.30 -Port 445
# Expected: TcpTestSucceeded : True
```
- Open Samba shares using File Explorer
```
Press: Windows + E

In the address bar, enter: \\10.10.10.30

You should see:
- Engineering
- HR
- Finance

Double-click Engineering.
When prompted for credentials, use:
Username: ankit01
Password: Your Samba password
```
- Map Engineering as a network drive
```powershell
net use E: \\10.10.10.30\Engineering /user:ankit01 * /persistent:yes

# Map HR:
net use H: \\10.10.10.30\HR /user:aman * /persistent:yes
```
- likewise map other
- Test file sharing
```
On Windows:
1. Open Engineering (E:).
2. Create a folder called windows-test.
3. Create a text file called windows.txt.
4. Write Created from Windows 11.

On STORAGE01:
sudo cat /srv/nfs/engineering/windows.txt
```
- Test  by stop samba server and try access on windows


# Reference
- [Samba](https://www.samba.org/)