The S3 Loader Service spins up docker containers which each run S3 Loaders (documentation [here](https://github.com/snowplow/snowplow/wiki/s3-loader)) which write enriched data in batches from the final kinesis stream into a S3 bucket.

You can find the service, along with all other services in the pipeline, within the main ECS cluster in the AWS Console.