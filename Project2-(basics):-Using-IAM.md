Dealing with Policies and Roles
1) Create a policy and attach to a user - this policy grants access to 2 S3 buckets only
![image](https://github.com/user-attachments/assets/8052898d-f016-4726-9ce8-29e518c1b52c)
2) once policy is created, attach entities - user1
![image](https://github.com/user-attachments/assets/1e2d0f2a-7170-42c7-9642-cd75711037d8)

1) Create a role - choose the above created policy
![image](https://github.com/user-attachments/assets/a79b80cb-750a-4f30-b9ea-4dc78b05e6d0)
2) Edit trust policy to have arn of user2 - this means only user2 will have temporary access to the 2 S3 buckets
![image](https://github.com/user-attachments/assets/0481cca7-d7f5-4588-9ce1-9eae2ae4fbe2)
