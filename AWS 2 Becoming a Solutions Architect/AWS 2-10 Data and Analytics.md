# AWS DataSync
AWS DataSync is a **fully managed data transfer service** that automates moving large amounts of file and object data between on-premises storage and AWS, or between AWS storage services.
**What makes DataSync fast:** It uses a purpose-built network protocol (not standard NFS or SMB) that can transfer data up to **10x faster** than open-source tools. It also runs transfers in parallel across multiple threads.
**On-premises sources:**
- NFS file shares
- SMB file shares
- HDFS (Hadoop Distributed File System)
- Object storage (via S3-compatible API)
- AWS Snowcone (edge device)
**AWS destinations (and sources for AWS-to-AWS transfers):**
- Amazon S3 (any storage class, including Glacier)
- Amazon EFS (Elastic File System)
- Amazon FSx
![[Pasted image 20261115190156.png]]
DataSync vs Similar Services

|Scenario|Best Service|
|---|---|
|Move files from on-premises NFS/SMB to S3/EFS|**AWS DataSync**|
|Ongoing SFTP/FTPS access for external partners|**AWS Transfer Family**|
|Migrate a database (MySQL, Oracle, etc.)|**AWS Database Migration Service (DMS)**|
|Physical petabyte-scale transfer (no network)|**AWS Snowball / Snowmobile**|
|Ingest SaaS app data (Salesforce, Zendesk)|**Amazon AppFlow**|
|Real-time file sync across AWS Regions|**S3 Cross-Region Replication**|
**SAA-C03 Exam Tips:**

- **DataSync = file/object transfer automation**. The key signals in exam questions: "on-premises NFS/SMB", "migrate large amounts of data", "scheduled sync", "automate data movement".
- DataSync is **not** a real-time streaming service for streaming data pipelines, use Kinesis.
- DataSync **preserves metadata** (permissions, timestamps) important when migrating to EFS where POSIX permissions matter.
- The **DataSync agent** is deployed on-premises as a VM. For AWS-to-AWS transfers, no agent is needed.
- **Anti-pattern:** Don't use DataSync to move database records that's DMS. DataSync moves files and objects.
- When the question mentions **bandwidth throttling** or **transfer scheduling** for large file sets, DataSync is the right answer.
# Amazon AppFlow
Amazon AppFlow is a **fully managed integration service** that lets you securely transfer data between SaaS applications and AWS services without writing custom code or managing connectors yourself.

Think of it as a no-code data pipeline builder for SaaS sources. Instead of manually exporting a CSV from Salesforce and uploading it to S3, you configure a flow once and AppFlow handles it on a schedule or trigger.
AppFlow is **bidirectional** for some connectors you can also push data _from_ AWS _to_ SaaS apps
**Practical Example**
A retail company uses Salesforce to manage customer accounts. Every night, they need the latest customer data in Redshift for reporting. With AppFlow:
1. Create a flow: Source = Salesforce Contacts, Destination = Amazon Redshift
2. Set a nightly schedule trigger
3. Map fields (Salesforce field names → Redshift column names)
4. Enable masking on the email field for PII compliance
5. AppFlow runs nightly, pulls only updated records, and upsets them into Redshift
Key differentiator: AppFlow requires **no custom integration code** and supports OAuth-based SaaS connectors out of the box.
# AWS Data Exchange
AWS Data Exchange is a managed **data marketplace** that lets you find, subscribe to, and use third-party *datasets* directly in AWS
**Delivery Types**
- **Files (S3 Objects)**: Traditional CSV, Parquet, JSON, image files delivered to your S3 bucket
- **Amazon Redshift Datashares**: Query live, provider-managed data directly inside Redshift no file export needed
- **APIs (API Gateway)**: Subscribe to a data API and query it in real time
- **Amazon S3 Data Access**: Read-only access to a provider's S3 bucket directly
# AWS Glue
AWS Glue is a **serverless data integration service** that automates ETL (Extract, Transform, Load) tasks for both batch and streaming pipelines. Think of it as a multi-purpose data toolkit: it discovers your data, catalogues its schema, cleans and transforms it, and loads it to your destination no servers to provision or manage.

