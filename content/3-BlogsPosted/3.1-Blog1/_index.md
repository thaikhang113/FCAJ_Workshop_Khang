---
title: "Blog 1"
date: 2026-11-28
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# HANDLING FLASH SALES ON AWS: WHY SCALING AWS LAMBDA CAN CRASH YOUR DATABASE, AND HOW TO QUEUE REQUESTS WITH SQS FIFO + STEP FUNCTIONS

> **Author:** Do Anh Kiet  
> **Published Date:** 11/28/2026  
> **Original Post on AWS Study Group:** [View on Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2352575125507446/)

Recently, I built a small project simulating an event ticketing and flash-sale voucher system on AWS. When testing solo or with a few dozen users, everything ran smoothly. However, the moment I simulated several hundred users clicking **"Book Ticket"** simultaneously, an ironic failure occurred: **AWS Lambda kept scaling effortlessly, while the backend database (Amazon RDS PostgreSQL) crashed with `Too many connections`.**

After digging deeper into how AWS serverless services interact under peak load, I redesigned the entire request pipeline. Below is a practical breakdown to help students and engineers building serverless systems avoid the same pitfalls.

---

### 1. Why Did the Initial Architecture Fail?

My initial design followed the most common serverless pattern:

`Users -> API Gateway -> AWS Lambda -> RDS PostgreSQL`

Think of this setup like a milk tea shop launching a noon flash sale:
* **AWS Lambda** acts like an army of order-takers that automatically clones itself whenever more customers walk in.
* **RDS PostgreSQL (`db.t4g.micro`)** is like a single barista behind the counter who can only handle around 80–100 concurrent connections at once.

When 500 users rush in simultaneously, **three disasters** strike immediately:

* **Issue 1 — Connection Storm:** Lambda instantly spawns hundreds of concurrent executions, each opening a database connection to RDS. The database exhausts its connection limit, freezes up, and users receive `500 Internal Server Error`.
* **Issue 2 — Overselling (Race Condition):** Suppose only 1 ticket remains. Two concurrent Lambda invocations query the inventory (`SELECT`), both read `1`, and both proceed to confirm orders (`UPDATE`). The system sells 2 tickets when only 1 existed, causing negative inventory.
* **Issue 3 — Partial Transaction Failures:** Booking involves 3 steps: **(1) Reserve ticket -> (2) Create order in RDS -> (3) Process payment**. If steps 1 and 2 succeed but step 3 fails due to a network issue or insufficient funds, a simple `try/catch` inside Lambda is unreliable—if the Lambda function times out mid-execution, the reserved ticket is left hanging forever.

---

### 2. Redesigning on AWS: Turning Chaos into an Orderly Queue

Instead of letting thousands of requests hit the database directly, I decoupled the architecture into a controlled queue-based workflow:

`Users -> API Gateway (Direct Integration) -> SQS FIFO -> Lambda Worker (MaxConcurrency = 10) -> Step Functions (DynamoDB -> RDS -> Payment)`

![Serverless Flash Sale Architecture on AWS with SQS FIFO and Step Functions](/images/3-BlogsPosted/blog1-flashsale-architecture.jpg)

Each service solves one specific bottleneck:

#### Step 1: Buffer Traffic with Amazon SQS + Cap Lambda at 10 Workers (More Cost-Effective than RDS Proxy)
* While **Amazon RDS Proxy** can pool database connections, it incurs fixed hourly charges—which can be expensive for a 24/7 student project.
* A far more cost-effective approach is placing **Amazon SQS** in front of the database using **API Gateway Direct Integration** (no intermediate Lambda needed). When a user clicks "Book Ticket," API Gateway enqueues the message and immediately returns `202 Accepted`.
* On the SQS-to-Lambda event source mapping, I configured `MaximumConcurrency = 10`. Even if 10,000 users click at once, at most 10 Lambda workers talk to RDS simultaneously, completely eliminating connection storms.

