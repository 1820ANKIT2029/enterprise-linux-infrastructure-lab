# Web Server
- System that stores and delivers web content to users over the internet is known as a web server, which primarily uses HTTP or HTTPS protocols.

# Apache Web Server Setup Steps
- Apache HTTP Server on your APP01
- three internal websites:

|Website|Domain|
|:---|:---|
|Main company website|www.lab.ankit.home.arpa|
|HR portal|hr.lab.ankit.home.arpa|
|Engineering portal|engineering.lab.ankit.home.arpa|

- Install Apache. SSH into your APP01 VM.
```bash
ssh ankit@10.10.10.20
```
```bash
sudo apt update
sudo apt install apache2 -y
sudo systemctl enable --now apache2
sudo systemctl status apache2
apache2 -v

# Check Apache configuration
sudo apache2ctl configtest
```
- Understand Apache directory structure. Ubuntu uses a modular Apache configuration layout.
```bash
/etc/apache2/
+-- apache2.conf
+-- ports.conf
+-- envvars
+-- mods-available/
+-- mods-enabled/
+-- sites-available/
+-- sites-enabled/
+-- conf-available/
+-- conf-enabled/
```
|Directory|	Purpose|
|:---|:---|
|sites-available/|Available virtual host configurations|
|sites-enabled/|Enabled virtual hosts|
|mods-available/|Available Apache modules|
|mods-enabled/|Enabled Apache modules|
|conf-available/|Additional configuration files|
|conf-enabled/|Enabled additional configurations|
- Apache document root: /var/www/html/
- Configure firewall
```bash
sudo ufw allow from 10.10.10.0/24 to any port 80 proto tcp
sudo ufw allow from 10.10.10.0/24 to any port 443 proto tcp
sudo ufw allow from 10.10.10.0/24 to any port 22 proto tcp
sudo ufw enable
sudo ufw status verbose
```
- Test the default Apache website
```bash
curl http://10.10.10.20
```
- Create website directories
```bash
sudo mkdir -p /var/www/company
sudo mkdir -p /var/www/hr
sudo mkdir -p /var/www/engineering

# Set ownership
sudo chown -R www-data:www-data /var/www/company
sudo chown -R www-data:www-data /var/www/hr
sudo chown -R www-data:www-data /var/www/engineering

# Set directory permissions
sudo find /var/www/company /var/www/hr /var/www/engineering \
  -type d -exec chmod 755 {} \;
sudo find /var/www/company /var/www/hr /var/www/engineering \
  -type f -exec chmod 644 {} \;
```
- Create HTML pages
- Main company website
```bash
sudo vi /var/www/company/index.html

# paste html for company_index.html
```
- HR portal
```bash
sudo vi /var/www/hr/index.html

# paste html for hr_index.html
```
- Engineering portal
```bash
sudo vi /var/www/engineering/index.html

# paste html for engineering_index.html
```
- Configure Apache **Virtual Hosts**
- **Virtual hosting** allows one Apache server/IP address to host multiple websites using different domain names. Apache identifies the requested website using the HTTP Host header.
```bash
10.10.10.20
    |
    +-- www.lab.ankit.home.arpa
    +-- hr.lab.ankit.home.arpa
    +-- engineering.lab.ankit.home.arpa
```
- Configure main company website
```bash
sudo vi /etc/apache2/sites-available/company.conf

# paste conf for sites_avail_company.conf
```
- Configure HR portal
```bash
sudo vi /etc/apache2/sites-available/hr.conf

# paste conf for sites_avail_hr.conf
```
- Configure Engineering portal
```bash
sudo vi /etc/apache2/sites-available/engineering.conf

# paste conf for sites_avail_company.conf
```
- Enable virtual hosts. Ubuntu provides a2ensite to enable website configurations.
```bash
# Disable the default website
sudo a2dissite 000-default.conf

# Enable our three websites
sudo a2ensite company.conf
sudo a2ensite hr.conf
sudo a2ensite engineering.conf

sudo apache2ctl configtest
# Reload Apache
sudo systemctl reload apache2
# Verify enabled sites
ls -l /etc/apache2/sites-enabled/
```
- Integrate with BIND DNS
```bash
# Connect to DC01
ssh ankit@10.10.10.10

# Find your forward zone configuration
sudo named-checkconf -p | grep -A8 'zone "lab.ankit.home.arpa"'

# Open the corresponding zone file.
sudo vi /etc/bind/db.lab.ankit.home.arpa
```
- Add these records to the existing zone. And Increment the SOA serial number. For example: 2026120601 ; Serial
```bash
; Apache web server
app01         IN  A  10.10.10.20

; Company website
www           IN  A  10.10.10.20

; HR portal
hr            IN  A  10.10.10.20

; Engineering portal
engineering   IN  A  10.10.10.20
```
- Validate the zone. And reload BIND
```bash
sudo named-checkzone lab.ankit.home.arpa /etc/bind/db.lab.ankit.home.arpa

sudo systemctl restart named
```
- Verify DNS from CLIENT01
```bash
dig @10.10.10.10 www.lab.ankit.home.arpa
dig @10.10.10.10 hr.lab.ankit.home.arpa
dig @10.10.10.10 engineering.lab.ankit.home.arpa
```
- Test name-based virtual hosting
```bash
curl http://www.lab.ankit.home.arpa
curl http://hr.lab.ankit.home.arpa
curl http://engineering.lab.ankit.home.arpa
```
![curl output](./images/01-image.png)
- You can also test before DNS is ready using
```bash
curl --resolve www.lab.ankit.home.arpa:80:10.10.10.20 \
  http://www.lab.ankit.home.arpa
```