**AWS Glue components**
**Data Catalog**: Stores metadata about datasets, including schema and physical location, but not the data itself. Enables tracking of changes over time.
**ETL**: Transforms data with jobs that can be created or edited through AWS Glue Studio's visual interface, no coding required.
**Streaming ETL**: Accelerates stream data availability for analysis.
**DataBrew**: Cleans and normalizes data with over 250 prebuilt transformations, using a visual, code-free interface.
**Data Quality**: Assesses data quality, suggests rules, and monitors for issues, sending alerts for deteriorating data quality.
![[Pasted image 20261118143355.png]]
- **Data Extraction**:
    - AWS Glue **Crawlers** scan and extract schema from various **data sources** like Amazon RDS, S3, and on-premises databases.
- **Data Cataloging**:
    - The extracted schema is stored in the **AWS Glue Data Catalog**, making the data queryable.
- **Data Quality Check**:
    - **AWS Glue Data Quality** ensures data integrity by detecting anomalies and enforcing quality rules.
- **ETL Transformation (AWS Glue Studio)**:
    - Users can visually design ETL jobs using **AWS Glue Studio**, simplifying data transformation.
- **Interactive Development (AWS Glue Studio Notebooks)**:
    - Jupyter-based **AWS Glue Studio Notebooks** allow interactive job creation with minimal setup.
- **Data Preparation (AWS Glue DataBrew)**:
    - **AWS Glue DataBrew** provides a no-code interface for cleaning and preparing data.
- **Data Consumption**:
    - Processed data is stored in **Amazon Redshift, Athena, or S3** for querying and analysis.
> - **AWS Glue vs. EMR**: Glue is serverless and best for new Spark workloads; EMR gives you full cluster control and supports Hadoop MapReduce.

> - **Anti-pattern**: Don’t use Glue for real-time stream processing that’s Amazon Managed Service for Apache Flink.

# Kinesis Data Streams
 The Kinesis family works like an airport baggage system:
- **Kinesis Data Streams** = the **baggage carousel**: bags (data records) flow continuously in order, multiple passengers (consumers) pick up their bags independently, and bags stay on the belt for a set time so you can replay them if you missed them.
- **Amazon Data Firehose** = the **delivery truck**: automatically loads bags from the carousel and drives them to the destination (S3, Redshift, OpenSearch). No custom code needed but once the truck leaves, there's no replaying.
 - **Amazon Managed Service for Apache Flink** = the **baggage inspector**: stands at the carousel, checking, transforming, and routing every bag in real time before it reaches passengers.
 - **Kinesis Video Streams** = the **airport security cameras**: streaming live footage to a control room for monitoring and ML analysis.
Kinesis Data Streams well-suited for handling high-volume, real-time data streaming and analysis
- A **stream** is made of one or more **shards**. Each shard stores data records in sequence.
- A **data record** consists of a partition key, a sequence number, and a data blob of **up to 1 MB**.
**Exam Tip:** If you need multiple consumers reading the same stream at full speed (e.g., 5 consumers each at 2 MB/s), use **Enhanced Fan-Out** with dedicated throughput per consumer. Without it, consumers share the 2 MB/s read limit.
**Data retention**: Default is **24 hours**, extendable up to **365 days**.
**Replay**: Multiple consumers can independently read and replay records within the retention window.
 **SAA-C03 Exam Tips:**
 - Kinesis Data Streams vs. SQS: Choose Kinesis when you need **ordering, replay, or multiple consumers** on the same data.
 - Choose **on-demand** mode when traffic is unpredictable; choose **provisioned** when you can predict throughput.
- **Anti-pattern**: Kinesis Data Streams is not ideal for simple task queues SQS is cheaper and simpler for that.
# Kinesis Data Firehose
Back at the airport: instead of each passenger picking up their own bags from the carousel (Kinesis Data Streams), imagine a porter service. The porter (Firehose) loads bags from the carousel, waits until the truck is reasonably full or a timer expires (buffer size/interval), then drives them directly to your hotel (S3), distribution hub (Redshift), or specialty shop (OpenSearch).

You don't drive the truck. You don't write consumer code. You configure the destination Firehose handles the rest. And once the truck drives away, you can't call it back there's no replay.
**SAA-C03 Note:** The exam still uses both "Kinesis Data Firehose" and "Amazon Data Firehose" they refer to the same service.

