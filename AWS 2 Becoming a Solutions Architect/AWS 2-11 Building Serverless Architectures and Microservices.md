![[Pasted image 20261204131444.png]]
A web application in a VPC follows a multi-tier architecture for scalability and availability. Traffic flows through an Application Load Balancer (ALB) to a web tier of EC2 instances across two AZs in an Auto Scaling group. The application tier, also behind an ALB, handles business logic with a similar high-availability setup. Both tiers require customer-managed security, updates, and monitoring via CloudWatch.
The data tier consists of an Amazon RDS Multi-AZ setup, with automatic failover to a standby instance. Since RDS is managed, AWS handles maintenance and security patches. This architecture ensures scalability, reliability, and separation of concerns across layers.
#### **AWS Serverless Services**
![[Pasted image 20261204131327.png]]

![[Pasted image 20261204131555.png]]
Amazon CloudFront distributes the static web front-end from an Amazon S3 bucket to the browser client. Authentication is handled by an Amazon Cognito user pool which provides a JSON web token (JWT) for authorization of API requests. API Gateway receives API requests and validates the JWT token with Amazon Cognito. If the token is valid the request is passed to an AWS Lambda function to run the application business logic. Then the Lambda function requests data from Amazon DynamoDB used as the data tier.
- **EventBridge vs SNS:** EventBridge is for routing events between AWS services using rules; SNS is for fan-out notifications to multiple subscribers.
---
#### **Microservices architecture**
Microservices architecture structures applications as independent, self-contained services that communicate via lightweight APIs.
Each service is **autonomous**, meaning it operates and scales independently without sharing code or implementation with other services.
Microservices are **specialized** and **stateless** 

Microservices also own their data stores, allowing them to maintain **ACID** compliance where necessary. If a service grows too complex, it can be split into multiple microservices.
![[Pasted image 20261204132814.png]]
#### **Microservice serverless patterns on AWS**
![[Pasted image 20261204133210.png]]
- **RESTful APIs** – Uses Amazon API Gateway with AWS Lambda for stateless service communication. REST aligns with Lambda’s stateless function model, with execution limited to 15 minutes.
- **Containers** – For long-running services, AWS Fargate runs containers behind an Application Load Balancer, integrated with API Gateway. If serverless isn’t required, Amazon ECS or EKS can be used.
- **Streaming** – AWS Lambda integrates with Amazon Kinesis for real-time event processing, scaling dynamically with the stream.
**Microservices ≠ full architecture.** Microservices live in the **app and data tiers**. They are not a standalone replacement for a three-tier architecture.

| **Operational tasks**                          | **Server in a VPC** | **Serverless** |
| ---------------------------------------------- | ------------------- | -------------- |
| Configure an instance                          | Yes                 | No             |
| Update operating system (OS)                   | Yes                 | No             |
| Install application platform                   | Yes                 | No             |
| Build and deploy apps                          | Yes                 | Yes            |
| Configure automatic scaling and load balancing | Yes                 | No             |
| Continuously secure and monitor instances      | Yes                 | No             |
| Monitor and maintain apps                      | Yes                 | Yes            |
The chart above compares the operational tasks in a virtual private cloud (VPC) server environment to those in a serverless environment. The serverless approach to development reduces overhead and lets you focus
#### **Lambda function location options**
![[Pasted image 20261204144109.png]]
**CloudFront Functions** (alternative to Lambda@Edge):
- Ultra-low latency but **no network access**.
- **Limited execution time and package size** compared to Lambda@Edge.
#### **Connecting a Lambda function to your VPC**
![[Pasted image 20261204145436.png]]
- **By Default**: Lambda runs in an **AWS-managed VPC**, **not** your account VPC.
- **VPC Access**: If Lambda needs **private VPC resources**, configure it to connect via **Hyperplane ENIs**.
- **VPC-to-VPC NAT (V2N)**: Enables **one-way** connectivity **from Lambda to your VPC**, but not the reverse.
- **No Internet Access by Default**: To allow outbound internet access, use a **NAT gateway** in a public subnet.

**Scaling Considerations**
- **EC2 Bottlenecks**: Use an **Auto Scaling group** behind an **Application Load Balancer (ALB)**.
- **Database Bottlenecks**:
    - Direct connections from Lambda to **Amazon RDS** can overwhelm the database.
    - Use **RDS Proxy** to manage connection pooling and **prevent saturation issues**.
#### **Identifying Lambda serverless scenarios**
![[Pasted image 20261204150001.png]]
**Synchronous Processing**
- Requestor expects an **immediate response**.
- Used in **web and mobile applications**.
- Examples:
    - API Gateway → Lambda → Process request (e.g., **add item to shopping cart**).
    - Mobile app clicks processed via **Lambda function URLs**.
