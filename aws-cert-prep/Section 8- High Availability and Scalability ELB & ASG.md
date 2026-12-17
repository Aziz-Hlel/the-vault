



## Elastic Load Balancer (ELB)

- An Elastic Load Balancer is a managed load balancer
- AWS has 4 kind of managed LB:
	- **Classic Load balancer**
	- **Application Load balancer**
	- **Network Load balancer**
	- **Gateway Load balancer**
- Some load balancers can be setup as internal (private) or external (public) ELB



## Application Load Balancer

- It's layer7 (Http)
- Supports HTTP/2 and WebSocket

## Network Load Balancer

- NLB is Layer 4 is allows forwarding TCP & UDP traffic to your instances
- NLB are used for extreme performance TCP or UDP traffic
- NLB has one static IP per AZ