# Log & Security Event Platform

Centralized platform to ingest, process, and store application and security logs
using Kafka, AWS serverless services, and Azure-based CI/CD.

## Architecture
Producers → Kafka → Lambda → DynamoDB + S3

## Tech Stack
- AWS: EC2, S3, Lambda, DynamoDB, CloudWatch
- Azure: DevOps Pipelines, Key Vault
- Kafka, New Relic, Git
