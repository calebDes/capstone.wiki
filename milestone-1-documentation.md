**Research**
I researched the services I would need to complete my demonstration for an AWS siem such as:
* AWS organization or cloud formation template (creating a test environment) Guide: https://github.com/aws-samples/siem-on-amazon-opensearch-service
* AWS security hub to view logs
* AWS OpenSearch to create alerts

**create test environment**
I had a lot of issues with creating my test environment with the school account, but after asking Adam if I could do it with my own account and transfer the billing to the school everything when a lot smoother.
1. I used this link in cloud formation to create a [template](https://aes-siem-us-east-1.s3.amazonaws.com/siem-on-amazon-opensearch-service.template) to deploy a SIEM. Here is an image of what it looks like:
![template1-designer](https://user-images.githubusercontent.com/58434225/199140827-3dd39baa-16d8-462f-8c50-5178ee2d3d5e.png)
![image](https://user-images.githubusercontent.com/58434225/200460711-92f2b8d0-1ae6-4661-b446-f739bacbc862.png)
I had a lot of problems configuring the template to work over time which required a lot of trouble shooting. The final issue I had was with the es loader lamda function. I worked around this by setting the limit to concurrency limit to 0 and throttled the function to get the siem up and running.  
 
**Using AWS security hub/guard duty**
![image](https://user-images.githubusercontent.com/58434225/206951944-d23325e5-457b-4fef-9dec-44223216b706.png)
I was able to view the siem activity on open search dashboard I created


