The Collector Service spins up docker containers which scale up at 60% cpu load. In each container runs a collector (documentation [here](https://github.com/snowplow/snowplow/wiki/Scala-Stream-Collector)) which writes the data set from app tracks into a single kinesis stream.

You can find the service, along with all other services in the pipeline, within the main ECS cluster in the AWS Console.