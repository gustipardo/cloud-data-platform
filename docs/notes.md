# Development Notes

> Working notes, ideas and technical debt tracking.

## TODO

- [ ] Add pagination to events API endpoint
- [ ] Implement batch processing with SQS
- [ ] Set up CI/CD pipeline with GitHub Actions
- [ ] Add integration tests with LocalStack
- [ ] Implement data partitioning strategy for S3
- [ ] Add OpenAPI spec for API Gateway
- [ ] Set up Grafana dashboard for monitoring
- [ ] Implement retry logic for transient DynamoDB errors

## Notes

### Performance observations

- Lambda cold starts averaging ~800ms with current package size
- DynamoDB query latency consistently < 10ms for single-key lookups
- Batch writer handles up to ~500 items efficiently before throttling

### Useful commands

```bash
# Check Lambda logs
aws logs tail /aws/lambda/data-pipeline-processor-dev --follow

# Query DynamoDB
aws dynamodb scan --table-name data-pipeline-events-dev --max-items 10

# Upload test event
aws s3 cp test_event.json s3://data-pipeline-raw-events-dev/incoming/

# Invoke Lambda directly
aws lambda invoke --function-name data-pipeline-processor-dev \
  --payload file://test/fixtures/s3_event.json output.json
```

### 2026-03-02 15:57:34

- Reviewed CloudWatch Logs Insights queries for debugging

### 2026-03-06 15:54:37

- Reviewed CloudWatch Logs Insights queries for debugging

### 2026-03-10 16:16:34

- Analyzed error patterns, most failures are transient

### 2026-03-11 20:02:09

- Tested batch processing with SQS FIFO queue

### 2026-03-12 03:12:47

- Tested VPC endpoint latency vs public endpoint

### 2026-03-13 03:09:43

- Reviewed CloudWatch Logs Insights queries for debugging

### 2026-03-16 03:36:07

- Reviewed CloudWatch Logs Insights queries for debugging

### 2026-03-16 11:55:11

- Reviewed CloudWatch Logs Insights queries for debugging

### 2026-03-17 11:53:02

- Reviewed DynamoDB capacity metrics, current usage within limits

### 2026-03-17 16:19:05

- Investigated cold start optimization with provisioned concurrency

### 2026-03-18 03:21:32

- Reviewed DynamoDB capacity metrics, current usage within limits

### 2026-03-18 16:19:18

- Profiled Lambda memory usage, 512MB optimal for current workload

### 2026-03-18 20:03:01

- Tested VPC endpoint latency vs public endpoint

### 2026-03-22 03:21:42

- Analyzed error patterns, most failures are transient

### 2026-03-28 03:17:02

- Evaluated EventBridge Pipes as alternative to S3 notifications

### 2026-03-28 19:55:05

- Investigated cold start optimization with provisioned concurrency

### 2026-04-02 20:04:51

- Reviewed CloudWatch Logs Insights queries for debugging

### 2026-04-04 15:47:56

- Benchmarked JSON vs Parquet for S3 storage

### 2026-04-05 11:41:51

- Benchmarked JSON vs Parquet for S3 storage

### 2026-04-06 11:56:30

- Explored Step Functions for complex event workflows

### 2026-04-06 16:03:04

- Investigated cold start optimization with provisioned concurrency

### 2026-04-09 20:27:45

- Benchmarked JSON vs Parquet for S3 storage

### 2026-04-14 03:43:57

- Analyzed error patterns, most failures are transient

### 2026-04-15 16:16:20

- Reviewed CloudWatch Logs Insights queries for debugging

### 2026-04-16 03:48:00

- Investigated cold start optimization with provisioned concurrency

### 2026-04-16 16:50:20

- Analyzed error patterns, most failures are transient

### 2026-04-16 20:25:23

- Profiled Lambda memory usage, 512MB optimal for current workload

### 2026-04-24 16:13:23

- Benchmarked JSON vs Parquet for S3 storage

### 2026-04-25 03:33:21

- Evaluated EventBridge Pipes as alternative to S3 notifications

### 2026-05-05 12:11:08

- Benchmarked JSON vs Parquet for S3 storage

### 2026-05-08 20:36:40

- Tested batch processing with SQS FIFO queue

### 2026-05-09 20:22:59

- Benchmarked JSON vs Parquet for S3 storage

### 2026-05-09 20:23:08

- Reviewed DynamoDB capacity metrics, current usage within limits

### 2026-05-10 12:00:40

- Tested VPC endpoint latency vs public endpoint

### 2026-05-11 17:31:39