**Amazon Data Firehose** offers configurable **buffer sizes** and **buffer intervals** this is how long the truck waits before making a delivery run
**How it works?**
- Amazon Data Firehose retains data for up to 24 hours if the destination is unavailable. If the source is a Kinesis Data Stream, retention follows the stream’s configuration instead.
- For Redshift delivery, Firehose stages data in Amazon S3 first (like a sorting depot), then loads it into Redshift via a COPY command.
- You pay for the volume of data ingested no cluster or shard costs.
- Firehose is the standard delivery layer between Kinesis Data Streams and AWS storage services.
- Producers are not limited to Kinesis Data Streams any application can send data directly to Firehose via the PutRecord API.
- The **Kinesis Agent** is a pre-built Java application that collects and sends data to a delivery stream. It can be installed on Linux servers (web, log, and database servers).
- **Data transformation**: Firehose can invoke an AWS Lambda function to transform records before delivery useful for format conversion, filtering, or enrichment.
- **Anti-pattern**: Don't use Firehose when you need sub-second delivery latency or need to replay data use Kinesis Data Streams instead.
**SAA-C03 Exam Tip:** Firehose is the go-to service when the question asks to "load streaming data into S3/Redshift/OpenSearch with minimal operational effort." It cannot replay data (unlike Kinesis Data Streams). For Redshift, Firehose stages data in S3 first, then runs a COPY command.
# Amazon Managed Service for Apache Flink
While bags travel around the carousel (Kinesis Data Streams) and the truck (Firehose) delivers them to destinations, imagine a **baggage inspector** standing at the belt, checking every bag in real time:
- Flags bags that are overweight → **anomaly detection**
- Re-routes bags to the right terminal → **data transformation and filtering**
- Counts how many bags from each flight have arrived → **real-time aggregation**
- Alerts security if a bag is unclaimed too long → **real-time alerting**
That inspector is **Amazon Managed Service for Apache Flink**. It reads data AS IT FLOWS
**SAA-C03 Note:** The exam may still reference "Kinesis Data Analytics" as a concept. Understand that it is now synonymous with **Amazon Managed Service for Apache Flink** for all new stream processing workloads.

Amazon Managed Service for Apache Flink (previously Kinesis Data Analytics) is a **fully managed service** for building and running real-time stream processing applications using **Apache Flink**. You write your processing logic using **Apache Flink** (Java, Python, or Scala) no need to manage clusters or infrastructure.
**What it does:**
- Reads data from a streaming source (Kinesis Data Streams, Amazon MSK, or custom sources)
- Processes and transforms that data using Apache Flink applications
- Sends results to a destination: Kinesis Data Streams, Amazon Data Firehose, Amazon S3, or AWS Lambda

|**Feature**|**Amazon Data Firehose**|**Amazon Kinesis Data Streams**|**Amazon MSK (Managed Streaming for Apache Kafka)**|
|---|---|---|---|
|**Best For**|Simple, serverless delivery to AWS storage (S3, Redshift, OpenSearch)|Custom, ordered, replayable streaming with multiple consumers|Teams migrating from Kafka or needing open-source compatibility|
|**Engineering Effort**|Low plug-and-play, no consumer code needed|Medium requires consumer apps (KCL, Lambda, Flink)|High Kafka expertise needed, complex setup|
|**Data Retention**|No replay; undelivered data held briefly|24 hours by default, up to 365 days|Configurable, can be very long|
|**Replay Support**|No|Yes|Yes|
**SAA-C03 Tip**: When the exam asks about real-time stream processing or anomaly detection on a live data stream, Managed Service for Apache Flink (or "Kinesis Data Analytics") is the answer.
# Amazon Kinesis Video Streams
Amazon Kinesis Video Streams is a **fully managed service** that enables you to securely stream video from millions of connected devices to AWS for storage, analytics, and machine learning.

**SAA-C03 Note:** Kinesis Video Streams is rarely the focus of exam questions but may appear as a distractor. If a question involves **live video ingestion from IoT cameras** into AWS for ML or analysis, this is the correct service. It is **not** used for general data streaming that's Kinesis Data Streams.
# Amazon MSK
Amazon MSK (Managed Streaming for Apache Kafka) is a **fully managed service** that runs Apache Kafka in AWS without you needing to manage brokers, ZooKeeper nodes, or cluster upgrades.

Apache Kafka is an open-source event streaming platform widely used for building real-time data pipelines. MSK lets you run it natively in AWS without the operational complexity.

|Factor|Amazon MSK|Kinesis Data Streams|
|---|---|---|
|Existing Kafka workloads|✅ Best fit|❌ Migration needed|
|AWS-native simplicity|❌ More setup|✅ Easier to start|
|Message retention|Configurable (up to indefinitely)|Max 365 days|
**MSK Serverless** is correct when the question asks for a Kafka-compatible service without capacity planning.

---
- Data Lake
    basically it is a repository where you can store raw data (structured and unstructured). The purpose is to collect as much relevant data as possible, to help in future analytics, data mining, or machine learning tasks.
    
