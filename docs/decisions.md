# Architecture Decisions

## Why Kafka?
- Decouples producers and consumers
- Handles burst traffic
- Enables async processing

## Why DynamoDB?
- Serverless scaling
- Low-latency lookups
- No schema migrations

## Why S3 for raw logs?
- Cheap
- Immutable
- Auditable

## Why Azure CI/CD?
- Centralized pipelines
- Cross-cloud deployment
- Secure secret handling via Key Vault
