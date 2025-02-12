1) create 2 buckets - public (block public access and Object Ownership: Select ACLs enabled and Bucket owner preferred)
                      Private (give the name and leave rest of the settings as it is)
2) Upload an object in both buckets
3) Try opening object URL in Private bucket - it throws an error
![image](https://github.com/user-attachments/assets/aa6e2516-628d-4096-9265-b5775ca29f81)

4) For public bucket - enable versioning
![image](https://github.com/user-attachments/assets/25f955ce-16d5-49fb-9c11-53b17a662afa)
5) Upload another object with the same name - cat1
![image](https://github.com/user-attachments/assets/fb2f5061-b756-425e-998f-147adb4ce4a6)
6) Now when clicking object URL, the new version of cat image will be displayed - notice version id displayed in url
![image](https://github.com/user-attachments/assets/b291fde7-c653-4677-92fc-d44ac9ae99d2)
7) you can also see the older version by clicking null object url - notice the null id in the url
![image](https://github.com/user-attachments/assets/5a5a892d-52bd-4130-bc05-5b251a88a3dc)
![image](https://github.com/user-attachments/assets/bca9a4a1-ffec-4147-b961-cfa27bff1ef7)

