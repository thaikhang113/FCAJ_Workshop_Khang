---
title: "Clean up"
date: 2026-11-30T00:00:00+07:00
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

#### Clean up resources

Congratulations on completing the **JD Match CV** workshop on AWS!  
In this workshop, you deployed a complete Serverless recruitment platform using **AWS Lambda + Function URL**, **Amazon DynamoDB (+ 2 GSIs & Streams)**, **private Amazon S3 buckets**, **Review Worker Lambda**, **Amazon SQS Failure Queue**, and **Amazon CloudWatch Logs & 3 Alarms** via **AWS SAM / CloudFormation**.

To avoid unwanted charges after finishing your lab testing, remove all lab resources in the following order:

#### Clean up steps

1. **Empty the S3 CV Bucket (`CvBucket`) before deleting the application stack:**
   - Open the **Amazon S3 → Buckets** console and select the lab CV bucket (`jd-match-cv-workshop-cvbucket-*`).
   - Click **Empty** and type `permanently delete` to remove all synthetic CV objects *(or run `aws s3 rm s3://<CvBucketName> --recursive`)*. This prevents a `BucketNotEmpty` error during CloudFormation stack deletion.

2. **Delete the two CloudFormation stacks in dependency order:**
   - Open the **AWS CloudFormation → Stacks** console.
   - Select the application stack **`jd-match-cv-workshop`**, click **Delete**, and wait until it reaches **`DELETE_COMPLETE`** *(CloudFormation automatically removes both Lambda functions, the Function URL, DynamoDB table, `CvBucket`, Event Source Mapping, SQS Failure Queue, IAM roles, and 3 CloudWatch Alarms)*.
   - Next, select the artifact stack **`jd-match-cv-workshop-artifacts`**, click **Delete**, and wait until it reaches **`DELETE_COMPLETE`**.

![CloudFormation showing both lab stacks at DELETE_COMPLETE](../../images/jd-match-cv/cleanup/01-cloudformation-deleted.png)

3. **Empty and delete the retained S3 Artifact Bucket (`DeletionPolicy: Retain`):**
   - Because `ArtifactBucket` in `infra/artifacts.yaml` sets `DeletionPolicy: Retain`, the bucket remains after stack deletion.
   - Open **Amazon S3 → Buckets**, select `jd-match-cv-workshop-artifacts-artifactbucket-*`, click **Empty** to clear the deployment artifacts, then click **Delete** and confirm deletion.
   - Verify no workshop buckets remain in S3.

![Amazon S3 showing 0 buckets remaining after emptying and deleting CvBucket and ArtifactBucket](../../images/jd-match-cv/cleanup/02-s3-buckets-empty.png)

4. **Final verification across AWS Console:**
   - Open **AWS Lambda → Functions** (as well as **DynamoDB → Tables**, **SQS → Queues**, and **CloudWatch → Alarms**) to confirm `jd-match-cv-workshop-api`, `jd-match-cv-workshop-review`, the `jd-match-cv-workshop` table, and all related resources have been completely removed.

![AWS Lambda confirming jd-match-cv-workshop-api and jd-match-cv-workshop-review are deleted](../../images/jd-match-cv/cleanup/03-lambda-functions-clean.png)

*(Note: All deletion steps and screenshots above were verified on the isolated `jd-match-cv-workshop` lab environment while keeping the team's live demo environment intact for review.)*