- Data Warehouse
    A data warehouse is a specialized tool that allows you to perform analysis on a portion of that data, that help you make reasonable decisions. Generally, it is a subset of the data from the data lake with a specialized purpose. Your data warehouse is an optimized database that is dealing with normalized, transformed, and cleaned-up versions of the data from the data lake..
**Key Components of a Good Data Lake**
- **Storage:**
    - **AWS S3:** Ideal for storing large volumes of unstructured data.
        By using Lifecycle Policies you can manage storage costs by moving infrequently accessed data to cheaper storage classes or S3 Glacier.
- **Data Movement:**
    - **Automated Ingestion:** Use services like Kinesis for real-time streaming, database migration services for bulk data transfers, or Snowball for physical data transfer.
- **Data Cataloging and Discovery:**
    - **Metadata:** Create metadata to describe data formats, sensitivity, and other relevant information.
    - **AWS Glue:** A managed ETL service with a robust data catalog for automated data discovery and cataloging.
    - The AWS Glue Data Catalog is the central metadata store that makes your data lake queryable by Athena, EMR, and Redshift Spectrum.
- **Generic Analytics:**
    - **Real-time Analytics:** Use **Amazon Managed Service for Apache Flink** for real-time stream processing and insights.
    - **Interactive Analysis:** Use Amazon Athena for SQL-based queries on S3 data.
    - **Dashboarding:** Use Amazon QuickSight for creating visualizations.
    - **Data Warehousing:** Use Amazon Redshift for in-depth analysis on structured data.
- **Predictive Analytics:**
    - **Machine Learning:** Use AWS SageMaker for building, training, and deploying machine learning models.
    - **Deep Learning:** Leverage AWS Deep Learning AMIs for advanced analytics.
**here are two ways you can build a data lake:**
1. **Manual approach:** You can assemble all the data lake pieces by hand. This requires a lot of time and expertise in AWS services like S3, Kinesis, Glue etc.
2. **AWS Lake Formation service:** This service helps you set up a data lake in a secure manner and takes only a few days. **Lake Formation** uses fine-grained access control at the column and row level much more flexible than S3 bucket policies alone.
# Amazon EMR
simplifies running open-source analytics frameworks, Automates provisioning, setup, and tuning.
**Serverless Option**: **Amazon EMR Serverless** eliminates cluster management overhead.

| Requirement                                                      | Amazon EMR | EMR Serverless | AWS Glue |
| ---------------------------------------------------------------- | ---------- | -------------- | -------- |
| Manage and Control Clusters                                      | Yes        | No             | No       |
| Lift and Shift Legacy Apache Hadoop or Spark Applications to AWS | Yes        | No             | No       |
| Develop New Cloud Applications for Batch Data Processing         | No         | Yes            | Yes      |
| Has Pay-Per-Job Price Model                                      | No         | Yes            | Yes      |
| Run Only Apache Spark Jobs                                       | No         | No             | Yes      |
- **Amazon EMR**: Best for organizations needing **full control** over clusters or migrating **legacy Apache Hadoop applications** to AWS without code changes.
- **EMR Serverless**: Ideal for **cloud-native batch processing** in a **pay-per-job** model, especially if the team has **Hadoop MapReduce or Spark experience**.
- **AWS Glue**: Best for teams **new to data analytics** or those running **only Apache Spark jobs**, offering a **fully managed, serverless** ETL solution.
![[Pasted image 20261125172658.png]]It is a best practice to split up a data lake into different zones depending on the quality of the data.
For a **data lake curation pipeline** (raw → clean → curated), EMR is a common choice.
**Anti-pattern**: Don’t run EMR for single-node jobs or simple SQL queries Athena or Glue is more appropriate.
# Amazon QuickSight
AWS's **cloud-native Business Intelligence (BI) service**. It lets you build interactive dashboards
**SPICE** (Super-fast, Parallel, In-memory Calculation Engine) enables fast dashboards by caching data in memory it's not a database, it's an acceleration layer.
**Amazon Q in QuickSight**: Ask questions about your data in plain English "What were the top 5 products by revenue last quarter?" and QuickSight generates the visual automatically. (This was previously called QuickSight Q.)
# Amazon Athena
a serverless, interactive analytics service from Amazon Web Services (AWS) that lets you analyze data directly in Amazon Athena S3 using standard SQL or run interactive Apache Spark workloads with Python.
- **Athena vs Redshift**: Athena is best for ad-hoc queries on raw S3 data; Redshift is best for frequent, complex analytical queries on structured, loaded data.
- **Anti-pattern:** Athena is not ideal for high-concurrency sub-second dashboards use Redshift or a caching layer instead.
- Integrates with **AWS Glue Data Catalog** for schema management shared with other services.
- **Athena for Apache Spark** enables parallel big data workloads without managing infrastructure.
- Supports **federated queries** across S3, RDS, DynamoDB, and on-premises databases.
- Classic serverless analytics pattern: **S3 → Glue Data Catalog → Athena → QuickSight**.
**Cost optimization tips (exam-relevant):**
- Convert data to **Parquet or ORC** — columnar formats scan far fewer bytes
- **Partition your S3 data** by date, region, or another dimension to limit scan scope
- **Compress your data** (Snappy, GZIP) to reduce bytes scanned
# Amazon OpenSearch Service
Amazon OpenSearch Service is a managed service for deploying and scaling **OpenSearch** (a fork of Elasticsearch) clusters in AWS. It's the go-to service for any use case requiring **full-text search, log analytics, or real-time data exploration**.
**Think of it this way:** If you need to search millions of log entries for a specific error message, or let users search a product catalog by keyword, OpenSearch is the engine.

