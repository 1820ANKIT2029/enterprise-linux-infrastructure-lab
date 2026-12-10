# DFS (Distributed File System)
- A Distributed File System (DFS) stores and manages files across multiple networked servers (nodes) while presenting them to users and applications as a single, unified local directory.
- Instead of relying on one server's disk capacity and uptime, a DFS pools storage across machines to provide horizontal scalability, high availability, and fault tolerance.
- How a DFS Works
  - Location Transparency: Clients access files through a standard mount point (such as /mnt/dfs) without needing to know which physical server holds the data.
  - Replication: Identical copies of files are mirrored across two or more nodes so data remains accessible if a server crashes.
  - Distribution (Sharding): Files are spread across multiple storage nodes to combine disk capacity and aggregate read/write throughput.
- Common DFS Options on Linux

| File System | Architecture | Best Use Case | Complexity |
| :--- | :--- | :--- | :--- |
| **GlusterFS** | Peer-to-peer (no metadata server) | Fast setup, replicated web/app storage, small-to-medium clusters | Low |
| **CephFS** | Clustered with dedicated metadata & monitor nodes | Enterprise cloud storage, massive scale, unified block/object/file | High |
| **NFS (v4)** | Client-server (single central server) | Simple LAN file sharing without multi-node replication | Very Low |
| **Samba DFS** | SMB namespace referrals across servers | Hybrid environments serving Linux storage to Windows clients | Medium |

# GlusterFS
- GlusterFS (Gluster File System) is an open-source, scale-out distributed file system that aggregates disk storage resources from multiple servers into a single global namespace.

# GlusterFS setup steps
- the storage nodes are

| Node | Hostname | IP address | Responsibility |
| :--- | :--- | :--- | :--- |
| Node 1 | `STORAGE01` | `10.10.10.30` | GlusterFS + NFS + Samba |
| Node 2 | `STORAGE02` | `10.10.10.31` | GlusterFS |
| Node 3 | `STORAGE03` | `10.10.10.32` | GlusterFS |

- Understand the storage architecture
  - Replicated volume: Every file is replicated across all three nodes.
  - Distributed volume: Files are distributed across different nodes. A simple distributed volume does not maintain redundant copies, so losing a brick can make its data unavailable.

| Architecture | Bricks Needed | Usable Capacity (100 GB/brick) | Survives 1 Disk Failure? |
| :--- | :--- | :--- | :--- |
| **Replicated (replica 3)** | 3 | 100 GB (33%) | Yes |
| **Distributed (distribute 3)** | 3 | 300 GB (100%) | No |
| **Distributed-Replicated (2 × 3)** | 6 | 200 GB (33%) | Yes |
- target configuration:

| Volume | Brick configuration | Purpose |
| :--- | :--- | :--- |
| `gv_replicated` | 3 bricks, replica 3 | High availability and redundancy |
| `gv_distributed` | 3 bricks, distribute 3 | Storage distribution |

- Prepare VirtualBox storage. Before installing GlusterFS, each VM needs a separate virtual disk for GlusterFS bricks.

|Setting | Value |
| :--- | :--- |
| Disk type | VDI |
| Allocation | Dynamically allocated |
| Disk size | 5–10 GB per node for initial lab |
| Interface | SATA |
| Disk purpose | Dedicated GlusterFS brick storage |
- Add disk to each VM
  - Shut down the VM.
  - Open VirtualBox.
  - Select STORAGE01.
  - Open Settings → Storage.
  - Select the SATA controller.
  - Click Add Hard Disk.
  - Create a new VDI disk.
  - Allocate 5–10 GB.
  - Repeat for STORAGE02 and STORAGE03.