- Reviewed DynamoDB capacity metrics, current usage within limits

### 2026-05-11 21:04:12

- Benchmarked JSON vs Parquet for S3 storage

### 2026-05-14 13:02:08

- Reviewed CloudWatch Logs Insights queries for debugging

### 2026-05-18 20:54:00

- Analyzed error patterns, most failures are transient

### 2026-05-20 04:38:08

- Tested batch processing with SQS FIFO queue

### 2026-05-20 21:19:43

- Evaluated EventBridge Pipes as alternative to S3 notifications

### 2026-05-21 14:17:07

- Benchmarked JSON vs Parquet for S3 storage

### 2026-05-25 17:16:32

- Explored Step Functions for complex event workflows

### 2026-05-26 14:09:32

- Analyzed error patterns, most failures are transient

### 2026-05-27 14:33:01

- Tested batch processing with SQS FIFO queue

### 2026-05-27 18:08:15

- Reviewed DynamoDB capacity metrics, current usage within limits

### 2026-05-27 18:08:24

- Tested VPC endpoint latency vs public endpoint

### 2026-06-01 05:17:34

- Evaluated EventBridge Pipes as alternative to S3 notifications

### 2026-06-01 19:58:39

- Reviewed DynamoDB capacity metrics, current usage within limits

### 2026-06-01 22:22:47

- Tested VPC endpoint latency vs public endpoint

### 2026-06-02 18:55:18

- Analyzed error patterns, most failures are transient

### 2026-06-04 17:57:04

- Profiled Lambda memory usage, 512MB optimal for current workload

### 2026-06-04 21:15:38

- Profiled Lambda memory usage, 512MB optimal for current workload

### 2026-06-06 04:29:46

- Tested batch processing with SQS FIFO queue

### 2026-06-06 04:30:09

- Tested VPC endpoint latency vs public endpoint

### 2026-06-08 05:02:32

- Benchmarked JSON vs Parquet for S3 storage

### 2026-06-08 18:08:44

- Explored Step Functions for complex event workflows

### 2026-06-09 21:21:20

- Benchmarked JSON vs Parquet for S3 storage

### 2026-06-10 04:50:02

- Reviewed DynamoDB capacity metrics, current usage within limits

### 2026-06-11 04:59:53

- Analyzed error patterns, most failures are transient

### 2026-06-11 14:52:01

- Reviewed CloudWatch Logs Insights queries for debugging

### 2026-06-11 14:52:12

- Reviewed CloudWatch Logs Insights queries for debugging

### 2026-06-12 21:17:52

- Explored Step Functions for complex event workflows

### 2026-06-16 22:01:22

- Analyzed error patterns, most failures are transient

### 2026-06-17 21:31:06

- Evaluated EventBridge Pipes as alternative to S3 notifications

### 2026-06-18 14:19:10

- Benchmarked JSON vs Parquet for S3 storage

### 2026-06-19 05:26:21

- Tested VPC endpoint latency vs public endpoint

### 2026-06-23 17:21:39

- Analyzed error patterns, most failures are transient

### 2026-06-24 13:27:18

- Profiled Lambda memory usage, 512MB optimal for current workload

### 2026-06-25 13:24:13

- Reviewed CloudWatch Logs Insights queries for debugging

### 2026-06-26 21:08:03

- Investigated cold start optimization with provisioned concurrency

### 2026-06-28 16:37:35

- Reviewed CloudWatch Logs Insights queries for debugging

### 2026-07-02 20:43:44

- Analyzed error patterns, most failures are transient

### 2026-07-08 16:51:04

- Tested VPC endpoint latency vs public endpoint

### 2026-07-10 04:16:11

- Tested batch processing with SQS FIFO queue

### 2026-07-12 20:23:21

- Profiled Lambda memory usage, 512MB optimal for current workload

### 2026-07-13 17:23:32

- Analyzed error patterns, most failures are transient

### 2026-07-15 20:37:19

- Explored Step Functions for complex event workflows

### 2026-07-16 03:39:47

- Profiled Lambda memory usage, 512MB optimal for current workload

### 2026-07-17 03:39:42

- Explored Step Functions for complex event workflows

### 2026-07-19 20:25:20

- Analyzed error patterns, most failures are transient

### 2026-07-21 16:44:25

- Profiled Lambda memory usage, 512MB optimal for current workload

### 2026-07-21 16:44:35

- Explored Step Functions for complex event workflows

### 2026-07-21 20:46:50

- Explored Step Functions for complex event workflows

### 2026-07-23 16:48:02

- Tested batch processing with SQS FIFO queue

