# SSH (Secure Shell)
- The Secure Shell (SSH) protocol is a cryptographic network protocol for operating network services securely over an unsecured network.
- SSH uses the client–server model.
- An SSH client program is typically used for establishing connections to an SSH daemon, such as sshd, accepting remote connections.
- The ssh-keygen utility produces the public and private keys, always in pairs.



# OpenSSH Server setup steps
- on DC02, execute
```bash
sudo apt update
sudo apt install openssh-server openssh-client -y
sudo systemctl status ssh
```
- Enable SSH automatically at boot.
```bash
sudo systemctl enable --now ssh
sudo systemctl status ssh
sudo ss -tlnp | grep :22
```
- Repeat these commands on DC02, APP01, STORAGE01 and STORAGE02.
- Configure SSH access and firewall
- Install and configure UFW
```bash
sudo apt install ufw -y
sudo ufw allow from 10.10.10.0/24 to any port 22 proto tcp
sudo ufw enable
sudo ufw status verbose
```

- Configure SSH security. Create a dedicated SSH configuration file and add
```bash
sudo vi /etc/ssh/sshd_config.d/00-lab-hardening_.conf

Port 22
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication yes
KbdInteractiveAuthentication no
X11Forwarding no
MaxAuthTries 3
LoginGraceTime 30
AllowUsers *@10.10.10.0/24
```
- Validate the configuration:
```bash
sudo sshd -t
sudo systemctl restart ssh
sudo systemctl status ssh
```
- Connect from Windows 11. Check whether SSH client is installed. 
```bash
ssh -V
```
- Connect to DC01:
```bash
ssh ankit@10.10.10.10
```
- The first time, SSH will ask you to verify the server fingerprint. Type yes. Then enter the Linux user's password.
- Connect to other machines as same

# Configure SSH key authentication
- Generate a key on Windows
```bash
ssh-keygen -t ed25519 -C "windows-admin"
```
- Press Enter to accept the default location.
- Copy your public key to DC01
```bash
Get-Content "$env:USERPROFILE\.ssh\id_ed25519.pub" | ssh ankit@10.10.10.10 "umask 077; mkdir -p ~/.ssh; cat >> ~/.ssh/authorized_keys; chmod 700 ~/.ssh; chmod 600 ~/.ssh/authorized_keys"
```
- Enter your password when prompted. Repeat for other servers, changing the IP address.
- Test key authentication
```bash
ssh ankit@10.10.10.10
```
- Disable password authentication
```bash
sudo vi /etc/ssh/sshd_config.d/00-lab-hardening.conf

PasswordAuthentication no
```
```bash
sudo sshd -t
sudo systemctl restart ssh
```

# More
- SSH Bastion / Jump Host
- SSH Config Aliases
- SSH Agent
- SSH Port Forwarding

# Reference
- [SSH](https://en.wikipedia.org/wiki/SSH)
- [SSH the secure shell the definitive guide](https://www.oreilly.com/library/view/ssh-the-secure/0596008953/) IMPORTANT
- [SSH GFG](https://www.geeksforgeeks.org/linux-unix/ssh-command-in-linux-with-examples/)