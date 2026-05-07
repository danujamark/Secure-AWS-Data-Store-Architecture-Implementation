# Secure-AWS-Data-Store-Architecture-Implementation
AWS data storage project implementing secure and scalable services including S3, RDS, DynamoDB, and ElastiCache with encryption, backups, monitoring, and high availability.

## Overview

This project demonstrates the implementation of secure and scalable AWS data storage services by integrating Amazon S3, Amazon RDS, DynamoDB, and ElastiCache (Redis).

The architecture focuses on security, high availability, performance optimisation, automated backups, encryption, and scalable data access patterns used in real-world cloud environments.

---

## Architecture Components

- Amazon S3
- Amazon RDS (Multi-AZ)
- Amazon DynamoDB
- DynamoDB Global Secondary Index (GSI)
- Amazon ElastiCache (Redis)
- AWS Security Groups
- Automated Backups
- Lifecycle Management
- Server-Side Encryption

---

## Project Objectives

- Build secure cloud-based storage architecture
- Implement encrypted object storage
- Configure high availability databases
- Improve query efficiency using DynamoDB GSI
- Reduce latency using Redis caching
- Demonstrate end-to-end AWS data integration

---

## Services Implemented

### Amazon S3
- Created encrypted S3 bucket
- Enabled bucket versioning
- Configured lifecycle policies
- Implemented object transition and expiration rules

### Amazon RDS
- Configured Multi-AZ RDS deployment
- Enabled automated backups
- Configured DB subnet groups
- Implemented secure database connectivity

### Amazon DynamoDB
- Created scalable NoSQL table
- Configured Global Secondary Index (GSI)
- Implemented indexed query patterns

### Amazon ElastiCache (Redis)
- Created Redis caching cluster
- Configured Redis subnet group
- Implemented Redis security group
- Enabled low-latency caching layer

---

## Network Design

| Component | Purpose |
|---|---|
| Amazon S3 | Object storage |
| Amazon RDS | Relational database |
| DynamoDB | NoSQL fast-access storage |
| ElastiCache Redis | In-memory caching |
| Security Groups | Controlled network access |
| Private Subnets | Secure backend deployment |

---

## Tasks Completed

### S3 Bucket Configuration
- Created encrypted S3 bucket
- Enabled:
  - Versioning
  - SSE-S3/SSE-KMS encryption
  - Lifecycle management
- Configured:
  - Standard-IA transition
  - Glacier transition
  - Object expiration rules

### Multi-AZ RDS Setup
- Created DB subnet group
- Selected multiple Availability Zones
- Enabled:
  - Multi-AZ deployment
  - Automated backups
- Verified high availability configuration

### DynamoDB + GSI Configuration
- Created DynamoDB table
- Configured partition key and sort key
- Added Global Secondary Index:
  - email-index
- Implemented sample query logic

### Redis Cache Deployment
- Created Redis security group
- Configured Redis subnet group
- Deployed Redis cluster
- Validated Redis endpoint availability

---

## Integration Workflow

### End-to-End Data Flow

```text
User Upload
    ↓
Amazon S3 (profile image storage)
    ↓
Amazon RDS (main relational data)
    ↓
DynamoDB (fast indexed lookups)
    ↓
Redis Cache (performance optimisation)
```

---

## Security Features

- Server-side encryption enabled
- Multi-AZ high availability
- Automated backups
- Private subnet deployment
- Security group-based access control
- Restricted inbound database access

---

## Technologies Used

- AWS S3
- Amazon RDS
- Amazon DynamoDB
- DynamoDB GSI
- Amazon ElastiCache Redis
- AWS Security Groups
- AWS Networking

---

## Validation Performed

- Verified S3 encryption
- Verified S3 versioning
- Tested lifecycle configuration
- Verified Multi-AZ RDS status
- Tested DynamoDB indexed queries
- Verified Redis cluster availability
- Confirmed secure EC2-to-RDS connectivity

---

## Learning Outcome

This project demonstrates practical knowledge of:

- AWS secure storage architecture
- Multi-service cloud integration
- High availability database deployment
- NoSQL indexing strategies
- In-memory caching implementation
- Lifecycle-based storage optimisation
- Cloud security best practices
- Enterprise-grade AWS data architecture
