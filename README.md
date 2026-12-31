# aws-data-pipeline

Serverless data pipeline built on AWS for ingesting, processing, and analyzing event data at scale.

## Architecture

```
S3 (Raw Data) → Lambda (Processor) → DynamoDB / RDS → API Gateway → Lambda (API) → Client
                     ↓
              CloudWatch Logs
                     ↓
              SNS Notifications
```

### Components

| Service | Purpose |
|---------|---------|
| **S3** | Raw event data storage (JSON/CSV) |
| **Lambda** | Event processing & API handlers |
| **DynamoDB** | Real-time event store |
| **RDS (PostgreSQL)** | Analytics & reporting database |
| **API Gateway** | REST API for querying processed data |
| **CloudWatch** | Monitoring, alarms & logging |
| **SNS** | Alert notifications |
| **EventBridge** | Scheduled processing rules |

## Project Structure

```
├── infrastructure/        # Terraform IaC
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── modules/
├── lambda/
│   ├── data_processor/    # S3 event processor
│   │   ├── handler.py
│   │   └── utils.py
│   └── api/               # API Gateway handlers
│       └── handler.py
├── sql/
│   ├── migrations/        # Schema migrations
│   └── queries/           # Analytics queries
├── config/                # Environment configs
├── scripts/               # Deployment & utility scripts
├── tests/                 # Unit & integration tests
└── docs/                  # Architecture & decision records
```

## Getting Started

### Prerequisites

- AWS CLI v2 configured with appropriate credentials
- Terraform >= 1.5
- Python 3.11+
- Docker (for local testing with LocalStack)

### Setup

```bash
# Clone and install dependencies
git clone https://github.com/gustipardo/aws-data-pipeline.git
cd aws-data-pipeline
pip install -r requirements.txt

# Initialize Terraform
cd infrastructure
terraform init
terraform plan -var-file="../config/dev.tfvars"

# Deploy to dev
terraform apply -var-file="../config/dev.tfvars"
```

### Running Tests

```bash
pytest tests/ -v --cov=lambda
```

## Environments

| Environment | Account | Region |
|------------|---------|--------|
| Development | `dev-123456` | us-east-1 |
| Staging | `stg-789012` | us-east-1 |
| Production | `prod-345678` | us-east-1, eu-west-1 |

## Data Flow

1. Raw event data lands in S3 (`s3://pipeline-raw-events/`)
2. S3 event triggers `data_processor` Lambda
3. Lambda validates, transforms, and enriches the data
4. Processed records are written to DynamoDB (real-time) and batched to RDS (analytics)
5. CloudWatch alarms monitor error rates and latency
6. API Gateway exposes query endpoints for downstream consumers

## Configuration

Environment-specific configuration is managed through `config/` directory.
See [docs/configuration.md](docs/configuration.md) for details.

## Contributing

1. Create a feature branch from `main`
2. Follow conventional commit messages
3. Ensure all tests pass
4. Submit a pull request

## License

MIT

<!-- Updated: 2026-03-02 -->

<!-- Updated: 2026-03-04 -->

<!-- Updated: 2026-03-05 -->

<!-- Updated: 2026-03-10 -->

<!-- Updated: 2026-03-12 -->

<!-- Updated: 2026-03-12 -->

<!-- Updated: 2026-03-13 -->

<!-- Updated: 2026-03-13 -->

<!-- Updated: 2026-03-14 -->

<!-- Updated: 2026-03-16 -->

<!-- Updated: 2026-03-17 -->

<!-- Updated: 2026-03-18 -->

<!-- Updated: 2026-03-20 -->

<!-- Updated: 2026-03-23 -->

<!-- Updated: 2026-03-26 -->

<!-- Updated: 2026-04-03 -->

<!-- Updated: 2026-04-04 -->

<!-- Updated: 2026-04-06 -->

<!-- Updated: 2026-04-09 -->

<!-- Updated: 2026-04-13 -->

<!-- Updated: 2026-04-14 -->

<!-- Updated: 2026-04-14 -->

<!-- Updated: 2026-04-14 -->