- Keep the new disk separate from the existing NFS/Samba storage directories. Never create GlusterFS bricks inside /srv/nfs or inside another GlusterFS brick.
- Identify the new disks. Start all three storage VMs.On each machine, run:
```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
```
```bash
# output
NAME                       SIZE TYPE FSTYPE      MOUNTPOINTS
loop0                      1.5M loop squashfs    /snap/hwctl/123
loop1                     66.8M loop squashfs    /snap/core24/1643
loop2                     50.1M loop squashfs    /snap/snapd/27710
loop3                      1.5M loop squashfs    /snap/hwctl/146
sda                         10G disk
|-sda1                       1M part
|-sda2                     1.8G part ext4        /boot
`-sda3                     8.2G part LVM2_member
  `-ubuntu--vg-ubuntu--lv  8.2G lvm  ext4        /
sdb                          5G disk     # newly added disk
sr0                        2.7G rom  iso9660
```
- /dev/sda is the existing system disk.
- /dev/sdb is the newly attached GlusterFS disk
- Format the dedicated GlusterFS disks. The new disk is /dev/sdb.
```bash
# Install filesystem utilities
sudo apt update
sudo apt install parted e2fsprogs -y

# Create a partition
sudo parted /dev/sdb --script mklabel gpt
sudo parted /dev/sdb --script mkpart primary ext4 0% 100%

# Format
sudo mkfs.ext4 -F /dev/sdb1

# Create the mount directory
sudo mkdir -p /bricks/brick1

# Mount
sudo mount /dev/sdb1 /bricks/brick1

# Verify
df -hT /bricks/brick1
# Expexted
# Filesystem     Type  Size  Used Avail Use% Mounted on
# /dev/sdb1      ext4  4.9G  1.3M  4.6G   1% /bricks/brick1

# Configure persistent mounting
sudo blkid /dev/sdb1
# Example: /dev/sdb1: UUID="xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx" TYPE="ext4"

# Edit
sudo vi /etc/fstab

# Add the actual UUID
UUID=YOUR-DISK-UUID /bricks/brick1 ext4 defaults 0 2

# Test
sudo umount /bricks/brick1
sudo mount -a

# Verify
findmnt /bricks/brick1
```
- Repeat on all three nodes.
- Create GlusterFS brick directories on storage vm
```bash
sudo mkdir -p /bricks/brick1/gv_replicated
sudo mkdir -p /bricks/brick1/gv_distributed

sudo chown -R root:root /bricks/brick1
sudo chmod 755 /bricks/brick1
```
- Configure hostname resolution. All three nodes must resolve each other reliably. On each node:
```bash
getent hosts storage01.lab.ankit.home.arpa
getent hosts storage02.lab.ankit.home.arpa
getent hosts storage03.lab.ankit.home.arpa
```
- Verify network connectivity between nodes
```bash
ping -c 4 storage01.lab.ankit.home.arpa
ping -c 4 storage02.lab.ankit.home.arpa
ping -c 4 storage03.lab.ankit.home.arpa
```
- Check system clocks: `timedatectl`. Ensure all nodes have synchronized clocks.
- Configure GlusterFS firewall ports
```bash
sudo ufw allow from 10.10.10.0/24 to any port 24007 proto tcp
sudo ufw allow from 10.10.10.0/24 to any port 24008 proto tcp
sudo ufw allow from 10.10.10.0/24 to any port 49152:49251 proto tcp

sudo ufw status
```
- Install GlusterFS on all nodes
```bash
sudo apt update
sudo apt install glusterfs-server -y

# Enable and start the GlusterFS management daemon:
sudo systemctl enable --now glusterd

# Check its status
sudo systemctl status glusterd
# Expected: Active: active (running).

# Check the installed version
gluster --version

# check that the management daemon is listening
sudo ss -lntp | grep -E '24007|24008'
```
- Create the trusted storage pool
- A **trusted storage pool** is the group of GlusterFS servers that can coordinate storage operations.
- on STORAGE01 only:
```bash
sudo gluster peer probe storage02.lab.ankit.home.arpa
sudo gluster peer probe storage03.lab.ankit.home.arpa
# expected: peer probe: success

# Check the peer connections
sudo gluster peer status

# Check the complete pool
sudo gluster pool list
``` 
- Troubleshooting commands
```bash
sudo journalctl -u glusterd -n 50 --no-pager
sudo systemctl restart glusterd
sudo gluster peer status
```
- Create replicated and distributed volumes
```bash
# Verify brick directories
findmnt /bricks/brick1
df -hT /bricks/brick1
sudo ls -la /bricks/brick1/
```
- Create the replicated volume. Run on STORAGE01 only:
```bash
sudo gluster volume create gv_replicated replica 3 \
storage01.lab.ankit.home.arpa:/bricks/brick1/gv_replicated \
storage02.lab.ankit.home.arpa:/bricks/brick1/gv_replicated \
storage03.lab.ankit.home.arpa:/bricks/brick1/gv_replicated

# Start the volume:
sudo gluster volume start gv_replicated

# Verify:
sudo gluster volume info gv_replicated
```
- Create the distributed volume. Run on STORAGE01 only.
```bash
sudo gluster volume create gv_distributed \
storage01.lab.ankit.home.arpa:/bricks/brick1/gv_distributed \
storage02.lab.ankit.home.arpa:/bricks/brick1/gv_distributed \
storage03.lab.ankit.home.arpa:/bricks/brick1/gv_distributed

# Start it
sudo gluster volume start gv_distributed

# Verify
sudo gluster volume info gv_distributed
```
- Verify both volumes. Run on STORAGE01
```bash
sudo gluster volume list
# Expected:
# gv_distributed
# gv_replicated

# Check both volume statuses
sudo gluster volume status

# Check detailed information
sudo gluster volume info

# Check the brick processes
sudo gluster volume status gv_replicated
sudo gluster volume status gv_distributed
```

