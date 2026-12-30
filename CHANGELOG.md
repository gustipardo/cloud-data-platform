# Changelog

All notable changes to this project will be documented in this file.

## [0.4.0] - 2025-07-15

### Added
- EventBridge rules for scheduled batch processing
- Dead letter queue for failed Lambda invocations
- X-Ray tracing for end-to-end request tracking

### Changed
- Increased processor Lambda memory to 512MB
- Updated DynamoDB GSI for better query performance

### Fixed
- Race condition in batch writer when processing large files
- Timestamp parsing for ISO 8601 formats with timezone offset

## [0.3.0] - 2025-05-20

### Added
- API Gateway HTTP API with CORS configuration
- `/events/stats` endpoint for aggregated statistics
- Health check endpoint at `/health`
- Session duration tracking and analytics

### Changed
- Migrated from REST API to HTTP API (lower latency, cost)
- Improved error handling in data processor

## [0.2.0] - 2025-04-10

### Added
- PostgreSQL analytics schema with migrations
- Daily aggregation tables
- Funnel analysis queries
- CloudWatch alarms for error rate monitoring
- SNS notifications for critical alerts

### Changed
- Switched DynamoDB to PAY_PER_REQUEST billing
- Added point-in-time recovery

## [0.1.0] - 2025-03-01

### Added
- Initial project setup
- S3 bucket for raw event ingestion
- Lambda data processor with validation and transformation
- DynamoDB event store with GSI
- Basic Terraform infrastructure
- Unit tests for core utilities

- Update dependency versions

- Improve API response caching

- Add retry logic for transient failures

- Add request validation middleware

- Add retry logic for transient failures

- Add request validation middleware

- Update monitoring thresholds

- Update dependency versions

- Add retry logic for transient failures

- Add retry logic for transient failures

- Update monitoring thresholds

- Add data quality checks

- Improve API response caching

- Update dependency versions

- Improve error message formatting

- Update monitoring thresholds

- Add data quality checks

- Improve API response caching

- Update monitoring thresholds

- Refactor event transformation pipeline

- Improve error message formatting

- Update Lambda runtime configuration

- Add request validation middleware

- Add request validation middleware

- Update dependency versions

- Update dependency versions

- Add request validation middleware

- Add data quality checks

- Improve error message formatting

- Add data quality checks

- Add retry logic for transient failures

- Improve API response caching

- Add data quality checks

- Optimize DynamoDB batch write operations

- Update Lambda runtime configuration

- Update dependency versions

- Add request validation middleware

- Update monitoring thresholds

- Update monitoring thresholds

- Add retry logic for transient failures

- Improve error message formatting

- Improve error message formatting

- Update Lambda runtime configuration

- Update dependency versions

- Improve error message formatting

- Optimize DynamoDB batch write operations

- Add request validation middleware

- Optimize DynamoDB batch write operations

- Update monitoring thresholds

- Update dependency versions

- Refactor event transformation pipeline

- Update Lambda runtime configuration

- Refactor event transformation pipeline

- Optimize DynamoDB batch write operations

- Optimize DynamoDB batch write operations

- Update monitoring thresholds

- Update monitoring thresholds

- Update dependency versions

- Add retry logic for transient failures

- Add request validation middleware

- Improve error message formatting

- Update monitoring thresholds

- Optimize DynamoDB batch write operations

- Update Lambda runtime configuration

- Optimize DynamoDB batch write operations

- Refactor event transformation pipeline

- Add data quality checks

- Update Lambda runtime configuration

- Add request validation middleware

- Improve API response caching

- Add data quality checks

- Improve API response caching

- Improve error message formatting

- Add request validation middleware

- Update dependency versions

- Refactor event transformation pipeline

- Refactor event transformation pipeline

- Improve API response caching

- Add retry logic for transient failures

- Update monitoring thresholds

- Update monitoring thresholds

- Optimize DynamoDB batch write operations

- Improve API response caching

- Add retry logic for transient failures

- Update Lambda runtime configuration

- Update Lambda runtime configuration

- Add data quality checks

- Update dependency versions

- Refactor event transformation pipeline

- Add data quality checks

- Optimize DynamoDB batch write operations

- Update Lambda runtime configuration

- Refactor event transformation pipeline

- Add retry logic for transient failures

- Add request validation middleware

- Add retry logic for transient failures

- Update Lambda runtime configuration

- Improve API response caching

- Update Lambda runtime configuration

- Improve error message formatting

- Improve API response caching

- Refactor event transformation pipeline

- Refactor event transformation pipeline

- Update dependency versions

- Add request validation middleware

- Update Lambda runtime configuration

- Improve error message formatting

- Optimize DynamoDB batch write operations

- Improve API response caching

- Refactor event transformation pipeline

- Add retry logic for transient failures

- Improve error message formatting

- Update Lambda runtime configuration

- Add retry logic for transient failures

- Improve API response caching

- Improve error message formatting

- Add request validation middleware

- Improve API response caching

- Refactor event transformation pipeline

- Update dependency versions

- Update monitoring thresholds

- Add data quality checks

- Add retry logic for transient failures

- Add data quality checks

- Update dependency versions

- Update dependency versions

- Refactor event transformation pipeline

- Update monitoring thresholds

- Add data quality checks

- Optimize DynamoDB batch write operations

- Improve API response caching

- Improve API response caching

- Improve API response caching

- Add request validation middleware

- Improve API response caching

- Improve error message formatting

- Refactor event transformation pipeline

- Add request validation middleware

- Update Lambda runtime configuration

- Update dependency versions

- Update monitoring thresholds

- Add request validation middleware

- Refactor event transformation pipeline

- Add data quality checks

- Improve error message formatting

- Optimize DynamoDB batch write operations

- Add data quality checks

- Update dependency versions

- Improve error message formatting

- Add retry logic for transient failures

- Update monitoring thresholds

- Add retry logic for transient failures

- Add data quality checks

- Update dependency versions

- Update dependency versions

- Update Lambda runtime configuration

- Improve error message formatting

- Add request validation middleware

- Update monitoring thresholds

- Refactor event transformation pipeline

- Add request validation middleware

- Add request validation middleware

- Add data quality checks

- Optimize DynamoDB batch write operations

- Refactor event transformation pipeline

- Refactor event transformation pipeline

- Optimize DynamoDB batch write operations

- Update dependency versions

- Add data quality checks

- Improve error message formatting

- Improve API response caching

- Refactor event transformation pipeline

- Update Lambda runtime configuration

- Update Lambda runtime configuration

- Add data quality checks

- Improve API response caching

- Optimize DynamoDB batch write operations

- Refactor event transformation pipeline

- Add data quality checks

- Update Lambda runtime configuration

- Add request validation middleware

- Add request validation middleware

- Add retry logic for transient failures

- Improve error message formatting

- Improve API response caching

- Update monitoring thresholds

- Add request validation middleware

- Update dependency versions

- Refactor event transformation pipeline

- Add data quality checks

- Optimize DynamoDB batch write operations

- Update dependency versions