#### Step 2: Prevent Duplicate Clicks with SQS FIFO & Eliminate Overselling with DynamoDB
* Users often click "Buy Now" repeatedly when a page lags. Using **SQS FIFO** with `MessageDeduplicationId = user_id + "_" + event_id` automatically drops duplicate requests within a 5-minute deduplication window.
* **Throughput Tip:** Avoid setting `MessageGroupId = event_id`, as that forces all 1,000 buyers for the same event into a single sequential lane (wasting your 10 concurrent Lambda workers). Instead, set **`MessageGroupId = user_id`** so requests from the same user remain strictly ordered while up to 10 different users are processed in parallel.
* To prevent overselling, I moved ticket inventory (`remaining_tickets`) to **Amazon DynamoDB** and replaced the read-then-write pattern with a single atomic conditional write: `UpdateItem` with `ConditionExpression: "remaining_tickets >= :qty"`. If stock reaches 0, subsequent requests are rejected atomically at the storage layer.

#### Step 3: Orchestrate Distributed Transactions with AWS Step Functions (Saga Pattern)
* For the 3-step booking flow—**(1) Reserve stock in DynamoDB -> (2) Write order to RDS -> (3) Process payment**—I used **AWS Step Functions (Standard Workflow)**. Standard Workflows guarantee *Exactly-once* execution (preventing double charges) and provide a clear visual execution history.
* Using the **Saga Pattern**, each state defines a `Catch` branch for automatic rollback: if Payment fails, Step Functions automatically cancels the RDS order, increments the ticket back in DynamoDB, and notifies the user via SNS. Every success and rollback path is clearly visualized in green/red on the AWS Console.

---

### 3. Three Practical Takeaways for Real Projects

1. **Never expose RDS directly to unbounded user traffic:** Lambda scales in seconds, whereas RDS has fixed connection limits. Always put an SQS queue or `MaximumConcurrency` limit in between as a pressure valve.
2. **Configure SQS `VisibilityTimeout` and a Dead-Letter Queue (DLQ):** If your Lambda timeout is 30 seconds, set SQS `VisibilityTimeout` to at least 6x that (`180 seconds`) per AWS best practices. Always attach a **DLQ** (e.g., after 3 retries) so a single poisoned message never blocks the queue.
3. **Design the Frontend for Asynchronous Processing:** Since requests are queued (`202 Accepted`), the UI should display a brief *"Processing your order..."* status and poll for the final result (or receive a WebSocket push notification) after 1–2 seconds—a small UX trade-off that keeps the backend rock-solid during peak flash sales.

---

### References

* [AWS Prescriptive Guidance - Implement the Serverless Saga Pattern by using AWS Step Functions](https://docs.aws.amazon.com/prescriptive-guidance/latest/patterns/implement-the-serverless-saga-pattern-by-using-aws-step-functions.html)
* [AWS Step Functions Developer Guide - Choosing workflow type (Standard vs. Express Workflows)](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-standard-vs-express.html)
* [AWS Compute Blog - Introducing maximum concurrency of AWS Lambda functions when using Amazon SQS as an event source](https://aws.amazon.com/blogs/compute/introducing-maximum-concurrency-of-aws-lambda-functions-when-using-amazon-sqs-as-an-event-source/)
* [AWS Compute Blog - Using Amazon RDS Proxy with AWS Lambda](https://aws.amazon.com/blogs/compute/using-amazon-rds-proxy-with-aws-lambda/)
* [Amazon DynamoDB Developer Guide - Working with items and attributes (Conditional Writes & Atomic Counters)](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/WorkingWithItems.html#WorkingWithItems.ConditionalUpdate)
* [AWS Serverless Land - Amazon API Gateway REST API to Amazon SQS (Direct Integration Pattern)](https://serverlessland.com/patterns/apigw-sqs-sam)
* [Amazon SQS Developer Guide - Configuring an Amazon SQS queue to trigger an AWS Lambda function (Visibility Timeout & DLQ)](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-configure-lambda-function-trigger.html)
