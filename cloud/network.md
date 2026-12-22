## How Docker Compose used to hide networking
* A catchy title, isn't it? This is the main problem when migrating from Docker to AWS: you go from "It works on my machine" (the pre-Docker arc) to saying "It works on my Docker"—which is no good. Let's break down the core layers of AWS's networking architecture hierarchically, so it's clear what to start with and what to finish with. Before that, here's why Docker Compose hides it: it's built for local development, so you can test how your code behaves outside your host environment. The only networking layer you usually touch is the `networks: <your-network>` block attached to each service—meaning you bypass everything underneath. Let's map out the rest.

## Hierarchically explained networking
* Think of declaring all of this as building your own kingdom. Let's start with the biggest part.

### Regions
* Before building your kingdom, you need to choose where exactly you're building it—the piece of land. Fortunately, AWS is a wealthy landlord and offers plenty of regions to rent from: `eu-north-1`, `eu-central-1`, `us-east-1`, etc.

### AZs (Availability Zones)
* AWS divides each region into multiple chunks of land called Availability Zones (AZs), which hold AWS's data centers. For example, `eu-north-1` holds three AZs, and each AZ contains multiple discrete data centers. They're separated this way so if something happens to one AZ where your infrastructure sits, you can fail over to a healthy AZ in milliseconds (when paired with redundant compute and a load balancer).

### VPC (Virtual Private Cloud)
* A VPC isn't below AZs in the hierarchy—it spans across them at the regional level. Think of it as the castle fences granted to you by the landlord (AWS) inside a region. Since thousands of servers run in the same region, these fences isolate your resources from everyone else's (it's usually recommended to use a VPC per project or environment). Because a VPC extends across multiple AZs, your services can communicate across them seamlessly and fail over fast. Creating a VPC gives you a large private IP range (e.g., `10.0.0.0/16` — 65,536 IP addresses), and from there you carve it up and restrict access.

### Subnets
* Think of it as saying: "I have land and fences, and each tier of my kingdom needs a specific plot of land inside those fences, not the whole thing." That's where subnets come in. A subnet is a slice of your VPC tied to a single AZ—you specify a smaller CIDR block (e.g., `10.0.1.0/24` — 256 IP addresses, where AWS reserves 5), and you typically place one subnet in AZ1, a second in AZ2, and a third in AZ3.

### Internet Gateways (IGW)
* Now that you have the land, fences, and plots chosen where you'll build your kingdom (subnets), you need a front gate so traffic can move in and out. Without an Internet Gateway, your kingdom is completely isolated and can't communicate with the outside internet at all.

### Route Tables
* Think of Route Tables as the road signs of your kingdom. Every subnet is associated with one route table, which checks where outgoing traffic is trying to go and points it to the right target. For example, it tells a subnet: "If traffic is headed inside `10.0.0.0/16`, keep it `local`. If it's headed to the internet (`0.0.0.0/0`), send it to the Internet Gateway (making the subnet public), or send it to a NAT Gateway (keeping the subnet private)."

### EIP (Elastic IP)
* Standard public IPv4 addresses given by AWS are ephemeral—if a resource stops and starts, AWS releases the old IP and assigns a new random one. An Elastic IP (EIP) is a static, permanent public IPv4 address reserved for your account that persists until you manually release it.
* You don't pick the IP address yourself or point the EIP directly to your VPC—AWS assigns you a public IP, and you attach it to a specific resource (most commonly a NAT Gateway, or an EC2 instance/load balancer).
* For private subnets, the EIP gives your NAT Gateway a fixed, predictable outbound identity on the internet (which is useful if external APIs need to allowlist your IP).

### NAT Gateway (Network Address Translator Gateway)
* Think of the NAT Gateway as a security guard at a desk inside a public subnet, and the EIP as the public phone number written on the guard's desk. Your servers in a private subnet only have private IPs (like `10.0.2.15`), and the Internet Gateway refuses to send packets to the public internet with a private IP. Assigning an EIP gives the NAT Gateway a permanent public identity that never changes even if AWS replaces the underlying NAT hardware behind the scenes.

#### How the NAT Gateway and EIP interact (Outbound)
1. Your private server (`10.0.2.15`) sends a request (e.g., to an external API) to the NAT Gateway.
2. The NAT Gateway writes down a note in its tracking table: "Server `10.0.2.15` just asked `api.example.com` a question on port 54321."
3. It swaps `10.0.2.15` for the EIP (e.g., `13.48.50.100`) as the return address and sends the packet out through the Internet Gateway.
4. When `api.example.com` replies to `13.48.50.100`, the reply lands back at the NAT Gateway.
5. The NAT Gateway checks its note, swaps the EIP back to `10.0.2.15`, and delivers the response to your private server.

#### Why it drops random inbound traffic
* If a random bot or attacker on the internet sends a request directly to your EIP (`13.48.50.100`), the packet reaches the NAT Gateway, which checks its tracking table: "Did anyone inside my private subnet actually ask this IP a question?"
* Because there is no matching outbound request—and no rule forwarding unsolicited traffic inward—the NAT Gateway immediately drops the packet. (Meanwhile, internal traffic between services in the same VPC uses the `local` route and never touches the NAT Gateway or Internet Gateway.)

### Security Groups
* Now that everything is done, the network still don't know how to make the services interact with each (since each service are within the fences, it cannot directly travel to another service), so here we precise egress (outbound) ports and ingress (inbound) ports - if the backend needs to interact with the database, we add an egress 5432 (postgres's port) port to the backend security group and an ingress 5432 port - so they can interact with each other

## The big picture
Full workflow:
* You pick yourself a region -> You create yourself an VPC -> You create multiple subnets -> You add a internet gateway -> you create an EPI -> you attach the EPI to the NAT Gateway -> You add the public subnets to a public rounding table (exposes via Internet Gateway) / You add the private subnets to a private rounding table (exposes via NAT) 