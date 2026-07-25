# Highly Available Blood Bank Management System on AWS

## The problem

Most blood bank management demos run on a single server. That's fine for a school project, but it's not how anything real gets deployed — one instance going down means the whole system is offline, and a database sitting on the open internet is a liability. This project builds the same kind of application, but on infrastructure that actually survives failure and doesn't expose anything it shouldn't.


<img width="2720" height="2820" alt="blood_bank_vpc_network_architecture" src="https://github.com/user-attachments/assets/ffb783d4-cf62-4d82-8088-7ffc447d6e3e" />


---

## The design

The system is split into three layers, and each layer only talks to the one next to it:

**Layer 1 — Edge.** An Application Load Balancer is the only thing exposed to the internet. Everything else sits behind it.

**Layer 2 — Application.** EC2 instances running the blood bank app, spread across multiple Availability Zones, registered in a Target Group that the load balancer checks continuously.

**Layer 3 — Data.** An RDS database in private subnets. No public IP, no direct route from the internet — only the application layer's security group can reach it.

Sitting off to the side is a Bastion Host: one small, locked-down instance whose only job is letting an administrator SSH in and reach the private layer when something needs fixing. It's the single door into the back rooms.

All of it lives inside one custom VPC, with public and private subnets in at least two Availability Zones, so that losing a zone doesn't mean losing the system.

## How a request actually moves through it

1. A user hits the load balancer's DNS endpoint.
2. The load balancer checks its Target Group, picks a healthy EC2 instance, and forwards the request.
3. The EC2 instance queries RDS over a private, internal-only connection.
4. The response travels back the same path. At no point does traffic touch the database directly, and at no point does a client know or care which instance answered.

If an instance fails a health check mid-flight, the Target Group stops routing to it within seconds — no manual failover, no downtime for the user.

--- 

## Services, and what they're actually doing here

## Amazon VPC:

The network boundary for the whole project. A custom VPC is carved into public and private subnets, duplicated across at least two Availability Zones. Public subnets hold anything that needs to face the internet — the load balancer, the bastion. Private subnets hold RDS, and nothing in them has a public IP. Route tables and security groups are scoped per tier, so a resource can only be reached by the specific thing in front of it, not by "anywhere."

## Amazon EC2:

The compute layer running the actual application — donor registration, inventory lookups, blood request handling. Instances are launched in public subnets across multiple AZs and registered with the Target Group, so the load balancer always has more than one place to send traffic.

## Application Load Balancer:

The single public-facing entry point. Every client request lands here first. The ALB inspects incoming traffic, checks which instances are currently healthy, and forwards each request to one of them — spreading load evenly and giving the system somewhere to fail over to if an instance drops.

## Target Groups

The bridge between the load balancer and the EC2 fleet. A Target Group is a registered set of instances plus a health check definition — protocol, path, interval, and failure threshold. The ALB polls this continuously; any instance that stops responding correctly gets pulled out of rotation automatically, with no manual intervention needed.

## Amazon RDS

The managed database holding donor records, blood unit inventory, and request history. It lives exclusively in private subnets, with a security group that only permits inbound connections from the EC2 tier's security group. It's never reachable from the public internet, and (where configured Multi-AZ) has a standby replica ready to take over if the primary fails.

## Bastion Host

A minimal, purpose-built EC2 instance in a public subnet whose only job is administrative access. Its security group allows SSH from a small set of trusted IPs and nothing else. Administrators connect to the bastion first, then hop from there into private-subnet instances — meaning no private resource ever needs a direct route from the internet, and every administrative session has one clear, auditable point of entry.

---

## ScreenShots

**VPC**

<img width="940" height="232" alt="image" src="https://github.com/user-attachments/assets/88cf3bd3-2621-4bd2-9797-c773387c36ad" />

---

**Subnets**

<img width="940" height="332" alt="image" src="https://github.com/user-attachments/assets/5eaa124c-1010-4401-8341-bd3615a3237d" />

---

**RouteTables**

<img width="940" height="185" alt="image" src="https://github.com/user-attachments/assets/36a45806-38d4-48e8-98af-d26d36aecb2d" />

---

**InternetGateWay**

<img width="940" height="150" alt="image" src="https://github.com/user-attachments/assets/c55a2994-387e-41c7-94f2-dcd18cf732be" />

---

**NAT Gateway**

<img width="940" height="163" alt="image" src="https://github.com/user-attachments/assets/9505a946-9e7e-46a8-940b-9efaa7f0da43" />

---

**Launch Template**

<img width="940" height="158" alt="image" src="https://github.com/user-attachments/assets/8f6f97d6-cec2-487a-88b2-e6945142aa6f" />

---

**Load Balancers**

<img width="940" height="158" alt="image" src="https://github.com/user-attachments/assets/4526a7ad-0e89-4cc1-bf92-c9f8a8554898" />

---


**Target Groups**

<img width="940" height="189" alt="image" src="https://github.com/user-attachments/assets/0c2438e4-c13b-468b-a17e-0b18663d9bb1" />

<img width="940" height="201" alt="image" src="https://github.com/user-attachments/assets/d79e5964-d534-4417-870c-7a5cc1fc9722" />

---

**RDS**

<img width="940" height="292" alt="image" src="https://github.com/user-attachments/assets/2fd15f32-8dd3-47dd-821a-935b909db362" />

---

**EC2**

<img width="940" height="158" alt="image" src="https://github.com/user-attachments/assets/176b3169-d72c-4c30-9627-a39c046fe071" />

---

**Apache webserver**

<img width="940" height="335" alt="image" src="https://github.com/user-attachments/assets/53507169-fdd7-43b0-9c53-075dc1e88ab7" />

---

**Application Overview**

<img width="940" height="447" alt="image" src="https://github.com/user-attachments/assets/c43f29e1-ac9a-465c-96c1-b9894211982f" />

---

## Why it's built this way

A load balancer with a Target Group means the app tier can lose an instance without losing the app. Multi-AZ subnets mean the same is true of an entire zone. Keeping RDS private and reachable only from EC2's security group means a compromised web server doesn't hand over the database for free. And routing all admin access through one bastion means there's exactly one place to lock down, monitor, and audit — instead of SSH scattered across every box.

## Running it

```bash
git clone https://github.com/Krish951565/Highly-Available-Blood-Bank-Management-System-on-AWS.git
```

From there: stand up the VPC and subnets, launch the bastion, bring up RDS in the private subnets, launch the EC2 instances and register them with the Target Group, then point the load balancer at it.

---

**Author:** [Krish951565](https://github.com/Krish951565)
