**created reporting**

weekly reporting
![image](https://user-images.githubusercontent.com/58434225/234986428-0dc02c20-ed73-486a-8fdd-70d08938a4a2.png)

**root credential sign in monitor**

![image](https://user-images.githubusercontent.com/58434225/234986871-c69876c3-9b3a-4462-8631-4ebe31b1085c.png)

triggers are when this reaches a successful full sign in and it will alert via Amazon SNS email

**Add user to full admin group**

![image](https://user-images.githubusercontent.com/58434225/234987250-6c360b96-8ed5-4951-b3ab-0c2be822e8b1.png)

triggers are when this reaches a success and it will alert via Amazon SNS email

**account deleted**

![image](https://user-images.githubusercontent.com/58434225/234987479-d0f0bb51-0292-4c89-8b3a-8698e7397e1c.png)

triggers are when this reaches a success and it will alert via Amazon SNS email

**account created**

![image](https://user-images.githubusercontent.com/58434225/234987622-55418ad7-1a15-43fb-9948-50682a9d0d08.png)

triggers are when this reaches a success and it will alert via Amazon SNS email

**How I created the monitors**

Through trial and error, I tried at first but later on I started looking at the could trail logs. I would find the event source to set up for the monitors.
![image](https://user-images.githubusercontent.com/58434225/234989029-cc9797df-fc04-4bf2-adae-2fdbd8ad0dc9.png)

I would then uses things like event actions and event outcomes to parse though the logs with my monitors.

![image](https://user-images.githubusercontent.com/58434225/234989240-c3543049-7f8a-4513-a8d2-8e6733158a5a.png)




