# Daily Training Diary — Week 2
**Period:** 6 July 2026 – 10 July 2026  
**Focus:** Web servers, databases, cloud fundamentals and practical AWS deployment

## Day 5 — 6 July 2026
### Topics covered
- Difference between a server and a web server.
- How browsers communicate with web servers to display web pages.
- Overview of Apache, Nginx, Tomcat and Kestrel, including their configuration files.
- Introduction to databases such as MySQL, MongoDB and Firebase.
- Introduction to Server-Side Rendering (SSR).
- Identification of Apache's default web directory: `/var/www/html`.
- Installation and configuration of Apache; starting the service and checking its status through Linux commands.
- Development of a personal portfolio website with images.
- Accessing the website through `localhost` and the server's IP address.
- Exploring Apache's `access.log` and learning how to restart the server.

### Learning outcome
Practised basic website development and hosting while learning how web servers handle requests and record access activity.

## Day 6 — 7 July 2026
### Topics covered
- Definition, evolution and importance of cloud computing.
- Basic cloud architecture.
- Key characteristics: on-demand self-service, broad network access, resource pooling, rapid elasticity and measured service.
- Benefits such as cost efficiency, scalability, high availability, flexibility, reliability, automatic updates, collaboration and disaster-recovery support.
- Introduction to Amazon Web Services (AWS), its advantages and commonly used services.
- Overview of services and web services and how applications communicate over the internet.
- Introduction to Service-Oriented Architecture (SOA) and reusable, independent services.
- Cloud service models:
  - **IaaS:** virtual machines, storage and networking; the user manages the operating system and applications.
  - **PaaS:** a development platform for building, testing and deploying applications.
  - **SaaS:** software delivered over the internet.
  - **FaaS:** individual functions executed in a serverless environment.

### Learning outcome
Developed a broader understanding of cloud architecture, AWS, web services, SOA and the main cloud service models.

## Day 7 — 8 July 2026
### Topics covered
- Shared-responsibility concepts across IaaS, PaaS and SaaS.
- Infrastructure layers and the responsibilities of the cloud provider and customer.
- Main AWS cost factors: compute, storage and data transfer.
- AWS global infrastructure: Regions, Availability Zones, data centres and Local Zones.
- Overview of AWS Regions in India, including Mumbai and Hyderabad.
- Introduction to Amazon EC2, Amazon S3, AWS Lambda and the AWS Management Console.
- Discussion of Microsoft's Project Natick, involving underwater data-centre research.
- Importance of checking service availability when selecting an AWS Region.
- High availability and recovery concepts using servers, Availability Zones and Regions.

### Learning outcome
Understood the basic structure of AWS global infrastructure, the factors that influence cloud costs and the importance of availability and recovery planning.

## Day 8 — 9 July 2026
### Practical work
- Created and configured an AWS account.
- Explored Amazon EC2 and its use for launching virtual servers.
- Launched an Ubuntu EC2 instance using an Ubuntu AMI and the `t3.micro` instance type.
- Created and downloaded a `.pem` key pair for secure SSH access.
- Identified the instance's Public IPv4 address and Public DNS.
- Explored the AWS Billing and Cost Management dashboard.
- Connected to the instance using EC2 Instance Connect and SSH from Windows terminals, including Command Prompt/PowerShell, Git Bash or WSL where applicable.
- Practised transferring files from the cloud server using SCP.
- Installed and started Nginx on the Ubuntu instance.
- Edited the default Nginx web directory at `/var/www/html/index.html`.
- Opened the hosted sample webpage using the EC2 public IP address.

### Learning outcome
Completed a basic cloud-server deployment and gained hands-on experience connecting to, configuring and hosting a webpage on an AWS EC2 instance.

## Day 9 — 10 July 2026
### Topics covered
- Introduction to AWS Identity and Access Management (IAM) and its role as a global AWS service.
- Creation of IAM users and configuration of login passwords.
- Permission management using IAM groups and IAM policies.
- How groups simplify permission assignment for multiple users.
- Security credentials and Multi-Factor Authentication (MFA).
- Common security threats, including keyloggers and brute-force attacks.
- Secure login practices and access-control principles.

### Learning outcome
Strengthened understanding of AWS identity management, user permissions, authentication and basic cloud-security practices.