# Configure HTTPS using TLS
- HTTP sends data without encryption. HTTPS protects communication using TLS.
- Enable Apache modules. On APP01:
```bash
sudo a2enmod ssl
sudo a2enmod headers
sudo a2enmod rewrite
```
- Generate a self-signed certificate. generate one certificate containing all three website names.
```bash
sudo openssl req -x509 -nodes \
  -days 365 \
  -newkey rsa:3072 \
  -keyout /etc/ssl/private/apache-lab.key \
  -out /etc/ssl/certs/apache-lab.crt \
  -subj "/CN=www.lab.ankit.home.arpa" \
  -addext "subjectAltName=DNS:www.lab.ankit.home.arpa,DNS:lab.ankit.home.arpa,DNS:hr.lab.ankit.home.arpa,DNS:engineering.lab.ankit.home.arpa"

# Set permissions
sudo chmod 600 /etc/ssl/private/apache-lab.key
sudo chmod 644 /etc/ssl/certs/apache-lab.crt

# Verify
sudo openssl x509 \
  -in /etc/ssl/certs/apache-lab.crt \
  -noout -subject -issuer -dates -ext subjectAltName
```
- Configure HTTPS virtual hosts. 
- Edit company.conf:
```bash
sudo vi /etc/apache2/sites-available/company.conf

# paste conf for tls_config/sites_avail_company.conf
```
- Edit hr.conf and add:
```bash
sudo vi /etc/apache2/sites-available/hr.conf

# paste conf for tls_config/sites_avail_hr.conf
```
- Edit engineering.conf and add:
```bash
sudo vi /etc/apache2/sites-available/engineering.conf

# paste conf for tls_config/sites_avail_engineering.conf
```
- Redirect HTTP to HTTPS
- Restart Apache
```bash
sudo apache2ctl configtest
sudo systemctl reload apache2
```

# Test HTTPS from CLIENT01
- Test the company website.
```bash
curl -k https://www.lab.ankit.home.arpa
```
- Test HR.
```bash
curl -k https://hr.lab.ankit.home.arpa
```
- Test engineering.
```bash
curl -k https://engineering.lab.ankit.home.arpa
```
- Test HTTP redirection.
```bash
curl -I http://www.lab.ankit.home.arpa
```
![redirection test](./images/02-image.png)

- Check virtual host configuration
```bash
sudo apache2ctl -S
```
- Apache stores logs in: /var/log/apache2/

| Log | Purpose |
| :--- | :--- |
| `access.log` | Incoming HTTP requests |
| `error.log` | Server errors |
| `company_access.log` | Company website requests |
| `hr_access.log` | HR website requests |
| `engineering_access.log` | Engineering website requests |
- Monitor requests: `sudo tail -f /var/log/apache2/company_access.log`

# Reference
- [Web Server](https://en.wikipedia.org/wiki/Web_server)
- [GFG blog](https://www.geeksforgeeks.org/node-js/web-server-and-its-type/)
- [Comparison of web server software)](https://en.wikipedia.org/wiki/Comparison_of_web_server_software)
- [Apache Http Server](https://httpd.apache.org/) and [Documentation](https://httpd.apache.org/docs/current/)