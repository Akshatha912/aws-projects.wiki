1) Install apache web server manually to an ec2 instance - comparing this with using user data script (this is easier)
create instance and connect to it via EC2 instance connect- provide password and install apache
ssh cloud_user@<PUBLIC_IP_ADDRESS>
sudo apt-get update && sudo apt-get upgrade -y
sudo apt-get install apache2 -y

Once installed, use the public IP address of ec2 instance to access the Apache server home page
![image](https://github.com/user-attachments/assets/2275d0df-9862-4e1c-8d0d-5925eedb27a5)

2) Install apache web server using a bootstrap script:
create a EC2 instance and enable metadata - V1 and V2 in the advanced details section
use this bootstrap script
#!/bin/bash
sudo apt-get update -y
sudo apt-get install apache2 unzip -y
sudo systemctl enable apache2
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
echo '<html><h1>Bootstrap Demo</h1><h3>Availability Zone: ' > /var/www/html/index.html
curl http://169.254.169.254/latest/meta-data/placement/availability-zone >> /var/www/html/index.html
echo '</h3> <h3>Instance Id: ' >> /var/www/html/index.html
curl http://169.254.169.254/latest/meta-data/instance-id >> /var/www/html/index.html
echo '</h3> <h3>Public IP: ' >> /var/www/html/index.html
curl http://169.254.169.254/latest/meta-data/public-ipv4 >> /var/www/html/index.html
echo '</h3> <h3>Local IP: ' >> /var/www/html/index.html
curl http://169.254.169.254/latest/meta-data/local-ipv4 >> /var/www/html/index.html
echo '</h3></html> ' >> /var/www/html/index.html
sudo apt-get install mysql-server
sudo systemctl enable mysql

notice the last but 1 line does not have -y . Hence mysql server will not be installed
Check this by logging into ec2 instance connect and run sudo systemctl status mysql - this throws an error
Hence make modification in boot strap script by following these commands:
curl http://169.254.169.254/latest/user-data
sudo apt-get install mysql-server -y
sudo systemctl enable mysql