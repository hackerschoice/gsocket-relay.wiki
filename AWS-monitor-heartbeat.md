### How to monitor the healthiness of the GSRN - The AWS way (?)

Objective: Continuously use ```gs-netcat``` inside a docker-instance to test all GSRN servers. On failure notify the admin. This is a full functional test. For non-functional test and for general system metrics (like CPY or Memory usage) we use [NetData](https://www.netdata.cloud/).

* Use AWS Elastic Container Registry (ECR) to store the container image
* Use AWS Fargate to run the container image
* Use AWS Cloudewatch to trigger an email notification if GSRN goes bad
* Use AWS EventBridge
Use AWS Fargate to run the docker instance, AWS Cloudwatch and AWS ECS