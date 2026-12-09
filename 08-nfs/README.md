# NFS (Network File System)
- NFS (Network File System) is a distributed file system protocol that allows one computer to access files and directories stored on another computer over a network.

# NFS Setup Steps
- Deploy NFSv4 Server on STORAGE01 (10.10.10.30)
- Verify hostname and IP
```bash
hostname
hostname -I

getent hosts dc01.lab.ankit.home.arpa
getent hosts client01.lab.ankit.home.arpa

ping -c 4 10.10.10.10
ping -c 4 10.10.10.100
```
- Install NFS server
```bash
sudo apt update
sudo apt install -y nfs-kernel-server
sudo systemctl status nfs-kernel-server
sudo systemctl enable --now nfs-kernel-server

# Check NFS version
sudo cat /proc/fs/nfsd/versions
```
- Create shared directory
```bash
sudo mkdir -p /srv/nfs/engineering
sudo mkdir -p /srv/nfs/hr
sudo mkdir -p /srv/nfs/finance
```
- create groups (engineering, finance, hr). Already create in LDAP. so do config LDAP client on storage also and check if groups exist or not.
```bash
# to check
getent group engineering
getent group hr
getent group finance
```
- Configure directory ownership
```bash
sudo chown root:engineering /srv/nfs/engineering
sudo chown root:hr /srv/nfs/hr
sudo chown root:finance /srv/nfs/finance

sudo chmod 2770 /srv/nfs/engineering
sudo chmod 2770 /srv/nfs/hr
sudo chmod 2770 /srv/nfs/finance
```
- Edit the exports configuration and following
```bash
sudo vi /etc/exports
```
```text
/srv/nfs 10.10.10.0/24(rw,fsid=0,sync,no_subtree_check)

/srv/nfs/engineering 10.10.10.0/24(rw,sync,no_subtree_check,root_squash)
/srv/nfs/hr 10.10.10.0/24(rw,sync,no_subtree_check,root_squash)
/srv/nfs/finance 10.10.10.0/24(rw,sync,no_subtree_check,root_squash)
```
- Understanding the configuration

| Option | Purpose |
| :--- | :--- |
| `rw` | Read/write access |
| `ro` | Read-only access |
| `sync` | Synchronous writes |
| `no_subtree_check` | Disables subtree checking |
| `root_squash` | Maps remote root to anonymous identity |
| `fsid=0` | Defines the NFSv4 pseudo-root |
```bash
# Apply exports
sudo exportfs -rav

# Verify
sudo exportfs -v
```
- Configure NFSv4 firewall access
```bash
# If UFW is enabled
sudo ufw allow from 10.10.10.0/24 to any port 2049 proto tcp

# Check
sudo ufw status
```
- Verify NFS server
```bash
# Check service
sudo systemctl status nfs-server

# Check listening port
sudo ss -tlnp | grep 2049

# Check exports
showmount -e localhost

# Check NFSv4 export tree
cat /proc/fs/nfsd/exports
```

# Configure NFSv4 Client on CLIENT01
- ssh to CLIENT01
```bash
ssh ankit@10.10.10.100
```
```bash
hostnamectl
ip -br addr
ping -c 4 10.10.10.30
getent hosts storage01.lab.ankit.home.arpa
nc -zv 10.10.10.30 2049
```
- Install NFS client
```bash
sudo apt update
sudo apt install nfs-common -y

nfsstat --version
```
- This package provides utilities such as:
  - mount.nfs
  - nfsstat
  - rpcinfo
  - showmount
- Verify NFSv4 server exports
```bash
showmount -e 10.10.10.30
# this may not work for nfs4
# if not use below

sudo mkdir -p /mnt
sudo mount -t nfs4 10.10.10.30:/ /mnt
mount | grep nfs
sudo umount /mnt
```
- Create client mount points
```bash
sudo mkdir -p /mnt/company/engineering
sudo mkdir -p /mnt/company/hr
sudo mkdir -p /mnt/company/finance
```
- Because /srv/nfs is configured as the NFSv4 pseudo-root (fsid=0), clients access its child directories using paths relative to that root. Therefore, use /engineering, /hr, and /finance, not /srv/nfs/engineering.
```bash
# Mount Engineering
sudo mount -t nfs4 10.10.10.30:/engineering /mnt/company/engineering

# Mount HR
sudo mount -t nfs4 10.10.10.30:/hr /mnt/company/hr

# Mount Finance
sudo mount -t nfs4 10.10.10.30:/finance /mnt/company/finance

# Verify
df -hT | grep nfs
# Expected filesystem type: nfs4

# Check mounts
findmnt -t nfs4
```

# Test file sharing
- Test Engineering access. Switch to the engineering user.
```bash
sudo -iu ankit01

# Create a test file:
touch /mnt/company/engineering/test.txt
echo "NFS working successfully" > /mnt/company/engineering/test.txt

# Read it
cat /mnt/company/engineering/test.txt

# Exit:
exit
```
- Verify from STORAGE01. On STORAGE01
```bash
sudo cat /srv/nfs/engineering/test.txt
# Expected: NFS working successfully
```

# Test department-level access restrictions
- Try accessing HR as the engineering user
```bash
sudo -iu ankit01
ls /mnt/company/hr
# Expected: Permission denied

# Try accessing Engineering
ls /mnt/company/engineering
# Expected: access permitted.
```

# Configure persistent mounts using /etc/fstab
- Currently, mounts disappear after reboot.
- CLIENT01 will automatically reconnect to the NFS shares.
```bash
sudo vi /etc/fstab
```
```text
# Enterprise NFS Storage
10.10.10.30:/engineering /mnt/company/engineering nfs4 rw,_netdev,nofail,hard,x-systemd.automount,x-systemd.idle-timeout=300 0 0

10.10.10.30:/hr /mnt/company/hr nfs4 rw,_netdev,nofail,hard,x-systemd.automount,x-systemd.idle-timeout=300 0 0

10.10.10.30:/finance /mnt/company/finance nfs4 rw,_netdev,nofail,hard,x-systemd.automount,x-systemd.idle-timeout=300 0 0
```
```bash
# Reload systemd
sudo systemctl daemon-reload

# Start automount units
sudo systemctl start mnt-company-engineering.automount
sudo systemctl start mnt-company-hr.automount
sudo systemctl start mnt-company-finance.automount

# Verify
systemctl list-units --type=automount
```
- Test systemd automount
```bash
findmnt /mnt/company/engineering
# Access the directory
ls /mnt/company/engineering
# Check again
findmnt /mnt/company/engineering

# Check automount status
systemctl status mnt-company-engineering.automount


# You can also verify that the mount persists across a CLIENT01 reboot:
sudo reboot

# After reboot
ls /mnt/company/engineering
findmnt /mnt/company/engineering
```

# Reference
- [Network File System](https://en.wikipedia.org/wiki/Network_File_System)
- [nfs setup](https://ubuntu.com/server/docs/how-to/networking/install-nfs/)