<!-- Updated: 2026-04-16 -->

<!-- Updated: 2026-04-17 -->

<!-- Updated: 2026-04-17 -->

<!-- Updated: 2026-04-18 -->

<!-- Updated: 2026-04-20 -->

<!-- Updated: 2026-04-27 -->

<!-- Updated: 2026-04-27 -->

<!-- Updated: 2026-04-28 -->

<!-- Updated: 2026-04-30 -->

<!-- Updated: 2026-05-01 -->

<!-- Updated: 2026-05-04 -->

<!-- Updated: 2026-05-05 -->

<!-- Updated: 2026-05-06 -->

<!-- Updated: 2026-05-12 -->

<!-- Updated: 2026-05-13 -->

<!-- Updated: 2026-05-13 -->

<!-- Updated: 2026-05-15 -->

<!-- Updated: 2026-05-18 -->

<!-- Updated: 2026-05-20 -->

<!-- Updated: 2026-05-20 -->

<!-- Updated: 2026-05-22 -->

<!-- Updated: 2026-05-26 -->

<!-- Updated: 2026-05-28 -->

<!-- Updated: 2026-05-29 -->

<!-- Updated: 2026-06-01 -->

<!-- Updated: 2026-06-03 -->

<!-- Updated: 2026-06-04 -->

<!-- Updated: 2026-06-08 -->

<!-- Updated: 2026-06-10 -->

<!-- Updated: 2026-06-11 -->

<!-- Updated: 2026-06-17 -->

<!-- Updated: 2026-06-19 -->

<!-- Updated: 2026-06-19 -->

<!-- Updated: 2026-06-19 -->

<!-- Updated: 2026-06-20 -->

<!-- Updated: 2026-06-20 -->

<!-- Updated: 2026-06-23 -->

<!-- Updated: 2026-06-23 -->

<!-- Updated: 2026-06-23 -->

<!-- Updated: 2026-06-28 -->

<!-- Updated: 2026-06-29 -->

<!-- Updated: 2026-07-06 -->

<!-- Updated: 2026-07-07 -->

<!-- Updated: 2026-07-07 -->

<!-- Updated: 2026-07-08 -->

<!-- Updated: 2026-07-08 -->

<!-- Updated: 2026-07-08 -->

<!-- Updated: 2026-07-12 -->

<!-- Updated: 2026-07-13 -->

<!-- Updated: 2026-07-13 -->

<!-- Updated: 2026-07-14 -->

<!-- Updated: 2026-07-20 -->

<!-- Updated: 2026-07-21 -->

<!-- Updated: 2026-07-21 -->

<!-- Updated: 2026-07-22 -->

<!-- Updated: 2026-07-22 -->

<!-- Updated: 2026-07-23 -->

<!-- Updated: 2026-07-23 -->

<!-- Updated: 2026-07-27 -->

<!-- Updated: 2026-07-27 -->

<!-- Updated: 2026-07-28 -->

<!-- Updated: 2026-07-31 -->

<!-- Updated: 2026-08-03 -->

<!-- Updated: 2026-08-04 -->

<!-- Updated: 2026-08-04 -->

<!-- Updated: 2026-08-08 -->

<!-- Updated: 2026-08-11 -->

<!-- Updated: 2026-08-12 -->

<!-- Updated: 2026-08-13 -->

<!-- Updated: 2026-08-14 -->

<!-- Updated: 2026-08-15 -->

<!-- Updated: 2026-08-15 -->

<!-- Updated: 2026-08-18 -->

<!-- Updated: 2026-08-18 -->

<!-- Updated: 2026-08-18 -->

<!-- Updated: 2026-08-20 -->

<!-- Updated: 2026-08-23 -->

<!-- Updated: 2026-08-24 -->

<!-- Updated: 2026-08-28 -->

<!-- Updated: 2026-08-28 -->

<!-- Updated: 2026-08-28 -->

<!-- Updated: 2026-08-29 -->

<!-- Updated: 2026-08-31 -->

<!-- Updated: 2026-09-01 -->

<!-- Updated: 2026-09-02 -->

