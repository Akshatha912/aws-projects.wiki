1) create a S3 bucket - with 2 folders (input and output)- upload the raw data file in input folder

2) Use Athena - modify the settings to save query results in output folder of the S3 bucket created above

3) Select glue crawler in the table section
![image](https://github.com/user-attachments/assets/0a857f42-dede-45c7-b59e-711d6c901de1)

4) In Glue crawler, give a name to the crawler
![image](https://github.com/user-attachments/assets/dba31ec6-5baf-43ec-9ae4-28f736675f01)

5) Specify data source, which is the input bucket
![image](https://github.com/user-attachments/assets/7c7ae4b5-87e9-44b6-a601-1066376797ae)

6) Create a new IAM role
![image](https://github.com/user-attachments/assets/b59a79b5-3013-476e-9895-ad76db990679)

7) Create a database to store the output
![image](https://github.com/user-attachments/assets/d87c0963-7649-49dc-891a-4d8368cae82f)

8) Review and create crawler
![image](https://github.com/user-attachments/assets/96ecfefc-dd41-420f-817e-4b39c79b77d1)

9)Once crawler is created, click run crawler - this will take time depending on the size of dataset
![image](https://github.com/user-attachments/assets/fc3752b8-cd78-468e-a3ce-ef6cb282eb11)

10)input table will be available in the tables section.
open Athena and run a simple SQL query
![image](https://github.com/user-attachments/assets/36ade25c-9a5b-4b83-9c61-4e03b2b7be57)

11)Identify the outliers
![image](https://github.com/user-attachments/assets/0cab6f99-b9df-48de-8cc3-209ff14c4ca1)

12) Fix discrepancies in data using ETL tool(Glue)
click set up roles and users
![image](https://github.com/user-attachments/assets/eaff4b13-e4d0-44f7-917c-9a8de6242b39)
![image](https://github.com/user-attachments/assets/73bad062-de9e-4507-b227-d05a428fe08a)

13) Click - go to ETL jobs
![image](https://github.com/user-attachments/assets/c265b24c-6f1e-48dd-8570-ef53de774c5c)
14) select add node one by one and configure
![image](https://github.com/user-attachments/assets/191e6ad3-9878-41a1-b306-c110bb618869)

under SQL query, use this to remove all outliers and format data
select lower(replace(first_name, ' ','')) as first_name, lower(replace(last_name, ' ','')) as last_name, age_filled as age, gender, department, salary from myDataSource 

15) Finally select target and choose the output S3 bucket
![image](https://github.com/user-attachments/assets/cd674f0b-e449-4efb-a4c6-6b74afe17a36)
![image](https://github.com/user-attachments/assets/18476c5f-a1d2-4113-8112-79f18b592376)
![image](https://github.com/user-attachments/assets/f565020d-4ef3-4914-9485-36308357d386)
![image](https://github.com/user-attachments/assets/2713c700-5edc-4468-ab7c-83e1d8b7ee0c)
![image](https://github.com/user-attachments/assets/e38510bf-51fe-41cf-87bd-101dc77a67a4)

16) On checking output S3 bucket, the csv file will be saved with all the required details (excluding null age values and salary >250000)