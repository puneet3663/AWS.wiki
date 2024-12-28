Create kinesis data stream "TelemetricsStream"

Create lambda function: produceKinesisEvents. Link is https://github.com/puneet3663/AWS/blob/main/kinesis_producer_lambda

Create lambda function: consumeKinesisEvents. Link is https://github.com/puneet3663/AWS/blob/main/kinesis_producer_lambda

In consumer lambda, Add trigger button.
From the dropdown, select Kinesis.
Enter the following details:
Kinesis stream: kinesis/TelemetricsStream
Batch size: 10

At kinesis firehose side, Create delivery stream

Source: Amazon Kinesis Data Streams
Destination: Amazon S3
Kinesis data stream: Use Browse to find your TelemetricsStream
S3 bucket: Use Browse to find your firehosedeliverybucket
Buffer interval: 60 seconds

_u_**AWS Managed Streaming for Apache Kafka + Python + Postgres**_
https://www.youtube.com/watch?v=VRbbNmt07pQ
