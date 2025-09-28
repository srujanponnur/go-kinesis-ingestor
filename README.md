# go-kinesis-ingestor
A high-throughput streaming ingester written in Go that consumes records from Amazon Kinesis, batches and writes them into DynamoDB with idempotency guarantees, and applies backpressure using dynamic worker pools. Includes built-in metrics, retry with exponential backoff, and SNS alerts for failure conditions.