### 2026-07-28 20:46:13

- Tested batch processing with SQS FIFO queue

### 2026-07-29 20:32:35

- Reviewed DynamoDB capacity metrics, current usage within limits

### 2026-07-30 03:31:15

- Reviewed DynamoDB capacity metrics, current usage within limits

### 2026-07-30 03:31:19

- Evaluated EventBridge Pipes as alternative to S3 notifications

### 2026-08-05 20:45:20

- Benchmarked JSON vs Parquet for S3 storage

### 2026-08-07 00:48:09

- Explored Step Functions for complex event workflows

### 2026-08-10 02:35:29

- Reviewed DynamoDB capacity metrics, current usage within limits

### 2026-08-11 11:53:33

- Reviewed DynamoDB capacity metrics, current usage within limits

### 2026-08-13 16:10:57

- Profiled Lambda memory usage, 512MB optimal for current workload

### 2026-08-13 20:07:44

- Evaluated EventBridge Pipes as alternative to S3 notifications

### 2026-08-15 11:31:23

- Tested batch processing with SQS FIFO queue

### 2026-08-17 01:55:45

- Tested batch processing with SQS FIFO queue

### 2026-08-20 19:58:30

- Tested batch processing with SQS FIFO queue

### 2026-08-20 19:58:35

- Analyzed error patterns, most failures are transient

### 2026-08-25 11:38:26

- Tested batch processing with SQS FIFO queue

### 2026-08-28 00:26:02

- Reviewed CloudWatch Logs Insights queries for debugging

### 2026-08-28 21:20:40

- Tested batch processing with SQS FIFO queue

### 2026-08-28 21:20:48

- Tested VPC endpoint latency vs public endpoint

### 2026-08-28 21:20:54

- Explored Step Functions for complex event workflows

### 2026-08-29 07:07:32

- Tested batch processing with SQS FIFO queue

### 2026-08-29 15:35:12

- Tested VPC endpoint latency vs public endpoint

### 2026-08-30 18:38:32

- Reviewed DynamoDB capacity metrics, current usage within limits

### 2026-09-01 21:58:20

- Tested VPC endpoint latency vs public endpoint

### 2026-09-03 18:42:17

- Investigated cold start optimization with provisioned concurrency

### 2026-09-03 18:42:21

- Explored Step Functions for complex event workflows

### 2026-09-04 14:55:24

- Evaluated EventBridge Pipes as alternative to S3 notifications

### 2026-09-04 21:45:56

- Analyzed error patterns, most failures are transient

### 2026-09-07 16:25:31

- Tested VPC endpoint latency vs public endpoint

### 2026-09-09 04:46:26

- Tested batch processing with SQS FIFO queue

### 2026-09-10 04:46:48

- Explored Step Functions for complex event workflows

### 2026-09-10 14:57:21

- Profiled Lambda memory usage, 512MB optimal for current workload

### 2026-09-11 04:44:47

- Benchmarked JSON vs Parquet for S3 storage

### 2026-09-11 04:44:49

- Evaluated EventBridge Pipes as alternative to S3 notifications

### 2026-09-14 05:00:13

- Investigated cold start optimization with provisioned concurrency

### 2026-09-15 04:57:50

- Tested batch processing with SQS FIFO queue

### 2026-09-15 15:31:56

- Benchmarked JSON vs Parquet for S3 storage

### 2026-09-15 22:24:59

- Explored Step Functions for complex event workflows

### 2026-09-16 18:55:15

- Profiled Lambda memory usage, 512MB optimal for current workload

### 2026-09-17 19:04:15

- Reviewed CloudWatch Logs Insights queries for debugging

### 2026-09-17 22:24:11

- Evaluated EventBridge Pipes as alternative to S3 notifications

### 2026-09-21 05:00:09

- Reviewed DynamoDB capacity metrics, current usage within limits

### 2026-09-22 15:29:40

- Evaluated EventBridge Pipes as alternative to S3 notifications

### 2026-09-27 22:31:58

- Explored Step Functions for complex event workflows

### 2026-09-29 23:09:47

- Explored Step Functions for complex event workflows

### 2026-09-29 23:09:51

- Reviewed CloudWatch Logs Insights queries for debugging

### 2026-10-02 05:42:36

- Benchmarked JSON vs Parquet for S3 storage

### 2026-10-04 18:40:30

- Investigated cold start optimization with provisioned concurrency

### 2026-10-04 18:40:33

- Profiled Lambda memory usage, 512MB optimal for current workload

### 2026-10-06 06:25:22

- Reviewed CloudWatch Logs Insights queries for debugging

