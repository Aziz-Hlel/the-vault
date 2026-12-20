


notes : 
- new indexing is 101
- skipped taking notes of lectures 94 to 100 of Section 9- AWS RDS + Aurora + ElastiCache, the videos ware watched but the sheer amount of details were to much to document let alone memorize and understand
- 


- continue watch from 06-13 (this is apparently the indexing for the Cloud practionner not saa)

- pretty sure you fucked up EC2 instance Storage at the end please review those from course 63 onward
- you might wanna go back to 05-1 aws budget setup if he don't talk about it more later on and revisit the subject 
- rewatch 05-14 no notes take off that course


### -! Skipped Lectures:

boring details chose to not document :
- the idea of this section is brand new and only started implementing it after the first bullet point below 
- 06-4 
- Section7-63 EBS volumes types
- Section7-64 EBS multi-attach



## type of compute : 

- IaaS (Infrastructure as Service) :
	- provides building blocks for IT : Networking, computers, data storage
	- Exp: EC2,  
- PaaS (Platform as Service):
	- Remove the need to manage the underlying infrastructure 
	- Exp: Elastik BeanStalk, Google App Engine, Vercel
- SaaS (Software as Service):
	- Completed product that is run and managed by the service provider
	- Exp: Rekognition for Machine Learning, Gmail, Shopify, Zoom
	- According to the course many aws services are SaaS



## Aws Global Infrastructure

- AWS Regions :
	- A region is a cluster of data centers
	- Most aws Services are region scoped
	- Regions are composed of multiple AZ, min 3, max 6 and the usual is 3
- AWS Availability Zone :
	- Each AZ  is one or more discrete data centers 
	- AZs are separate from each other, so that they're isolated from disasters
- AWS Data Centers
- AWS Edge Locations/ Point of presence : 
	- +400 Point of presence


- AZ comprised from one or two data centers each AZ is separated from the other to prevent disaster cascading to one another, they're connected with high bandwidth, ultra-low latency networking, the sum of 3 of these AZs (a, b and c) all together, linked together, it will form a region.

## AWS Service Scopes

- Global : IMA, CloudFront, Route53, WAF(Web Application Firewall)
- Region-Scoped : EC2, Lambda, S3, SQS, SNS (most services fall under this category)
- Zonal(AZ)-Scoped :  EC2, EBS volumes

## Shared Responsibility Model Diagram

![[Pasted image 20261121235748.png]]



### How can users access AWS 

- AWS Management Console (protected by password + MFA)
- AWS CLI: protected by access keys, it's a tool that enables you to interact with aws using command-line shell, 
- AWS SDK (Software Development Kit): for code, protected by access keys, Embedded within your application
- AWS CloudShell : it is a browser-based CLI and the recommended alternative of using AWS CLI

- **Notes :** Use Access Keys for Programmatic Access (CLI / SDK ) 

### AWS CloudShell

- it's basically a terminal in the cloud of aws 



### Aws Public IPv4 pricing:

- AWS started charging for IPv4's in order to push people to migrate to v6, no matter if the Ip is dynamic or static, every Ip that's public facing and not private is costing around 3.65 a month