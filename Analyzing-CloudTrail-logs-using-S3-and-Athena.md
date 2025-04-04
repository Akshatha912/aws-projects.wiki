1) Create a cloudtrail trail
![image](https://github.com/user-attachments/assets/31b5e8dc-f881-4fdc-bded-97e6efe56824)

2) Choose the required log events and make sure the logs are stored in S3. Review and create trail.
![image](https://github.com/user-attachments/assets/6a98ed32-6d5b-436e-8408-16ab03a1d02a)
![image](https://github.com/user-attachments/assets/a9bb1980-5b25-4a8c-9b4a-abe7c359c69b)

3) S3 console will have a newly created cloudtrail bucket which contains all the logs and API calls
<img width="956" alt="image" src="https://github.com/user-attachments/assets/f46332f8-0051-42ce-b689-c3a5b03067dc" />

4) There is another user with EC2 full access who has stopped the EC2 instances and also tried to change password and access cloudtrail logs
![image](https://github.com/user-attachments/assets/6a26f458-300f-4b11-9dff-ac34e74fc0c1)

5) Now go to cloudtrail logs and create table with Athena
![image](https://github.com/user-attachments/assets/1efcc00e-acaa-4d51-80c5-e2b8cd94f1c4)
![image](https://github.com/user-attachments/assets/84644dc1-418d-40cb-b353-b36082016bc9)

6) In Athena, create a bucket to store query results in a bucket
![image](https://github.com/user-attachments/assets/193536b0-c328-42e8-b58b-6758811d8e4d)

7) Run query to find out which user stopped the EC2 instances
SELECT *
FROM
    YOUR-ATHENA-TABLE-HERE
WHERE 
    eventsource = 'ec2.amazonaws.com' AND 
    requestparameters LIKE '%YOUR-INSTANCE-ID-HERE%' AND
    responseelements != 'null';

SELECT *
FROM
    YOUR-ATHENA-TABLE-HERE
WHERE
    useragent LIKE '%console%' AND
    useridentity.username LIKE 'username';


![image](https://github.com/user-attachments/assets/58661251-ea23-4cbc-a0a6-0edbe0981864)

This shows the user who stopped the EC2 instances and tried to change password and delete CloudTrail logs.




