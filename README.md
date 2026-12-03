# AWS EC2 Auto Scaling – Dynamic Infrastructure Management

## Project Overview

This project demonstrates how to configure Amazon EC2 Auto Scaling to automatically adjust the number of EC2 instances based on application demand.

The objective is to improve application availability, scalability, and reliability while reducing the need for manual instance management.

## Objectives

- Understand EC2 Auto Scaling.
- Create and configure a Launch Template.
- Configure an Auto Scaling Group (ASG).
- Set minimum, desired, and maximum instance capacity.
- Configure scaling policies.
- Integrate Auto Scaling with an Application Load Balancer (ALB) and Target Group.
- Test automatic scaling behaviour.

## AWS Services Used

- Amazon EC2
- EC2 Auto Scaling
- Application Load Balancer (ALB)
- Target Groups
- Amazon CloudWatch

## Architecture

User / Client
    |
    v
Application Load Balancer
    |
    v
Target Group
    |
    v
EC2 Auto Scaling Group
    |
    +---- EC2 Instance 1
    |
    +---- EC2 Instance 2
    |
    +---- EC2 Instance 3

## Implementation Steps

### 1. Create a Launch Template
- Created a Launch Template to define EC2 instance configurations.
- Configured the instance type, AMI, security group, and User Data.
- Used User Data to automate Apache HTTP Server installation.

### 2. Create an Auto Scaling Group
- Created an Auto Scaling Group using the Launch Template.
- Configured minimum, desired, and maximum capacity.
- Selected the appropriate VPC and subnets.

### 3. Configure Load Balancing
- Integrated the Auto Scaling Group with an Application Load Balancer.
- Attached the Target Group to the Auto Scaling Group.
- Verified that newly launched EC2 instances registered with the Target Group.

### 4. Configure Scaling Policies
- Configured automatic scaling based on resource utilisation.
- Used CPU utilisation as the scaling metric.
- Allowed Auto Scaling to launch additional instances when demand increased.

### 5. Test Auto Scaling
- Generated CPU load to test scaling behaviour.
- Monitored EC2 instance launches.
- Verified that additional instances were registered with the Target Group.
- Observed the Auto Scaling Group's activity history.

## Key Learnings

- Understanding how EC2 Auto Scaling works.
- Difference between minimum, desired, and maximum capacity.
- How Launch Templates automate EC2 provisioning.
- How CloudWatch metrics support scaling policies.
- How ALB distributes incoming traffic across registered instances.
- How Auto Scaling improves application availability.
- Understanding the relationship between EC2, ALB, Target Groups, and Auto Scaling.

## Project Outcome

Successfully configured and tested an EC2 Auto Scaling environment integrated with an Application Load Balancer and Target Group.

Verified that additional EC2 instances could be launched automatically based on scaling conditions and registered with the Target Group.

This project provided practical experience with scalable and highly available AWS infrastructure.

## Cleanup

To avoid unnecessary AWS charges:
- Deleted the Auto Scaling Group.
- Terminated associated EC2 instances.
- Deleted the Launch Template if no longer needed.
- Deleted the Load Balancer and Target Group if they were created specifically for this project.

## Author

AWS Cloud Portfolio Project – Project 8
