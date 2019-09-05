## Welcome to the Data Pipeline Overview!

Overview Map:

![pipeline map](https://docs.google.com/drawings/d/e/2PACX-1vTzjv7y33BDka79fU71Yi7vaFMQq77bDGJbanNuobNUd1e9_sgOtvIhwZMTrzXj-Vulpg6Td0oWgCyE/pub?w=1867&h=533)

Here we go over the entire pipeline, from trackers on the client side to storage systems deep in AWS, as well as provide a number of instructional sections on deployment and day to day management.

This section is meant to be roadmap of sorts. It shows the other pages subdivided in order of the traversal of data from the application to the database. Also note, we actually have 2 pipelines setup: a dev pipeline line on region us-east-1 and a prod pipeline on region us-west-2. Both follow the same structure so for the purposes of this wiki we will ignore dev and just focus on prod.

1. [Tracker](1-Tracker)
2. [Elastic Load Balancer](2-Elastic-Load-Balancer)
3. [Collection Service](3-Collection-Service)
4. [Kinesis Streams](4-Kinesis-Streams)
5. [Enricher Service](5-Enricher-Service)
6. [S3 Loader Service](6-S3-Loader-Service)
7. [Dataflow Runner](7-Dataflow-Runner)
8. [Redshift DB](8-Redshift-Database)
9. [Snowplow Event Recovery](9-Snowplow-Event-Recovery)
10. [Deduplication](10-Deduplication)
11. [Elastic Search on Bad Data](11-Elastic-Search-on-Bad-Data)

Maintenance Pages:

[Deployment](Deployment)

[Python Test Suite](Python-Test-Suite)

[Stress Testing with Avalanche](Stress-Testing-with-Avalanche)