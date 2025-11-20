# AWS ETL pipeline with SQS

A fully serverless ETL pipeline that ingests stock CSV files from S3, sends S3 events through SQS, processes the CSV contents using an AWS Lambda function, and stores the rows in DynamoDB.  
This project demonstrates an event-driven workflow: **S3 → SQS → Lambda → DynamoDB**.

---

![Architecture Diagram](images/architecture.jpg)

## 🚀 Project Overview

This ETL pipeline handles:

1. **CSV Generation & Upload**  
   A Lambda function or manual upload sends stock CSV files to an S3 bucket.

2. **S3 Event Notification**  
   Each CSV upload triggers an S3 event that publishes a message to an SQS queue.

3. **Lambda Processing**  
   Lambda is triggered by the SQS queue, reads the CSV from S3, parses each row, and inserts it into DynamoDB.

4. **DynamoDB Storage**  
   Each record is stored with a composite primary key:
   - `symbol_timestamp` (Partition Key)  
   - `row_key` (Sort Key)

---


**AWS Services Used:**
- Amazon S3  
- Amazon SQS  
- AWS Lambda  
- Amazon DynamoDB  
- IAM Roles & Policies  

---

## 📁 Project Structure


---

## 🧩 Key Features

- Fully serverless and event-driven  
- Asynchronous processing via SQS  
- Fault-tolerant batch insertion to DynamoDB  
- Scalable for multiple stock symbols  
- CSV backups retained in S3  

---

## ⚙ Workflow

1. **Upload CSV to S3**  
   - Path: `stocks/<SYMBOL>/<FILENAME>.csv`  
   - Example: `stocks/AAPL/AAPL2025-11-20_17-30-00.csv`

2. **S3 Event → SQS**  
   - S3 sends a message to SQS with the file info.

3. **Lambda reads SQS messages**  
   - Downloads CSV from S3  
   - Converts numeric values safely (open, high, low, close, volume)  
   - Creates unique keys per row  

4. **Insert rows into DynamoDB**  
   - Partition Key: `symbol_timestamp`  
   - Sort Key: `row_key`  
   - Logs summary: `Processed <file>, inserted <N> rows`

---

## 🛠 Deployment Steps

1. **Create S3 Bucket**  
   - Optional: folders `input/` or `stocks/`

2. **Create DynamoDB Table**
   - Name: `firstdynamo`  
   - PK: `symbol_timestamp` (String)  
   - SK: `row_key` (String)

3. **Create SQS Queue**
   - Standard queue

4. **Configure S3 → SQS Trigger**
   - Event type: PUT
   - Prefix: `stocks/`

5. **Create Lambda Function**
   - Runtime: Python 3.9+  
   - Attach role with permissions:
     - Read S3  
     - Read SQS  
     - Write DynamoDB  
     - CloudWatch logs

6. **Attach SQS Trigger to Lambda**
   - Lambda polls SQS automatically

7. **Upload Sample CSV**
   - Check CloudWatch logs and DynamoDB to confirm rows inserted

---

## 📄 Example CSV


**S3 Key:** `stocks/AAPL/AAPL2025-11-20_17-30-00.csv`

---

## 📦 Sample Lambda Test Event (SQS)

```json
{
  "Records": [
    {
      "body": "{\"Records\":[{\"eventVersion\":\"2.1\",\"eventSource\":\"aws:s3\",\"awsRegion\":\"us-east-1\",\"eventTime\":\"2025-11-20T10:00:00.000Z\",\"eventName\":\"ObjectCreated:Put\",\"s3\":{\"bucket\":{\"name\":\"my-stock-csv-bucket\"},\"object\":{\"key\":\"stocks/AAPL/AAPL2025-11-20_17-30-00.csv\"}}}]}"
    }
  ]
}


---