# Mount volumes on CLIENT
- Install the GlusterFS client. On CLIENT01
```bash
sudo apt update
sudo apt install glusterfs-client -y

# Verify
gluster --version

# check connectivity
ping -c 4 storage01.lab.ankit.home.arpa
ping -c 4 storage02.lab.ankit.home.arpa
ping -c 4 storage03.lab.ankit.home.arpa
```
- Create mount points
```bash
sudo mkdir -p /mnt/gluster/replicated
sudo mkdir -p /mnt/gluster/distributed
```
- Mount the replicated volume
```bash
sudo mount -t glusterfs \
storage01.lab.ankit.home.arpa:/gv_replicated \
/mnt/gluster/replicated

# Verify
df -hT /mnt/gluster/replicated
findmnt /mnt/gluster/replicated
```
- Mount the distributed volume
```bash
sudo mount -t glusterfs \
storage01.lab.ankit.home.arpa:/gv_distributed \
/mnt/gluster/distributed

# Verify
df -hT /mnt/gluster/distributed
findmnt /mnt/gluster/distributed
```
- Configure persistent mounts
```bash
id
sudo mkdir -p /mnt/gluster/replicated
sudo mkdir -p /mnt/gluster/distributed

sudo vi /etc/fstab

# add
storage01.lab.ankit.home.arpa:/gv_replicated /mnt/gluster/replicated glusterfs defaults,_netdev,nofail,backup-volfile-servers=storage02.lab.ankit.home.arpa:storage03.lab.ankit.home.arpa 0 0
storage01.lab.ankit.home.arpa:/gv_distributed /mnt/gluster/distributed glusterfs defaults,_netdev,nofail,backup-volfile-servers=storage02.lab.ankit.home.arpa:storage03.lab.ankit.home.arpa 0 0


# Test the configuration
sudo umount /mnt/gluster/replicated
sudo umount /mnt/gluster/distributed
sudo mount -a

# Verify:
findmnt /mnt/gluster/replicated
findmnt /mnt/gluster/distributed
```
#  Test replicated storage
```bash
# On CLIENT01:
echo "GlusterFS replication test" | \
sudo tee /mnt/gluster/replicated/test.txt

# On STORAGE01:
sudo cat /bricks/brick1/gv_replicated/test.txt

# On STORAGE02:
sudo cat /bricks/brick1/gv_replicated/test.txt

# On STORAGE03:
sudo cat /bricks/brick1/gv_replicated/test.txt
```

# Test distributed storage
```bash
# On CLIENT01
for i in {1..10}; do
    echo "Distributed file $i" | \
    sudo tee /mnt/gluster/distributed/file$i.txt
done

# Inspect the brick directories on each storage node:
sudo ls -lh /bricks/brick1/gv_distributed/
```



# Reference
- [GlusterFS](https://www.gluster.org/)
- [GlusterFS Setting Up Volumes](https://docs.gluster.org/en/main/Administrator-Guide/Setting-Up-Volumes/)