Synchronous invocation means **Lambda waits for a response** before returning results.
![[Pasted image 20261204150118.png]]
**Asynchronous Processing**
With **asynchronous invocation**, **Lambda processes the event without waiting for a response.**
- **Event is handed off to Lambda**, which places it in a queue.
- **Lambda returns a success response** immediately (without execution details).
- A **separate process reads from the queue** and executes the function.
- Errors can be handled by **sending invocation records** to Amazon SQS, EventBridge, or other AWS services.
![[Pasted image 20261204150439.png]]
#### **Lambda event source mappings for queues and streams**
**Event source mappings** allow **Lambda to poll AWS services** like **DynamoDB Streams, Kinesis, SQS, and DocumentDB** to process events automatically.
![[Pasted image 20261204151419.png]]
**Example Use Case**:
**Order Processing**: If an order status changes to “Delivery in Progress” in a DynamoDB table, Lambda:
Sends a customer notification.
Initiates financial processing.
Ideal for real-time event processing with automatic polling!

---
#### **Python Lambda function example**
```python
import boto3
from PIL import Image
import io
import os

s3 = boto3.client('s3')

# Destination bucket set via Lambda environment variable
DEST_BUCKET = os.environ['DEST_BUCKET']

def lambda_handler(event, context):
# The source bucket name and object key are pulled from Records[0], which tells the function _what_ was uploaded and where.
    source_bucket = event['Records'][0]['s3']['bucket']['name']
    key = event['Records'][0]['s3']['object']['key']

    # Download the image from the source bucket
    response = s3.get_object(Bucket=source_bucket, Key=key)
    image = Image.open(io.BytesIO(response['Body'].read()))

    # Create a thumbnail
    image.thumbnail((100, 100))

    # Save the thumbnail to the destination bucket
    thumbnail_key = f"thumbnails/{key}"
    buffer = io.BytesIO()
    image.save(buffer, 'JPEG')
    buffer.seek(0)
    s3.put_object(
        Bucket=DEST_BUCKET,
        Key=thumbnail_key,
        Body=buffer,
        ContentType='image/jpeg'
    )

    return {'statusCode': 200, 'body': f'Thumbnail saved to {DEST_BUCKET}/{thumbnail_key}'}
```
This is a classic event-driven serverless pattern: an image lands in a source S3 bucket, and Lambda automatically generates a thumbnail and writes it to a separate destination bucket — no servers, no polling, just a response to an event.

---
#### **Lambda layers**
![[Pasted image 20261204153353.png]]
A **Lambda layer** is a `.zip` archive that packages shared code — libraries, custom runtimes, or config files — separately from your function code.
**With layers:** functions stay lean and reference shared layers instead.
A function can use up to **5 layers** at a time. The unzipped size of the function plus all its layers must stay under **250 MB**.
#### Provisioned Concurrency
When a Lambda function hasn't been invoked recently, the first request triggers an initialization phase (downloading code, starting the runtime). This adds latency often **hundreds of milliseconds** and is called a **cold start**. It's especially noticeable for VPC-connected functions or those with large packages.

**The solution: Provisioned Concurrency**
Provisioned Concurrency pre-warms a set number of execution environments so they are always ready to respond instantly.
**Cost reminder:** you are billed for provisioned environments whether or not they're executing. Only enable it when cold starts are measurably hurting users.
Cold starts are eliminated and latency is consistent not variable but u pay per hour not per invocation
**When to use it**
- Latency-sensitive APIs where response time directly affects user experience.
- Predictable traffic spikes (e.g., a flash sale at a known time).
- Functions integrated with real-time pipelines.
---
#### **Introduction to Container on AWS**
**When to Use Containers Instead of Lambda**
- **Long-running processes** (Lambda max: **15 mins**)
- **High memory requirements** (Lambda max: **10 GB**)
- **Custom runtimes** not supported by Lambda
- **Legacy applications** that can't be refactored into microservices
- **Cost efficiency** for workloads with **continuous execution & high memory usage**
![[Pasted image 20261204164852.png]]
**Container use cases**
- **Microservices** – Run independent services in isolated environments without conflicts.
- **Batch Processing (ETL Jobs)** – Efficient for long-running data transformation tasks that scale dynamically.
- **Machine Learning (ML) Workloads** – Used in **Amazon SageMaker** for training and deploying ML models.
- **Hybrid & Multi-Cloud Deployments** – Standardize apps across **AWS & on-premises** to simplify management.

**Creating and deploying Docker containers**
- **Create a Dockerfile**– Define environment and application setup.
- **Build the Container Image**– Use **docker build** to generate the image.
- **Test Locally**– Run the container on the local machine.
- **Push to a Container Repository**– Store the image in**Amazon ECR** or **Docker Hub**.
- **Deploy Using an Orchestration Service**– Use **Amazon ECS, EKS, or Fargate** for scalable deployments.
#### AWS container services
- **Amazon ECR** – Secure, scalable container registry with private/public repositories.
- **Amazon ECS** – AWS-native container orchestration, integrated with AWS tools.
- **Amazon EKS** – Kubernetes-based orchestration for hybrid (on-prem & cloud) deployments.
- **AWS Fargate** – Serverless compute for ECS/EKS, eliminating the need to manage EC2 instances.
- **EC2 for Containers** – Fully customizable container hosting by running orchestration tools manually.
- **Lambda for Containers** – Runs containerized workloads up to **10 GB memory**, but lacks orchestration.

