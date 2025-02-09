Welcome to the aws-projects

1) Standing Up an Apache Web Server EC2 Instance and Sending Logs to Amazon CloudWatch
![image](https://github.com/user-attachments/assets/60fb4ad8-d640-4d9b-95fc-78e38097b4ae)

create a file and install cloudwatch agent
![image](https://github.com/user-attachments/assets/028b7af1-af81-42c5-81b5-61bdea4462f4)

Within the file, copy and paste the following code:

{
  "logs": {
    "logs_collected": {
      "files": {
        "collect_list": [
          {
            "file_path": "/var/log/httpd/access_log",
            "log_group_name": "Apache-Access-Logs",
            "log_stream_name": "{instance_id}"
          }
        ]
      }
    }
  }
}
Save the file (press esc and then enter :wq! and then press enter).

Restart the agent and load the newly created config file:

sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a fetch-config -m ec2 -c file:/tmp/cloudwatch-agent-config.json -s

2. Create a Metric Filter for 404 Status Codes
1)give a fake url - http://publicip/fake.html - this will generate 404 status code
in CloudWatch > log groups> start tailing and view the live logs generated
2) Click create metric filter and use this as filter pattern - %\b404\b%

3. Create SNS Topic and CloudWatch Alarm
In CloudWatch, confirm you are still in the us-east-1 region, then select the Apache custom namespace from the list.
Select Metrics with no dimensions.
You should see the 404 metric name. Select it so it appears on the graph.
Click the Custom calendar button at the top of the graph and select 5 minutes from the dropdown. This narrows down the time viewed on the graph.
Click on the down arrow by the refresh button and select 10 seconds. This will automatically refresh the graph every 10 seconds for you.
Refresh the entire CloudWatch page to see new options appaer in the Graphed metrics section.
Find the Period section for the 404 metric and change it to 1 minute.
Change the Statistic to Sum.
Under the Actions column of the Graphed metrics section, click the small alarm bell shortcut to Create alarm.
Confirm the following settings on the Creat alarm Metric pane. Metric name is 404, Period is set to 1 minute, Statistic is set to Sum.
For the Conditions leave the Threshold Type on Static.
Set the Whenever 404 is... to Greater.
Set the than value to 0.
Click Next.
For Notification, set Alarm state trigger to In alarm.
Under Send a notification to the following SNS topic, select Create new topic.
Give your topic a name of 404-Alerts.
Add an email for the Email endpoints that will receive the notification…
Click Create topic.
Open the email you chose and click the link to confirm the subscription. Please do this before moving on.
Click on Next.
For Alarm name enter 404-Detections. Optionally fill in the description.
Click Next.
Review the settings and then click Create alarm.
Open your fake URL and refresh a few more times to generate 404 status codes. Back in the CloudWatch console, wait a few minutes for the data to get out of an Insufficient data state and show In alarm (refresh if needed). Eventually, your alarm will trigger and send an SNS message to your email address subscribed to the topic!

![image](https://github.com/user-attachments/assets/6272c0a8-df0c-4a23-8aa5-fd5f86ffdbbd)
![image](https://github.com/user-attachments/assets/bc0877cb-6eb8-49ea-8278-e7752f01e9a7)


