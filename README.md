# Secure Multi-Tier WordPress Architecture on AWS

## Project Overview
This project implements a secure, scalable, and highly available multi-tier architecture on AWS. It isolates the presentation layer and database layer across different subnets, ensuring security best practices. The architecture utilizes Amazon EC2 instances to host a WordPress application on Apache, backed by a MySQL database safely shielded in a private subnet.

## Architecture Description
The architecture leverages several AWS components to deliver security and reliability:

- **VPC & Subnets**: A custom Virtual Private Cloud (VPC) with Public and Private Subnets across availability zones.
- **Public Subnet**: Houses the Internet-facing components like the NAT Gateway and the Bastion Host. 
- **Private Subnet**: Contains our sensitive instances – the EC2 hosting WordPress and the EC2 hosting the MySQL database.
- **Bastion Host**: A secure jump box placed in the public subnet to allow secure SSH access into instances running within the private subnets.
- **WordPress EC2**: Positioned in the private subnet, it communicates with the internet through the NAT Gateway and serves user requests.
- **MySQL EC2**: An isolated instance holding the WordPress database in the private subnet. Not directly reachable from the internet.
- **NAT Gateway & Internet Gateway**: The NAT Gateway provides outbound internet connectivity for the private subnets without exposing them to inbound traffic, while the Internet Gateway allows communication between the VPC and the Internet for the public subnets.

## System Architecture Diagram
Below is the system architecture implemented:

![Architecture](architecture/architecture-diagram.png)

## Deployment Steps
1. **Network Setup**: Create a VPC with Public and Private Subnets in your preferred AWS region.
2. **Gateways**: Provision and attach an Internet Gateway for the public subnets, and a NAT Gateway in the public subnet for private instances' outbound access.
3. **Security Groups**: Configure stringent security group rules to limit traffic. E.g., Database SG only accepts connections from the Web server SG.
4. **Bastion Host**: Deploy a Bastion EC2 instance in the public subnet and configure SSH keys.
5. **Database Setup**: Deploy a MySQL Server on an EC2 instance in the private subnet.
6. **WordPress Setup**: Deploy an App Server EC2 instance in the private subnet, install Apache, PHP, and WordPress. Configure it to connect to the MySQL instance.
7. **Testing**: Access the WordPress endpoint and confirm it's loading properly.