**Choosing the Right Service**
- **ECS (with Fargate)** → Best for AWS-native, managed container orchestration.
- **EKS** → Ideal for Kubernetes users needing hybrid environments.
- **EC2-based Containers** → For full control and custom configurations.
- **Lambda** → Suitable for event-driven containerized workloads, but check cost vs. Fargate.
**Fargate = no EC2 to manage.** Any question about reducing operational overhead for containers — Fargate is always the answer.
## Amazon ECS
- Fully managed container orchestration platform.
- Developing, managing, and scaling containerized workloads.
- Uses Docker containers.
**Amazon ECS layers**
![[Pasted image 20261204165715.png|548]]
**Amazon ECS capacity**
- Amazon EC2 instances, Serverless (AWS Fargate), On-premises virtual machines (VM) or servers

ECS tasks are run on a cluster of EC2 instances managed by ECS (Fargate runs on EC2)
![[Pasted image 20261204202637.png|382]]
#### **ECS Core Concepts**
ECS has three layers: the **infrastructure** that runs your containers, the **workload** definitions that describe what to run, and the **service** layer that keeps everything running.

**Infrastructure**
- **Cluster** — A logical boundary grouping your compute resources (EC2 instances or Fargate tasks) across one or more AZs.
- **Container Instance** — An EC2 instance with the ECS Agent installed and registered to a cluster. Only relevant for the EC2 launch type.
- **ECS Agent** — Runs on each EC2 instance. It polls ECS for new tasks, manages their lifecycle, and reports instance health back to ECS.
- **Scheduler** — Decides which container instance runs each task, based on available resources and placement constraints.
**Workload**
- **Task** — One running copy of a Task Definition. Up to 10 containers can share the same task, running on the same network and storage.
- **Task Definition** — The blueprint for a task. It specifies:
    - Container image(s) and port mappings
    - CPU and memory allocation
    - Launch type (EC2 or Fargate)
    - Network mode (`awsvpc`, bridge, host, or none)
    - IAM task role and task execution role
![[Pasted image 20261204203033.png|560]]
**Service**
An **ECS Service** keeps a desired number of task copies running at all times. If a task fails, the service automatically replaces it. Services integrate with an ALB for load balancing, support auto scaling, and handle rolling deployments so you can update your app without downtime.

#### **How tasks and services work together?**

**Tasks**
- Execute a **Task Definition**, specifying container settings (image, CPU, memory, network, etc.).
- Suitable for **one-off jobs** (e.g., batch processing, data transformation).
- Run **independently** without scaling or high availability.
**Services**
- Ensure a specified number of **Task instances** are always running.
- Provide **high availability and auto-scaling** for long-running applications.
- Automatically replace failed Tasks to maintain system stability.
**When to Use Each?**
- **Standalone Tasks:** Use for short-lived, scheduled, or infrequent workloads (e.g., daily batch jobs).
- **Services:** Use for applications requiring continuous operation, fault tolerance, and scaling (e.g., web applications).
#### **Networking & awsvpc Mode**
**awsvpc Network Mode (default for Fargate)**
This is the most important ECS networking concept for the SAA exam. In `awsvpc` mode, each task gets its **own Elastic Network Interface (ENI)** with a private IP address just like an EC2 instance.
- Each task has its **own security group**, giving you fine-grained control at the task level.
- This is the **only supported network mode for Fargate**.
**Dynamic Port Mapping (EC2 launch type only)**
When multiple tasks of the same service run on one EC2 instance, each container gets a **random host port** assigned automatically. The ALB discovers these ports through ECS and routes traffic correctly. This lets you pack several tasks onto fewer EC2 instances without any manual port config.

#### **IAM Roles for ECS Tasks**
Each ECS task should have its **own IAM role** separate from the EC2 instance role.
**Why it matters:** If your task needs to call S3, write to DynamoDB, or read a secret, attach those permissions to the **task role** not the instance role. That way, only that specific task gets those permissions. This is the principle of **least privilege**.
**Two roles to know:**
- **Task Execution Role** Used by the ECS agent to pull the image from ECR and write logs to CloudWatch. AWS provides a managed policy for this (`AmazonECSTaskExecutionRolePolicy`).
- **Task Role** Used by your application code inside the container to call AWS services. You define this based on what your app needs.

**FireLens** Route logs to any destination (S3, OpenSearch, Datadog, Splunk). Powered by Fluent Bit. Use this when you need logs to go somewhere other than CloudWatch.
#### ECS Service Auto Scaling
ECS Services can automatically adjust the number of running tasks based on demand, using **Application Auto Scaling** and CloudWatch metrics.
**Three scaling policies:**
- **Target Tracking** _(most common)_ You set a target metric value (e.g., keep CPU at 60%). ECS adjusts task count automatically. Think of it like a thermostat.
- **Step Scaling** Add or remove a fixed number of tasks when a CloudWatch alarm fires. More manual but precise.
- **Scheduled Scaling** Scale at a specific time (e.g., add 10 tasks every weekday at 8 AM before peak traffic).
#### Putting It All Together
![[Pasted image 20261204220543.png]]
