1) Create RDS instance database- Aurora (MySQL compatible)
![image](https://github.com/user-attachments/assets/ed8bb84a-8d85-4513-ab66-b0427a0c83eb)

2) Templates- Dev/Test ; Give a DB cluster name; Credentials management - Managed in AWS secrets manager
![image](https://github.com/user-attachments/assets/e78fc311-a461-4828-a02a-638cd5265056)

3) Instance configuration - burstable classes; do not create aurora replica
![image](https://github.com/user-attachments/assets/6b580562-ecba-4596-8a2c-83395a39c508)

4) Create an EC2 instance and connect it
![image](https://github.com/user-attachments/assets/610e3aa5-b557-4a3f-9086-792aa0a7c8d1)

5) Create a new VPC security group
![image](https://github.com/user-attachments/assets/a3e667be-4ccf-4fb9-a6a9-4a4d55b9d89f)

6) Give a database name in additional configuration
![image](https://github.com/user-attachments/assets/947b1842-8247-41ea-adcd-e66fbb33386f)

7) Secrets Manager has a new secret - secret managed for RDS service
![image](https://github.com/user-attachments/assets/c63c5865-8341-43e0-9b83-794a98fb099b)

8) create a file in systems manager - ec2 instance (session manager)
![image](https://github.com/user-attachments/assets/58f63f42-6d2f-41be-88fc-00afdb71c048)

9)Once employees text file is created, connect to aurora database using the command: here copy the writer endpoint of the aurora database
mysql --host=CHANGE_TO_WRITER_ENDPOINT_NAME --user=admin --password employees_db

10) when it prompts for password, use secrets manager and enter the current version of password as it can be rotated
![image](https://github.com/user-attachments/assets/d7b67a7d-a625-44ee-a243-b1ec7a9963d4)

11) Once it gets connected to MySql database, create table
CREATE TABLE Employees
(
    EmployeeId int,
    LastName   varchar(255),
    FirstName  varchar(255),
    Email      varchar(255)
);

12)After creation, list tables to make sure the Employees table shows via the following SQL query:
    SHOW TABLES;

13) Now, load the data from the employees.txt file using the following MySQL query:
LOAD DATA LOCAL INFILE '/home/ssm-user/employees.txt' INTO TABLE Employees
    FIELDS TERMINATED BY ','
    LINES TERMINATED BY '\n';

14) After loading the data, view it to confirm using the following SQL query:
SELECT * FROM Employees;
![image](https://github.com/user-attachments/assets/2c88ec0b-13d9-4dc3-aa5a-f39cfe0fa561)

15) create a new file - vim oldpwd.txt - store the secrets manager password here

16) In secrets manager > rotations> select rotate the password immediately
![image](https://github.com/user-attachments/assets/bc541655-9c2e-4d34-abaf-35c1057ea679)

17) secrets are now rotated
![image](https://github.com/user-attachments/assets/dd26b6ca-159f-44ad-9510-6e078856f0e8)

18) Password is a different value
![image](https://github.com/user-attachments/assets/9c942ec4-1582-4256-85db-fe68b6a98d6f)

19) When trying to use the old password, access to writer database endpoint is denied
![image](https://github.com/user-attachments/assets/6a028232-c36f-418c-8a87-2cc3da6b6cc9)

20) On entering the current password, access to writer database instance is permitted
![image](https://github.com/user-attachments/assets/7c61a322-73c7-4245-89f9-0b96153b969a)
 

