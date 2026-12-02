


## EBS Volume

- stands for Elastic Block Store is a storage drive that you can attach to your instance
- EBS is a network drive (not a physical drive) which means there might be a bit of latency 
- Some EBSs has **multi-attach** feature which allows it to be attached to multiple instances at once
- They are bound to a specific AZ, i.e. An EBS volume in eu-central-1a cannot be attached to an EC2 in eu-central-1b
- EBS volumes has delete on termination feature when attached to an EC2, By default the root volume of an instance has the feature enabled, any other attached is disabled
- EBS Elastic Volumes allows you to modify and increase the size live while it is still attached

## EBS Snapshot

- Snapshots for EBS are region scoped and can be copied to another region
- Snapshots allows you to create new EBS volumes from those snapshots 

## EC2 AMI

- Amazon Machine Image, region scoped, can be copied to other regions, building an AMI also create a snapshot under the hood, and it exists 3 types of AMI
	- Public AMI : AWS Provided
	- Your own : you can create and maintain them
	- AWS Marketplace : AMI someone else made

## EC2 Image Builder

- Used to automate , validate, maintain and test EC2 Amazon Machine Images (IAM)
- Free service (only pay for the underlying resources like the EC2 instance running that you're creating the image from and a second to test that image post build for example) 

## EC2 Instance Store 

- EC2 Instance Store is ephemeral physical storage (typically NVMe SSDs or HDDs) physically attached directly to the host server running your virtual machine.
- Better I/O performance than network drive like EBS
- So when you need a high-performance hardware disk (hard drive), use EC2 Instance Store 
- Storage will be lost if the instance attached to the drive was stopped or terminated or when experiencing an underlying Drive Failure
- 