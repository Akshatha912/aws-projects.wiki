1) create 2 buckets - source and stagging
2) create a folder in source bucket - Source - upload csv data file here
3) create 2 folders in stagging bucket - Stagging and ErrorFlow
4) create RDS database - use free tier
![image](https://github.com/user-attachments/assets/b1ce1ca0-844c-4d9d-8d9d-5a89f51fcce4)
5) create EC2 instance along with key pair
6) Use Mobaxterm to connect to RDS PostgreSQL
click session > SSH >ec2-user@public IPv4 DNS and also give the key pair
![image](https://github.com/user-attachments/assets/c236c9cb-c515-4f21-a1f6-9d50c091fe99)

7) Run the below command to configure PostgreSQL CLI on the EC2 Instance.
sudo dnf update -y
sudo dnf install postgresql15 
8) Run the below command to connect to RDS PostgreSQL Database.
psql --host=<endpoint> --port=5432 --dbname=postgres --username=postgres

9) It depends on the database that is uploaded to S3. Execute the below commands to setup the Destination Table on the PostgreSQL Database. 
SELECT datname FROM pg_database;
create table Employee (EmpNo int, EmpName varchar(30), EmpDept int, EmpDomain varchar(20), EmpLocation varchar(20));
SELECT * FROM pg_catalog.pg_tables WHERE schemaname='public';
\d employee;

![image](https://github.com/user-attachments/assets/7407db54-af54-4b8f-9226-af5b2f7662da)

10) In AppFlow, give the source as S3 and destination as Amazon RDS PostgreSQL - create new connection
11) Map fields accordingly in source and destination
![image](https://github.com/user-attachments/assets/543d0ef9-a5ca-47d1-a17e-639063ec851c)
12) Validate the configuration and click Run Flow. Once successful, log into MobaXterm and check if you are able to work use SQL commands in RDS database
Select * from <Table Name>
This should return a table
![image](https://github.com/user-attachments/assets/fdaf0495-6159-48fa-a391-93f9f3e571ee)
