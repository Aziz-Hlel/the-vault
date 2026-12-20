

- RDS is managed SQL DB service
- RDS supports :
	- MySQL
	- Postgres
	- MariaDb
	- Oracle
	- IBM
	- Microsoft SQL Server
	- Aurora (AWS proprietary database)
- RDS supports storage auto scaling, useful for applications with **unpredictable workloads**


## RDS Read Replicas

- RDS supports read replicas which can be set up within AZ, Cross AZ or Cross Region
- Replication is **Async** so reads are eventually consistent
- Replicas can be promoted to their own DB ( they become the Master DB, independent of the original DB )
- Read Replicas use case : 
	- You have a production database that is taking on normal load, You want to run a reporting application to run some analytics, You create a Read Replica to run the new workload there instead of overloading the main DB
- In AWS there's a network cost when data is transferred to another AZ, but for RDS you do not pay those fees as long as the read replicas within the same region (this is true for most aws managed services), but cross-region replicas will incur data egress fees


## RDS Multi-AZ (Disaster Recovery)

*note* : A failover is an automatic or manual switch from a failing primary system, server, network link, or component to a standby backup so service stays online. 

- RDS Multi-AZ uses synchronous replication to a **failover** instance to increase availability, it is not used for scaling
- The application connects to a single DNS name, and during a failover RDS automatically updates it to point to the standby/failover instance without manual intervention
- read replicas can also be configured as Multi-AZ for disaster recovery
- migrating from a single AZ to multi AZ is a zero downtime operation (no need to stop the DB)

	![[Pasted image 20261220004720.png|552]]


## RDS Custom

- Managed Oracle and Microsoft SQL Server with OS and Database customization (Access/ssh the underlying EC2 instance you database server running on)


## RDS Aurora

- Aurora is proprietary technology from AWS, optimized for the cloud (x3 postgres performance)
- **Aurora DB Cluster :** 
	- Feature providing you read replicas of your Db, and two endpoint , one for the Master for writes and Reader endpoint which act like a connection load balancing in front of all your replicas
- **Replicas Auto Scaling :** Aurora supports replicas auto scaling, which has a similar concept to the EC2 Auto Scaling Group, setting a policy to scale in and out based on metric like CPU usage


## Global Aurora

- Aurora Cross Region Read Replicas:
    - Useful for disaster recovery
    - Simple to put in place
- Aurora Global Database (recommended):
    - for cross-region disaster recovery (DR) and low-latency global reads, Aurora Global Database is the recommended AWS approach rather than Aurora Cross-Region Read Replicas, you set up 1 Primary Region (read / write)
    - Up to 10 secondary (read-only) regions, replication lag is less than 1 second
    - Up to 16 Read Replicas per secondary region
    - Helps for decreasing latency
    - Promoting another region (for disaster recovery) has an RTO of < 1 minute
    - **Typical cross-region replication takes less than 1 second** (if came up in the exam you know to choose Aurora Global Database)


## Aurora Machine Learning 

- Enables you to add ML-based prediction to your application via SQL
- Supports integration with AWS SageMaker and AWS Comprehend
- **Use Cases:** fraud detection, ads targeting, sentiment analysis 

	![[Pasted image 20261220151342.png]]


## Babelfish for Aurora PostgresSql 

- Allows Aurora PostgreSql to understand commands targeted for MS SQL Server (e.g. T-SQL), therefore MS SQL Server based application can work with Aurora Postgres with no to little code changes.
		![[Pasted image 20261220153127.png]]

