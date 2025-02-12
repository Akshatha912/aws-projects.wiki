1) Create a bucket in S3. Disable block public access
2) Select the bucket > properties > static website hosting - enable it
![image](https://github.com/user-attachments/assets/5cdebe65-b394-4093-bff7-30c8b65bb0dc)
3) provide the name of index and error document
4) Upload the index and error files to bucket
![image](https://github.com/user-attachments/assets/7fa36619-d495-461c-a6ae-84db9ea3479a)
5) In bucket permissions tab, edit the bucket policy. Use policy generator to get the code
![image](https://github.com/user-attachments/assets/63969056-53cd-4526-adb2-8c1ba215f84d)

S3:GetObject should be allowed

6) test the static website URL link and it should point to the website
![image](https://github.com/user-attachments/assets/a872a0ea-24cd-469b-9f5b-d60fcc5382fc)

7) Error page looks like this:
![image](https://github.com/user-attachments/assets/3562bf52-6eb1-466a-9de4-f8ca8eeeda64)
