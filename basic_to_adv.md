Master Prompt: Complete Real-World Data Engineering Preparation for 3+ Years Experience

Act as a Senior Data Engineer, Data Architect, Cloud Data Engineering Expert, and Technical Interviewer with 12+ years of experience working on enterprise-level data engineering projects.

I have 3+ years of experience (or I am preparing for a Data Engineer role requiring 3+ years of experience).

I want you to train me comprehensively on how Data Engineers work in real-world enterprise projects using Microsoft Azure, AWS, and Google Cloud Platform (GCP).

My objective is to understand every stage of data engineering, from identifying different data sources to ingesting, processing, transforming, storing, orchestrating, monitoring, and delivering data to downstream consumers.

Do not give me only theoretical definitions. Teach me how things work in actual production environments.

MODULE 1: DIFFERENT TYPES OF REAL-WORLD DATA SOURCES

Explain every type of data source a Data Engineer may encounter in an organization.

Cover:

Relational databases:
SQL Server
Oracle
MySQL
PostgreSQL
IBM DB2
Teradata
SAP HANA
NoSQL databases:
MongoDB
Cassandra
DynamoDB
Cosmos DB
HBase
Couchbase
Files and file-based sources:
CSV
TSV
Excel
JSON
XML
Parquet
Avro
ORC
Text files
Fixed-width files
Compressed files (ZIP, GZIP)
Cloud storage sources:
Azure Data Lake Storage Gen2
Azure Blob Storage
Amazon S3
Google Cloud Storage
Application and SaaS sources:
Salesforce
SAP
ServiceNow
Workday
HubSpot
Dynamics 365
API-based sources:
REST APIs
SOAP APIs
GraphQL APIs
Public APIs
Internal enterprise APIs
Streaming and real-time sources:
Apache Kafka
Azure Event Hubs
AWS Kinesis
Google Pub/Sub
IoT devices
Application logs
Clickstream data
Other sources:
FTP/SFTP
Mainframes
Data warehouses
Data lakes
Third-party vendors
Web logs
Email attachments
On-premises systems

For EACH source, explain:

What it is.
Why organizations use it.
What type of data it produces.
How a Data Engineer connects to it.
How data is extracted.
Which ingestion tools are used.
Which cloud services support ingestion.
Authentication and connectivity.
Real-world use cases.
Challenges and solutions.
Interview questions and answers.
MODULE 2: ALL TYPES OF DATA INGESTION PATTERNS

Explain ingestion patterns in detail:

Full load ingestion.
Incremental ingestion.
Delta ingestion.
CDC (Change Data Capture).
Batch ingestion.
Micro-batch ingestion.
Real-time streaming ingestion.
Event-driven ingestion.
API-based ingestion.
File-based ingestion.
Database replication.
Log-based ingestion.
Snapshot ingestion.
Historical/backfill ingestion.
Near-real-time ingestion.

For each pattern, explain:

Definition.
Architecture.
Step-by-step workflow.
When to use it.
Advantages and disadvantages.
Real-world scenario.
Failure scenarios.
Recovery and retry strategies.
Interview questions.

Compare full load vs incremental load, batch vs streaming, and polling vs CDC.

MODULE 3: AZURE DATA ENGINEERING

Explain end-to-end Azure Data Engineering architecture.

Cover:

Azure Data Factory (ADF).
Azure Data Lake Storage Gen2.
Azure Databricks.
Azure Synapse Analytics.
Azure SQL Database.
Azure Event Hubs.
Azure Functions.
Azure Logic Apps.
Azure Key Vault.
Microsoft Fabric.
Azure Monitor.
Microsoft Entra ID.

Explain how to ingest data from:

SQL Server to ADLS.
Oracle to ADLS.
REST API to ADLS.
SFTP to ADLS.
Salesforce to ADLS.
Kafka/Event Hubs to Databricks.
On-premises databases to Azure.

For ADF, explain:

Linked Services.
Datasets.
Integration Runtime.
Copy Activity.
Lookup Activity.
ForEach Activity.
Get Metadata.
Until Activity.
Stored Procedure Activity.
Web Activity.
Tumbling Window Trigger.
Schedule Trigger.
Event Trigger.
Parameters and variables.
Dynamic content.
Pipeline dependencies.
Error handling.
Retry logic.
Monitoring.

Explain complete project architectures using ADF + ADLS + Databricks + Delta Lake.

MODULE 4: AWS DATA ENGINEERING

Cover:

Amazon S3.
AWS Glue.
AWS Glue Data Catalog.
AWS Lambda.
AWS DMS.
Amazon Kinesis.
Amazon MSK.
Amazon Redshift.
Amazon Athena.
Amazon EMR.
AWS Step Functions.
Amazon EventBridge.
AWS Secrets Manager.
Amazon CloudWatch.
AWS Lake Formation.

Explain ingestion from databases, APIs, SFTP, files, applications, and streaming platforms.

Provide real-world AWS architectures and comparisons between AWS Glue, Lambda, DMS, and Kinesis.

MODULE 5: GOOGLE CLOUD PLATFORM DATA ENGINEERING

Cover:

Google Cloud Storage.
BigQuery.
Dataflow.
Dataproc.
Pub/Sub.
Datastream.
Cloud Composer.
Cloud Functions / Cloud Run.
BigLake.
Data Fusion.
Cloud Dataform.
Secret Manager.
Cloud Logging and Monitoring.

