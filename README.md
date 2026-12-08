
# Custom VPC: Public Web Server and Private Server

I built this lab to understand how AWS keeps some servers open to the internet and others hidden away. This is the basic network layout that most real web applications are built on. I built it by hand in the AWS Console, step by step, and tested it by breaking it on purpose.

## Architecture

![Architecture diagram](architecture/vpc-diagram.png)

## What I built

- A VPC called lab-vpc with the IP range 10.0.0.0/16, in us-east-1
- Four subnets spread across two Availability Zones (us-east-1a and us-east-1b):
  - public-a: 10.0.1.0/24
  - public-b: 10.0.2.0/24
  - private-a: 10.0.3.0/24
  - private-b: 10.0.4.0/24
- An Internet Gateway (lab-igw) attached to the VPC
- Two route tables: public-rt and private-rt, each linked to two subnets
- lab-web: an EC2 instance in public-a with a public IP, running nginx
- lab-private: an EC2 instance in private-a with no public IP
- Two security groups: web-sg and private-sg

I only launched instances in the "a" subnets. The "b" subnets are there to show how the design spreads across two Availability Zones, so a future version can survive if one zone fails.

## How it works

### Route tables

A route table tells a subnet where to send its traffic. I made two:

**public-rt** has two routes:
- `10.0.0.0/16 -> local`: lets anything inside the VPC talk to anything else inside the VPC
- `0.0.0.0/0 -> lab-igw`: sends all other traffic to the Internet Gateway

The route to the Internet Gateway is what makes a subnet "public". Without it, an instance can't reach the internet (for example to run `sudo yum update`) and the internet can't reach it either.

**private-rt** has only the `local` route. It has no route to the internet, so the instance in the private subnet can't be reached from outside, and it can't reach out either.

### Security groups

A security group is a firewall attached to an instance.

- **web-sg** allows TCP 80 (HTTP) from anywhere, so anyone can load the website. It allows TCP 22 (SSH) from my IP only. This is my network's public IP address, not my laptop's private IP.
- **private-sg** allows TCP 22 only from web-sg. Instead of typing an IP range, I pointed it at the other security group, so only instances in web-sg can connect.

### Getting into the private server (bastion host)

lab-private has no public IP, so I can't SSH into it directly from my laptop. Instead I SSH into lab-web first, and then SSH from lab-web into lab-private. This is called a bastion host (or jump host): one public server acts as the only door into the private area.

```
My laptop --SSH--> lab-web (public) --SSH--> lab-private (no public IP)
```

The second connection never leaves the VPC. It uses the local route.

### What about NAT? (not built in this lab)

Right now lab-private can't reach the internet at all. If it needed to download updates, I would add a NAT Gateway:

- The NAT Gateway sits in a public subnet and has an Elastic IP.
- The private route table gets a new route: `0.0.0.0/0 -> NAT Gateway`.
- When a private instance sends traffic out, the NAT Gateway swaps the instance's private IP for its own Elastic IP, and the Internet Gateway sends it on.
- If lots of private instances share one NAT Gateway, it uses port numbers to remember which reply belongs to which instance.
- It only works outbound. The internet can't start a connection to a private instance through it.

I didn't build it because a NAT Gateway costs money for every hour it runs, and this lab was for learning.

## Traffic flows

**Browser to the website:**
```
Browser -> Internet -> lab-igw -> public subnet -> web-sg (port 80 allowed) -> nginx
```
The reply goes back the same way, through the public route table and the Internet Gateway.

**Me to the private server:**
```
Laptop -> Internet -> lab-igw -> lab-web (web-sg allows port 22 from my IP)
       -> local route -> lab-private (private-sg allows port 22 from web-sg)
```

## Testing

- I opened the public IP of lab-web in my browser and saw the nginx welcome page.
- I connected by SSH from my laptop into lab-web.
- From lab-web I connected by SSH into lab-private using its private IP (10.0.3.80).
- lab-private has no public IP, so there is no way to reach it directly from the internet.

## What I broke and how I fixed it

I removed the `0.0.0.0/0 -> lab-igw` route from the public route table, then tried to open the nginx page.

**What I saw:** The page didn't load, and the browser eventually timed out.

**Why:** nginx was still running fine on port 80. But without the route to the Internet Gateway, the public subnet had no path to the internet, so the reply could never get back to my browser and nothing could reach the instance in the first place. The browser kept waiting for an answer that never came.

**What I learned:** A timeout means packets are getting lost on the way, which points to routing, a security group, or a firewall. "Connection refused" is different: it means the packets arrived but nothing was listening on that port, which points to the service itself. Because I got a timeout, I knew to check the network path and not nginx.

**The fix:** I added the `0.0.0.0/0 -> lab-igw` route back to the public route table, and the page loaded again.

## Security decisions

- The private instance has no public IP and no route to the internet.
- SSH to the private instance is only allowed from web-sg.
- SSH to the web server is only allowed from my own IP, not from everywhere.
- Only port 80 is open to the world.

## Cost

I used Free Tier eligible instances and didn't create a NAT Gateway, because it charges by the hour. The trade-off is that the private instance can't download updates. After the lab I stopped the instances so they would not keep running.

## Shortcuts I took and what I would do in production

- **I copied my private key onto lab-web** so I could make the SSH hop to lab-private. That is a shortcut for the lab. A private key sitting on an internet-facing server is a risk: if someone broke into lab-web, they'd have the key to the private server too. In production I would use SSH agent forwarding, or better, AWS Systems Manager Session Manager, which needs no open SSH port and no keys at all.
- I would add a NAT Gateway so private instances can download updates.
- I would run servers in both Availability Zones behind a load balancer.
- I would rebuild the whole thing with Terraform instead of clicking through the Console.

## Screenshots

**VPC resource map**
![VPC resource map](screenshots/01-vpc-resource-map.png)

**Public route table (route to the Internet Gateway)**
![Public route table](screenshots/02-public-route-table.png)

**Private route table (local route only)**
![Private route table](screenshots/03-private-route-table.png)

**web-sg inbound rules**
![web-sg rules](screenshots/04-web-sg.png)

**private-sg inbound rules**
![private-sg rules](screenshots/05-private-sg.png)

**IGW Page**
![IGW](screenshots/07-igw.png)

**nginx page loading from the internet**
![nginx page](screenshots/06-nginx-page.png)

## Skills shown

VPC design, subnets and CIDR, route tables, Internet Gateway, security groups, EC2, nginx, SSH and bastion host pattern, network troubleshooting.
