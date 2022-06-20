# How to monitor the healthiness of the GSRN - The AWS way (?)

Objective: Continuously use ```gs-netcat``` to test all GSRN servers (within and outside of AWS). On failure notify the admin. This is a fully functional test. For non-functional tests and for general system metrics (like CPU and Memory usage) use [NetData](https://www.netdata.cloud/) instead.

The functional test ```heartbeat.sh``` is embedded within a docker image.

* Use AWS Elastic Container Registry (ECR) to store the container image
* Use AWS Fargate to run the container image
* Use AWS EventBridge to send notification if container image goes bad
* Use AWS Cloudewatch to send notification if GSRN goes bad

We use AWS region *us-east-2*.

## Create an ECR policy

Select ```IAM``` -> ```Policies```
1. Select ```Create Policy```.
1. Under Service select ```Elastic Container Registry```.
1. Select ```All Elastic Container Registry actions (ecr:*)```
1. Under ```Resources``` select ```Specific``` and ```Add ARN``` and for ```Repository name``` select ```Any```.
1. Click ```Next: Tags``` and ```Next: Review```.
1. Under Name specify ```ECR_FullAccess``` (or any other name you like).
1. Click ```Create policy```.

## Create an IAM User and assign policies

Create a new user under ```IAM``` -> ```Users```

1. Select ```Add users``` and name the new user ```fargate_user```.
1. Select ```Programmatic access``` and ```AWS Management Console Access```.
1. De-select ```User must create a new password at next sign-in```.
1. Click ```Next: Permissions```.

### Attach the policy

1. Select ```Attach existing policies directly``` and select ```AmazonECS_FullAccess``` and ```AmazonEC2ContainerRegistryPowerUser```.ECR_FullAccess```.
1. Click ```Next: Tags``` and then ```Next: Review``` and then ```Create user```.
1. Note down the ```Account ID```, ```Access key ID```, ```Secret access key``` and ```Password```.

## Deploying a Docker Container to ECS
Create the Docker image

```
docker build -t gsrn_hb .
```

### Create an ECR registry

Select ```Elastic Container Registry```.

1. Select ```Create repository``` and fill in the name of the repository as ```heartbeat``` and leave everything else default.
1. Note down the ```URI```.

### Upload the docker image into the ECR registry

TAG the docker image with the ```URI```.

```
docker tag gsrn_hb [your URI here]
```

and log in to AWS using the credentials from ```fargate_user```:
```
aws configure
```

Retrieve a AWS login password and upload the docker image to the ECR Registry:
```
aws ecr get-login-password --region us-east-2 | docker login --username AWS --password-stdin [account ID].dkr.ecr.us-east-2.amazonaws.com
```

and push ```gsrn_hb``` image
```
docker push [account ID].dkr.ecr.us-east-2.amazonaws.com/gsrn_heartbeat
```

## Create a Fargate Cluster

With your AWS user (not ```fargate_user```):

1. Go to ```Elastic Container Service (ECS)```.
1. Select ```Create Cluster``` and ```Networking only```.
1. Name the cluster ```fargate-gsrn-heartbeat``` and leave the rest as is.

### Create an ECS Task

1. Select ```Create new Task Definition``` and ```Fargate```.
1. Enter the name for task (```GSRN heartbeat```).
1. Select ```0.5``` for Task Memory and ```0.25``` vCPU for Task CPU.

Under Container definition select ```Add Container```.

1. We use ```GSRN-Heartbeat``` as Container name.
1. Enter the ARN of the docker image ```[fargate_user user id].dkr.ecr.us-east-2.amazonaws.com/gsrn_heartbeat```
1. Select ```Linux``` for Operationg system family.
1. Under Command enter ```gs1.thc.org gs2.thc.rog gs3.thc.org gs4.thc.org gs5.thc.org```.
1. Select ```Add``` and then ```Create```.

### Run the Task


Select the ```GSRNHeartbeat:1``` task and under Action select ```Run Task```.

1. Set Launch Type to ```FARGATE```
1. Select any Cluster VPC and any Subnets.
1. Select ```Run Task```

## Get Notifications

### Create an AWS SNS
Select ```Simple Notification Service``` and ```Create Topic```

1. Use ```Standard```
1. Set the Name to ```GSRN-Heartbeat```
1. Click ```Create topic``` at the bottom right.

Create a subscription

1. Set Protocol to ```Email```
1. Under Endpoint enter the email address. I use ```root@thc.org```.
1. Select ```Create Subscription``` at the bottom right.

### AWS EventBridge (optional).

This step is optional and only required to receive a notification if our Fargate Instance stops.

Select ```Amazon EventBridge``` and ```Create rule```.

1. Set any name. I use ```GSRN-Hearbeat-Event```.
1. Click ```Next```.

Under Event pattern select ```Custom patterns (JSON editor)``` and enter
```json
{
   "source":[
      "aws.ecs"
   ],
   "detail-type":[
      "ECS Task State Change"
   ],
   "detail":{
      "lastStatus":[
         "STOPPED"
      ],
      "stoppedReason":[
         "Essential container in task exited"
      ]
   }
}
```

Click ```Next```.

1. Select ```SNS topic``` under Select a target.
1. Select ```GSRN-Heartbeat```.
1. Select ```Next``` and ```Next``` again.
1. Select ```Create rule```.


## Notification on FAILURE


## Notification if OK stops

Go to ```Logs``` -> ```Log Group```

1. Select the log group ```/ecs/GSRN-heartbeat```
1. Click ```Action``` -> ```Create Metric Filter```
1. Under Filter Pattern enter ```OK_COUNT=```

## Notification if OK stops

The heartbeat docker instance submits 1 log entry every 60 seconds. Send a notification if this ever stops.

Go to ```Cloudwatch``` -> ```All Alarms`` -> ```Create alarm```.

1. Click on ```Select metric```.
1. Click on ```Logs``` -> ```Log Group Metrics``` and select ```/ecs/GSRN-Heartbeat IncomingLogEvents```
1. Click ```Select metric``` at the bottom right.

Leave everything as it is but under Conditions change Greate to ```Lower``` than ```1``` and click ```Next```.

Under Send a notification to...select the SNS ```GSRN-Heartbeat``` and click ```Next```.

Fill in the Alarm name (e.g. ```GSRN server failed```) and any description and click ```Next``` and ```Create alarm```.

TODO:
* How to allow task to have NAT access to Internet without assigning a public IP?

Helpful links:
* [https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/FilterAndPatternSyntax.html](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/FilterAndPatternSyntax.html)
* [https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs_cwet2.html](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs_cwet2.html)
* [https://towardsdatascience.com/deploying-a-docker-container-with-ecs-and-fargate-7b0cbc9cd608](https://towardsdatascience.com/deploying-a-docker-container-with-ecs-and-fargate-7b0cbc9cd608)



