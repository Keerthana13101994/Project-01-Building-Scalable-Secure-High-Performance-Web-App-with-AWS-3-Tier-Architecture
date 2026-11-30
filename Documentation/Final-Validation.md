# Final Validation – AWS Three-Tier Architecture

## 1. Project Overview
Successfully implemented and tested a three-tier web application using AWS services in the Mumbai region (ap-south-1).

## 2. Architecture Components

### Network Layer
- Custom VPC: Project01-VPC
- Public and private subnets across two Availability Zones
- Internet Gateway
- NAT Gateway
- Route tables and subnet associations

### Web Tier
- Amazon EC2 – Amazon Linux 2023
- Nginx web server
- Public Application Load Balancer
- Frontend HTML application

### Application Tier
- Private Ubuntu EC2 instance
- Python Flask application
- Internal Application Load Balancer
- Nginx reverse proxy forwarding requests to the internal load balancer

### Database Tier
- Amazon RDS MySQL 8.4
- Database: feedbackdb
- Table: feedback
- Database hosted privately and accessed by the application tier

## 3. Application Request Flow

1. User accesses the application through the Public Application Load Balancer.
2. The load balancer forwards the request to the Web Tier.
3. Nginx serves the frontend application.
4. Feedback submissions are forwarded through the internal Application Load Balancer.
5. The Flask application processes the request.
6. Feedback is stored in the Amazon RDS MySQL database.
7. The application returns a success response to the user.

## 4. Final Validation Results

| Validation | Result |
|---|---|
| VPC and subnet configuration | Successful |
| Internet Gateway and NAT Gateway | Configured |
| Web EC2 deployment | Successful |
| Public ALB target health | Healthy |
| App EC2 deployment | Successful |
| Internal ALB target health | Healthy |
| Flask application response | Successful |
| RDS connectivity | Successful |
| Feedback submission through public website | Successful |
| Feedback records verified in MySQL | Successful |

## 5. Database Verification

The feedback table was queried after submitting test feedback through the public website.

Verified test records included:
- Test User
- Project Test
- Final Validation

The final validation feedback was successfully stored in Amazon RDS.

## 6. Security Configuration

- Web, application, and database tiers are deployed in their respective network layers.
- Application EC2 has no public IP address.
- RDS is privately accessible.
- Security groups control communication between the tiers.
- SSH access is provided through the Bastion Host and configured access rules.
- Database credentials must not be committed to GitHub.

## 7. Conclusion

The AWS three-tier web application was deployed successfully. End-to-end feedback submission was tested through the public load balancer, and the submitted records were verified in Amazon RDS MySQL.

The project demonstrates VPC networking, EC2 deployment, Application Load Balancers, Nginx, Flask, security groups, and managed database integration.

Note: This implementation uses one Web EC2 instance and one Application EC2 instance. Multi-AZ subnet infrastructure is configured, but this alone does not provide automatic instance-level high availability.