<!-- Updated: 2026-09-03 -->

<!-- Updated: 2026-09-04 -->

<!-- Updated: 2026-09-04 -->

<!-- Updated: 2026-09-05 -->

<!-- Updated: 2026-09-05 -->

<!-- Updated: 2026-09-07 -->

<!-- Updated: 2026-09-08 -->

<!-- Updated: 2026-09-08 -->

<!-- Updated: 2026-09-11 -->

<!-- Updated: 2026-09-11 -->

<!-- Updated: 2026-09-11 -->

<!-- Updated: 2026-09-13 -->

<!-- Updated: 2026-09-15 -->

<!-- Updated: 2026-09-15 -->

<!-- Updated: 2026-09-15 -->

<!-- Updated: 2026-09-16 -->

<!-- Updated: 2026-09-16 -->

<!-- Updated: 2026-09-16 -->

<!-- Updated: 2026-09-17 -->

<!-- Updated: 2026-09-18 -->

<!-- Updated: 2026-09-21 -->

<!-- Updated: 2026-09-22 -->

<!-- Updated: 2026-09-22 -->

<!-- Updated: 2026-09-22 -->

<!-- Updated: 2026-09-24 -->

<!-- Updated: 2026-09-25 -->

<!-- Updated: 2026-09-28 -->

<!-- Updated: 2026-09-29 -->

<!-- Updated: 2026-09-29 -->

<!-- Updated: 2026-10-01 -->

<!-- Updated: 2026-10-01 -->

<!-- Updated: 2026-10-01 -->

<!-- Updated: 2026-10-04 -->

<!-- Updated: 2026-10-04 -->

<!-- Updated: 2026-10-04 -->

<!-- Updated: 2026-10-06 -->

<!-- Updated: 2026-10-09 -->

<!-- Updated: 2026-10-10 -->

<!-- Updated: 2026-10-10 -->

<!-- Updated: 2026-10-11 -->

<!-- Updated: 2026-10-12 -->

<!-- Updated: 2026-10-14 -->

<!-- Updated: 2026-10-14 -->

<!-- Updated: 2026-10-14 -->

<!-- Updated: 2026-10-15 -->

<!-- Updated: 2026-10-17 -->

<!-- Updated: 2026-10-18 -->

<!-- Updated: 2026-10-20 -->

<!-- Updated: 2026-10-26 -->

<!-- Updated: 2026-10-27 -->

<!-- Updated: 2026-10-27 -->

<!-- Updated: 2026-11-02 -->

<!-- Updated: 2026-11-03 -->

<!-- Updated: 2026-11-03 -->

<!-- Updated: 2026-11-04 -->

<!-- Updated: 2026-11-05 -->

<!-- Updated: 2026-11-06 -->

<!-- Updated: 2026-11-06 -->

<!-- Updated: 2026-11-11 -->

<!-- Updated: 2026-11-13 -->

<!-- Updated: 2026-11-16 -->

<!-- Updated: 2026-11-18 -->

<!-- Updated: 2026-11-22 -->

<!-- Updated: 2026-11-24 -->

<!-- Updated: 2026-11-24 -->

<!-- Updated: 2026-11-25 -->

<!-- Updated: 2026-11-25 -->

<!-- Updated: 2026-11-29 -->

<!-- Updated: 2026-12-02 -->

<!-- Updated: 2026-12-04 -->

<!-- Updated: 2026-12-05 -->

<!-- Updated: 2026-12-05 -->

<!-- Updated: 2026-12-09 -->

<!-- Updated: 2026-12-10 -->

<!-- Updated: 2026-12-11 -->

<!-- Updated: 2026-12-14 -->

<!-- Updated: 2026-12-17 -->

<!-- Updated: 2026-12-20 -->

<!-- Updated: 2026-12-22 -->

<!-- Updated: 2026-12-22 -->

<!-- Updated: 2026-12-22 -->

<!-- Updated: 2026-12-23 -->

<!-- Updated: 2026-12-25 -->

<!-- Updated: 2026-12-29 -->

<!-- Updated: 2026-12-31 -->
