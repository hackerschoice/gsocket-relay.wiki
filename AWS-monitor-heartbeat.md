### How to monitor the healthiness of the GSRN - The AWS way (?)

Objective: Continuously use ```gs-netcat``` to test all GSRN servers (within and outside of AWS). On failure notify the admin. This is a fully functional test. For non-functional tests and for general system metrics (like CPU and Memory usage) use [NetData](https://www.netdata.cloud/) instead.

The functional test ```heartbeat.sh``` is embedded within a docker image.

* Use AWS Elastic Container Registry (ECR) to store the container image
* Use AWS Fargate to run the container image
* Use AWS EventBridge to send notification if container image goes bad
* Use AWS Cloudewatch to send notification if GSRN goes bad
