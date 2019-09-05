Avalanche (repo [here](https://github.com/snowplow/avalanche)) is a snowplow resource for stress testing the pipeline. You should run it from a dedicated ec2 instance. The environment variables are left undefined because provisioning is dependent on what kinds of tests you want to run. However, here are some good defaults which test 800-1600 users (1 user = 1 request per second) for thirty minutes on prod:

```
export SP_COLLECTOR_URL=YOUR_PUBLIC_ENDPOINT
export SP_SIM_TIME=30
export SP_BASELINE_USERS=800
export SP_PEAK_USERS=800
```