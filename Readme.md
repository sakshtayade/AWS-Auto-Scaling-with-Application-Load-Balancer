# AWS Auto Scaling with Application Load Balancer (ALB)

## Introduction
This project focuses on implementing Auto Scaling with an Application Load Balancer (ALB) in Amazon Web Services (AWS).This project focuses on implementing Auto Scaling with an Application Load Balancer (ALB) in Amazon Web Services (AWS). The main goal is to design a system that can automatically handle varying levels of web traffic by launching or terminating EC2 instances as needed, ensuring high availability, cost efficiency, and fault tolerance. In this setup, multiple web applications—Home, Mobile, and Laptop—are deployed using Launc Templates and managed by their respective Auto Scaling Groups (ASGs). An Application Load Balancer intelligently distributes traffic across these applications using listener rules based on URL paths. This project is ideal for anyone learning AWS scalability concepts, and it provides practical experience in configuring EC2 instances, ASG policies, Target Groups, and Load Balancers in a real-world environment

The main goal is to design a system that can automatically handle varying levels of web traffic by launching or terminating EC2 instances as needed, ensuring:
- High availability  
- Cost efficiency  
- Fault tolerance  

In this setup, multiple web applications — **Home, Mobile, and Laptop** — are deployed using Launch Templates and managed by their respective Auto Scaling Groups (ASGs).

An Application Load Balancer intelligently distributes traffic across these applications using listener rules based on URL paths.
 
![](./img/45eb45bf-7db6-4620-9c71-647ae152b9d6.jpg)

---

## Project Overview
This project demonstrates how to design and deploy a highly available and scalable web architecture on AWS using:
- Launch Templates  
- Auto Scaling Groups (ASG)  
- Target Groups  
- Application Load Balancer (ALB)  

The architecture supports multiple application versions and automatically scales EC2 instances based on traffic.

---

## Architecture Components

### 1. Launch Templates (LT)

Three separate launch templates were created:

- **Home-LT** → For Home application  
- **Mobile-LT** → For Mobile application  
- **Laptop-LT** → For Laptop application  

Each launch template includes:
- AMI ID  
- Instance type  
- Key pair  
- Security group  
- User data (to install and start the application)

![](./img/WhatsApp%20Image%202025-12-17%20at%2010.19.24%20PM.jpeg)

---

### 2. Auto Scaling Groups (ASG)

Three Auto Scaling Groups were created:

- **Home-ASG** → Uses Home-LT  
- **Mobile-ASG** → Uses Mobile-LT  
- **Laptop-ASG** → Uses Laptop-LT  

**Features:**
- Minimum, desired, and maximum capacity defined  
- Automatic instance replacement on failure  
- High availability across multiple Availability Zones  

![](./img/WhatsApp%20Image%202025-12-17%20at%2010.19.50%20PM.jpeg)

---

### 3. Target Groups

Each ASG is associated with its own target group:

- **Home-TG**  
- **Mobile-TG**  
- **Laptop-TG**  

**Configuration:**
- Target type: EC2 instances  
- Protocol: HTTP  
- Health checks enabled  

![](./img/WhatsApp%20Image%202025-12-17%20at%2010.20.09%20PM.jpeg)

---

### 4. Application Load Balancer (ALB)

An Application Load Balancer distributes incoming traffic across instances.

**Configuration:**
- Internet-facing ALB  
- Associated with public subnets  
- Security group allowing HTTP (port 80)  

![](./img/WhatsApp%20Image%202025-12-17%20at%2010.20.27%20PM.jpeg)

---

### 5. Listener Rules (Path-Based Routing)

The ALB uses path-based routing:

| Path        | Target Group |
|------------|-------------|
| /home*     | Home-TG     |
| /mobile*   | Mobile-TG   |
| /laptop*   | Laptop-TG   |

![](./img/WhatsApp%20Image%202025-12-17%20at%2010.20.48%20PM.jpeg)

![](./img/WhatsApp%20Image%202025-12-17%20at%2010.21.03%20PM.jpeg)

---

## Security Best Practices

- Separate security groups for ALB and EC2 instances  
- Only required ports opened (HTTP/SSH)  
- Health checks ensure traffic reaches only healthy instances  

---

## Conclusion

This project provides hands-on experience with AWS Auto Scaling and Application Load Balancer.

It demonstrates how to build a scalable, reliable, and production-ready cloud infrastructure using best practices.