Use the serverless version when your search or analytics workload is unpredictable or you want zero cluster management overhead.
- A classic pattern: **Kinesis Data Streams → Amazon Data Firehose → OpenSearch** for real-time log ingestion and search.
- Don't confuse OpenSearch with Athena: Athena queries structured data in S3 with SQL; OpenSearch indexes and searches unstructured or semi-structured data.
# Amazon Redshift
Amazon Redshift is a **fully managed, petabyte-scale cloud data warehouse** optimized for **OLAP** (Online Analytical Processing)
Think of it this way: RDS handles your store's daily sales transactions (OLTP). Redshift handles the end-of-month report that aggregates 10 billion rows to find your top-selling products across every region.
**Why Redshift is fast:**
- **Columnar storage**: Instead of storing rows together, Redshift stores each column separately. Queries that only need a few columns skip the rest entirely dramatically reducing I/O.
- **Massively Parallel Processing (MPP)**
- **Result caching**

A Redshift cluster has two types of nodes:
- **Leader node**: Receives queries, creates execution plans, and coordinates the compute nodes.
- **Compute nodes**: Execute the query in parallel and return results to the leader node.
**Node types:**
- **RA3 nodes** (recommended): Compute and storage are decoupled. You scale compute independently from storage using Amazon S3-backed managed storage. Best choice for most workloads.
- **DC2 nodes**: Dense compute with local SSD storage. Good for smaller, performance-sensitive workloads.
**Data distribution styles** — how Redshift spreads rows across compute nodes:
- **AUTO**: Redshift picks the best style based on table size.
- **EVEN**: Rows are distributed in a round-robin fashion. Good for tables with no clear join key.
- **KEY**: Rows with the same key value are placed on the same node — improves join performance.
- **ALL**: A full copy of the table is on every node. Best for small, frequently joined dimension tables
**Exam Tip:** Choosing the wrong distribution style is a common anti-pattern. If two large tables are frequently joined, co-locate them using a KEY distribution on the join column.

**Redshift Spectrum**
Redshift Spectrum lets you **query data directly in Amazon S3** without loading it into Redshift first. It works by extending your Redshift queries out to a fleet of Spectrum nodes that read S3 in parallel.
**Practical example:** Your hot data (last 6 months) lives in Redshift. Your cold data (years of archives) lives in S3 as Parquet files. A single SQL query can join both.
**When to use Spectrum vs Athena:**
- Use **Spectrum** when you already have a Redshift cluster and want to extend queries into S3.
- Use **Athena** when you have no Redshift cluster and just need ad-hoc SQL on S3 data.
**Exam Tip:** Redshift Spectrum + S3 = efficient tiered storage architecture. Redshift Spectrum requires an external schema pointing to an AWS Glue Data Catalog.

**Loading Data into Redshift**
The most efficient way to load large datasets is the **COPY command**, which reads data in parallel from Amazon S3 (or DynamoDB, EMR, or remote hosts via SSH).
- **Anti-pattern:** Inserting rows one at a time using INSERT INTO is extremely slow in Redshift. Always batch-load with COPY.
- For streaming data, use **Amazon Data Firehose** → S3 → Redshift COPY, or Firehose's direct-to-Redshift delivery (which stages in S3 automatically).
**Redshift Serverless** handles variable workloads without cluster management.