**create monitors**

Root credential successful login

![image](https://user-images.githubusercontent.com/58434225/233469980-c8e26397-e138-46e2-827d-5772a5b7d6fb.png)

authentication failed monitor

![image](https://user-images.githubusercontent.com/58434225/233471847-ec5c5301-6c07-4f81-9768-81e919d8384f.png)

I tried to do a monitor for a specific s3-bucket but ran into problems distinguishing specific access to it. The way I understand the monitor at the moment is for looking through logs and parsing specific information, but in this case, a log being stored in the s3 bucket would set off the alarm, so I had issues with this one.

**create triggers**

when the monitor reaches more than 0 so one sign in it will do the action of sending out a warning email to my account set up in the Amazon SNS

![image](https://user-images.githubusercontent.com/58434225/233470546-f4c18348-bf66-4b51-8f22-4e747e504cdb.png)

trigger for authentication failed

![image](https://user-images.githubusercontent.com/58434225/233474393-6cb38cf8-0854-47e9-b4e2-e05a4d35a75d.png)

**alarms**

root sign in alarm

![image](https://user-images.githubusercontent.com/58434225/233471081-3306c71e-7a7b-4cf2-9db7-7635d5383c93.png)

authentication alarm

![image](https://user-images.githubusercontent.com/58434225/233473751-4dea0bb4-9590-4041-bd3a-12fb921ba04f.png)

**created alert destination**

![image](https://user-images.githubusercontent.com/58434225/233733352-ec19f18f-0f63-4022-bc5b-34a9ce2f94ce.png)
