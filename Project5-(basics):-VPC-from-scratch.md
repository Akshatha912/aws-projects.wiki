1) Create a VPC - use VPC only
VPC Name: HoLVPC
IPv4 CIDR block: 10.0.0.0/16
IPv6 CIDR block: No IPv6 CIDR block
Tenancy: Default Tenancy

2) Create Public and Private subnets: specify VPC, subnet name, availability zone and IPv4 CIDR range
![image](https://github.com/user-attachments/assets/ed88f57d-95c2-4383-897b-b4e7cc731266)

3)Create Routes and Internet Gateway
a) Auto-Assign Public IPv4 Address - edit subnet settings for public subnet only
![image](https://github.com/user-attachments/assets/7d2cced5-9da9-4b4d-922a-f0aed77e7580)

b) Configure Internet Gateway - create Internet gateway and attach it to VPC
![image](https://github.com/user-attachments/assets/8f11f9db-229b-4cf0-b307-e30da824a885)

c) Configure Routing - create a new route table with destination as 0.0.0.0/0 and target as the internet gateway
![image](https://github.com/user-attachments/assets/f275825c-8ae5-4696-a319-9295a7a50263)

d) Associate with Subnets - Explicit subnet associations - associate this route table with public subnet

4)Launch an EC2 Instance in the Public Subnet: under network settings enable- auto assign public ip
Launch an EC2 Instance in the Private Subnet: under network settings disable- auto assign public ip
Test by connecting into the instance:
For public instance - connect directly by specifying the key
For Private instance - copy the key in public subnet by creating a new vi file - then ssh into private instance with Private IP address

5) Add A network ACL - A Network ACL (NACL) is an optional layer of security for your VPC that acts as a firewall for controlling inbound and outbound traffic at the subnet level.
![image](https://github.com/user-attachments/assets/657f76a0-2603-4d7b-ba05-86e329dc40b4)
