# FTP (File Transfer Protocol)
- The File Transfer Protocol (FTP) is a standard communication protocol used for the transfer of computer files from a server to a client over a computer network.
- FTP operates on a client-server model, where the client initiates a connection to the server to request files or submit files for storage.
- Standard UNIX-like commands, like cd, ls, mkdir, rm can be used.

# FTP server setup steps
- use vsftpd (Very Secure FTP Daemon)

|Protocol|	Description|
|:---|:---|
|FTP|Transfers credentials and data without encryption|
|FTPS|FTP secured using TLS encryption|
|SFTP|File transfer over SSH; different protocol|

- vsftpd is an FTP and FTPS server
- Install FTP server on APP01
```bash
sudo apt upgrade -y
sudo apt install vsftpd openssl ufw -y
vsftpd -v
```
- Enable and start the service.
```bash
sudo systemctl enable --now vsftpd
sudo systemctl status vsftpd
```
- create a backup
```bash
sudo cp /etc/vsftpd.conf /etc/vsftpd.conf.backup
```
- Open the configuration and Replace the contents of /etc/vsftpd.conf with.
```bash
sudo vi /etc/vsftpd.conf
```
```bash
# Standalone server
listen=YES
listen_ipv6=NO

# Authentication
anonymous_enable=NO
local_enable=YES
write_enable=YES

# Local user permissions
local_umask=022
file_open_mode=0644

# Restrict users to their home directories
chroot_local_user=YES
allow_writeable_chroot=NO

# User allowlist
userlist_enable=YES
userlist_file=/etc/vsftpd.user_list
userlist_deny=NO

# Active and passive FTP
connect_from_port_20=YES
pasv_enable=YES
pasv_min_port=40000
pasv_max_port=40100
pasv_address=10.10.10.20

# Logging
xferlog_enable=YES
log_ftp_protocol=NO
vsftpd_log_file=/var/log/vsftpd.log

# TLS / FTPS
ssl_enable=YES
allow_anon_ssl=NO
force_local_logins_ssl=YES
force_local_data_ssl=YES
implicit_ssl=NO

rsa_cert_file=/etc/ssl/certs/vsftpd.crt
rsa_private_key_file=/etc/ssl/private/vsftpd.key

ssl_sslv2=NO
ssl_sslv3=NO
ssl_tlsv1=YES
ssl_ciphers=HIGH

# PAM authentication
pam_service_name=vsftpd

# Hide server identity
ftpd_banner=Ankit Enterprise FTP Server
```
- Create an FTP user. We should no use Root account for Ftp access
- Create a dedicated group. 
```bash
sudo groupadd --system ftpusers
```
- Create the FTP account.
```bash
sudo useradd \
  --home-dir /srv/ftp/ftpuser \
  --shell /usr/sbin/nologin \
  --no-create-home \
  --gid ftpusers \
  ftpuser
```
- Set its password:
```bash
sudo passwd ftpuser
```
- Allow the non-login shell in the PAM shell validation list.
```bash
grep -qxF '/usr/sbin/nologin' /etc/shells || \
  echo '/usr/sbin/nologin' | sudo tee -a /etc/shells
```
- Create directories.
```bash
sudo mkdir -p /srv/ftp/ftpuser/upload

sudo chown root:root /srv/ftp/ftpuser
sudo chmod 755 /srv/ftp/ftpuser

sudo chown ftpuser:ftpusers /srv/ftp/ftpuser/upload
sudo chmod 750 /srv/ftp/ftpuser/upload
```
- Add the user to the FTP allowlist
```bash
echo "ftpuser" | sudo tee /etc/vsftpd.user_list
```

# Configure TLS certificate (FTPS)
- Generate the certificate.
```bash
sudo openssl req -x509 -nodes \
  -days 365 \
  -newkey rsa:3072 \
  -keyout /etc/ssl/private/vsftpd.key \
  -out /etc/ssl/certs/vsftpd.crt \
  -subj "/CN=app01.lab.ankit.home.arpa" \
  -addext "subjectAltName=DNS:app01.lab.ankit.home.arpa,IP:10.10.10.20"
```
- Set private key permissions.
```bash
sudo chmod 600 /etc/ssl/private/vsftpd.key
sudo chmod 644 /etc/ssl/certs/vsftpd.crt
```
- verify
```bash
sudo openssl x509 \
  -in /etc/ssl/certs/vsftpd.crt \
  -noout -subject -dates
```
- Configure firewall
```
sudo ufw allow from 10.10.10.0/24 to any port 21 proto tcp
sudo ufw allow from 10.10.10.0/24 to any port 40000:40100 proto tcp
sudo ufw allow from 10.10.10.0/24 to any port 22 proto tcp
sudo ufw enable
sudo ufw status verbose
```
- Apply all configuration changes.
```bash
sudo systemctl restart vsftpd
sudo systemctl status vsftpd
```
- Test FTP connectivity (ANKIT-CLIENT01 VM)
```bash
sudo apt update
sudo apt install lftp -y

# Check connectivity
nc -zv 10.10.10.20 21

# Test TLS handshake
openssl s_client \
  -starttls ftp \
  -connect 10.10.10.20:21 \
  -servername app01.lab.ankit.home.arpa
```
- Test login and upload
```bash
echo "Hello from CLIENT01" > test.txt
lftp -u ftpuser ftp://10.10.10.20

set ftp:ssl-force true
set ssl:verify-certificate no

ls

cd upload

put test.txt

ls
```
- Verify on APP01.
```bash
sudo ls -l /srv/ftp/ftpuser/upload/
```

# Reference
- [FTP](https://en.wikipedia.org/wiki/File_Transfer_Protocol)
- [FTP thehacker page ](https://www.thehacker.recipes/infra/protocols/ftp)
- [vsftpd](https://security.appspot.com/vsftpd.html)