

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
- In AWS there's a network cost when data is transferred to another AZ, but for RDS you do not pay those fees as long as the read replicas within the same region (this is true for most managed services), but cross-region replicas will incur data egress fees


## RDS Multi-AZ (Disaster Recovery)

*note* : A failover is an automatic or manual switch from a failing primary system, server, network link, or component to a standby backup so service stays online. 

- RDS Multi-AZ uses synchronous replication to a **failover** instance to increase availability, it is not used for scaling
- The application connects to a single DNS name, and during a failover RDS automatically updates it to point to the standby/failover instance without manual intervention
- read replicas can also be configured as Multi-AZ for disaster recovery
- migrating from a single AZ to multi AZ is a zero downtime operation (no need to stop the DB)

	![[Pasted image 20261220004720.png|552]]


## RDS Custom

- Managed Oracle and Microsoft SQL Server with OS and Database customization (Access/ssh the underlying EC2 instance you database server running on)