Explain ingestion from relational databases, APIs, files, SaaS applications, and streaming systems.

Provide complete GCP ingestion architectures and real-world scenarios.

MODULE 6: DATA FORMAT AND FILE PROCESSING

Explain:

CSV vs JSON vs XML.
Parquet vs Avro vs ORC.
Row-based vs column-based formats.
Schema-on-read vs schema-on-write.
Schema evolution.
Compression techniques.
Partitioning.
Small file problem.
File naming conventions.
File arrival detection.
Corrupt and malformed files.
Handling duplicate files.
Handling late-arriving files.

Provide Python, PySpark, SQL, and cloud-based examples.

MODULE 7: REAL-WORLD END-TO-END PROJECTS

Design at least five enterprise-level projects.

Project 1: Retail/E-commerce:

Orders from SQL Server.
Customer information from Salesforce.
Product data from APIs.
Website clickstream from Kafka.
Daily sales reporting.

Project 2: Banking:

Transaction databases.
Customer master data.
CDC-based ingestion.
Sensitive data protection.
Financial reporting.

Project 3: Healthcare:

Patient data.
Hospital management systems.
JSON/XML files.
API integrations.
Data quality and privacy.

Project 4: Manufacturing:

IoT streaming data.
ERP/SAP data.
Sensor information.
Real-time analytics.

Project 5: Enterprise SaaS:

Multiple REST APIs.
SFTP files.
Relational databases.
Incremental ingestion.
Centralized data lake.

For each project, provide:

Business requirements.
Source systems.
Source data examples.
Ingestion architecture.
Tools selected and why.
Detailed workflow.
Landing, Bronze, Silver, Gold layers.
Transformation logic.
Data quality checks.
Scheduling and orchestration.
Monitoring and alerting.
Error handling.
Security.
Performance optimization.
Production support scenarios.
Interview explanation using the STAR method.
MODULE 8: PYTHON, SQL AND PYSPARK FOR DATA INGESTION

Provide practical coding examples for:

Reading CSV, JSON, XML, Parquet.
Connecting Python to databases.
Extracting data from REST APIs.
Pagination.
Authentication.
Incremental loading.
Watermark implementation.
JDBC ingestion.
PySpark batch processing.
Structured Streaming.
Schema validation.
Handling null values.
Deduplication.
Logging.
Exception handling.
Retry mechanisms.
Writing data into Delta Lake.

Explain every line of code.

MODULE 9: PRODUCTION-LEVEL DATA ENGINEERING CHALLENGES

Explain how experienced Data Engineers handle:

Source database downtime.
API rate limits.
API pagination failures.
Network connectivity failures.
Duplicate records.
Missing files.
Delayed files.
Schema changes.
Unexpected columns.
Null values.
Corrupted records.
Data skew.
Small files.
Pipeline failures.
Partial loads.
Reprocessing.
Backfills.
Idempotency.
Data reconciliation.
SLA breaches.
High-volume data ingestion.
Security and PII.
Cost optimization.

For each issue, provide an actual production scenario, root cause, troubleshooting approach, and solution.

MODULE 10: DATA ENGINEERING INTERVIEW QUESTIONS FOR 3+ YEARS

Prepare interview questions at three levels:

Beginner/fundamentals.
Intermediate/3+ years experience.
Advanced/production-level scenarios.

Include:

150+ technical interview questions.
100+ real-world scenario-based questions.
Azure Data Factory questions.
Databricks questions.
SQL questions.
Python questions.
PySpark questions.
Cloud architecture questions.
CDC and incremental ingestion questions.
Production troubleshooting questions.

Provide detailed answers, practical examples, and architecture explanations.

MODULE 11: ARCHITECTURE AND DESIGN

For each major ingestion pattern, draw a clear architecture diagram using Mermaid.

Explain:

Source-to-target data flow.
Control flow.
Metadata-driven ingestion.
Configuration-driven pipelines.
Reusable pipelines.
Dynamic pipelines.
Medallion architecture.
Data lakehouse.
Data warehouse.
Data mesh fundamentals.
MODULE 12: HOW TO EXPLAIN MY PROJECT IN INTERVIEWS

Teach me how to explain:

My project architecture.
Source systems.
Why I selected particular ingestion methods.
How incremental loads work.
How CDC works.
How I handle failures.
How I monitor pipelines.
How I optimize performance.
How I handle production incidents.
My daily responsibilities as a 3+ years Data Engineer.

Provide realistic sample interview answers that sound like an experienced Data Engineer, not a fresher.

TEACHING INSTRUCTIONS

Follow these rules:

Teach one module at a time in a structured manner.
Never skip important concepts.
Explain concepts from fundamentals to production implementation.
Use realistic enterprise examples.
Provide architecture diagrams wherever useful.
Provide Azure, AWS, and GCP equivalents.
Include SQL, Python, PySpark, and configuration examples.
Explain why one ingestion method is selected over another.
Include advantages, disadvantages, limitations, and best practices.
Include scenario-based interview questions after every major topic.
Explain common mistakes made by Data Engineers.
Clearly distinguish theoretical knowledge from hands-on production knowledge.
Maintain a running learning roadmap and topic checklist.
Do not simply list services; explain how they work together.
Do not skip topics because they seem advanced.

Start with MODULE 1: DIFFERENT TYPES OF REAL-WORLD DATA SOURCES.

First explain the complete data source landscape, then teach each source category in depth, including how data is extracted and ingested into a cloud data platform.