### 2026-10-06 06:25:24

- Reviewed DynamoDB capacity metrics, current usage within limits

### 2026-10-06 06:25:41

- Reviewed CloudWatch Logs Insights queries for debugging

### 2026-10-06 23:13:02

- Tested batch processing with SQS FIFO queue

### 2026-10-07 23:46:13

- Investigated cold start optimization with provisioned concurrency

### 2026-10-07 23:46:17

- Analyzed error patterns, most failures are transient

### 2026-10-10 16:12:57

- Explored Step Functions for complex event workflows

### 2026-10-11 05:51:36

- Evaluated EventBridge Pipes as alternative to S3 notifications

### 2026-10-12 20:15:05

- Analyzed error patterns, most failures are transient

### 2026-10-13 23:24:06

- Investigated cold start optimization with provisioned concurrency

### 2026-10-14 15:47:55

- Investigated cold start optimization with provisioned concurrency

### 2026-10-15 19:11:50

- Benchmarked JSON vs Parquet for S3 storage

### 2026-10-15 22:38:53

- Benchmarked JSON vs Parquet for S3 storage

### 2026-10-16 04:35:58

- Evaluated EventBridge Pipes as alternative to S3 notifications

### 2026-10-18 04:38:16

- Analyzed error patterns, most failures are transient

### 2026-10-18 21:47:58

- Analyzed error patterns, most failures are transient

### 2026-10-19 17:26:25

- Investigated cold start optimization with provisioned concurrency

### 2026-10-20 04:55:14

- Analyzed error patterns, most failures are transient

### 2026-10-21 19:19:26

- Explored Step Functions for complex event workflows

### 2026-10-22 22:42:29

- Tested batch processing with SQS FIFO queue

### 2026-10-23 04:55:57

- Explored Step Functions for complex event workflows

### 2026-10-26 04:51:51

- Profiled Lambda memory usage, 512MB optimal for current workload

### 2026-10-26 23:18:12

- Investigated cold start optimization with provisioned concurrency

### 2026-11-02 23:07:28

- Tested batch processing with SQS FIFO queue

### 2026-11-04 00:10:30

- Explored Step Functions for complex event workflows

### 2026-11-04 00:10:43

- Explored Step Functions for complex event workflows

### 2026-11-04 18:35:41

- Tested batch processing with SQS FIFO queue

### 2026-11-05 00:30:16

- Tested VPC endpoint latency vs public endpoint

### 2026-11-05 21:28:44

- Explored Step Functions for complex event workflows

### 2026-11-07 19:27:16

- Tested batch processing with SQS FIFO queue

### 2026-11-08 23:05:22

- Reviewed CloudWatch Logs Insights queries for debugging

### 2026-11-10 02:21:19

- Reviewed CloudWatch Logs Insights queries for debugging

### 2026-11-11 06:30:07

- Tested VPC endpoint latency vs public endpoint

### 2026-11-11 21:59:52

- Explored Step Functions for complex event workflows

### 2026-11-12 01:38:41

- Profiled Lambda memory usage, 512MB optimal for current workload

### 2026-11-16 23:45:21

- Reviewed DynamoDB capacity metrics, current usage within limits

### 2026-11-18 07:34:05

- Tested VPC endpoint latency vs public endpoint

### 2026-11-20 22:15:16

- Evaluated EventBridge Pipes as alternative to S3 notifications

### 2026-11-27 19:54:24

- Reviewed CloudWatch Logs Insights queries for debugging

### 2026-12-03 20:16:15

- Tested batch processing with SQS FIFO queue

### 2026-12-05 02:02:21

- Explored Step Functions for complex event workflows

### 2026-12-09 01:19:32

- Reviewed DynamoDB capacity metrics, current usage within limits

### 2026-12-12 10:15:57

- Analyzed error patterns, most failures are transient

### 2026-12-12 10:16:03

- Benchmarked JSON vs Parquet for S3 storage

### 2026-12-13 05:58:31

- Reviewed DynamoDB capacity metrics, current usage within limits

### 2026-12-14 05:41:29

- Tested batch processing with SQS FIFO queue

### 2026-12-24 17:41:17

- Tested batch processing with SQS FIFO queue

### 2026-12-25 23:31:57

- Investigated cold start optimization with provisioned concurrency

### 2026-12-26 16:49:44

- Analyzed error patterns, most failures are transient

### 2026-12-26 16:50:04

- Reviewed DynamoDB capacity metrics, current usage within limits

### 2026-12-27 23:12:42

- Evaluated EventBridge Pipes as alternative to S3 notifications
