roject Overview

In this project I architected a secure, isolated cloud network from scratch 
using Amazon VPC, implementing a defense-in-depth security posture with 
multi-layered firewalls and controlled traffic routing.

## AWS Services Used
- Amazon VPC
- Route Tables
- Security Groups
- Network ACLs

## Key Concepts Covered
- Route tables and how they direct traffic within a VPC
- Route destination and target configuration
- Security Groups as stateful instance-level firewalls
- Inbound vs outbound rules
- Network ACLs as stateless subnet-level firewalls
- Difference between Security Groups and Network ACLs
- Default vs custom Network ACL behaviour

## What I Built
- Configured a custom route table mapping outbound traffic to an Internet Gateway
- Created a Security Group with HTTP inbound rule on Port 80
- Implemented a custom Network ACL with numbered allow and deny rules
- Applied defense-in-depth by combining Security Groups and Network ACLs

## Key Learning
The biggest surprise was realising that defining an IP range and subnet 
is not enough to make a network function publicly. You have to explicitly 
attach an Internet Gateway AND create a route table rule mapping traffic 
through it. Also understanding that Security Groups are stateful while 
Network ACLs are stateless fundamentally changes how you write rules for each.

## Documentation
Full project documentation with screenshots available as PDF in this repository.
