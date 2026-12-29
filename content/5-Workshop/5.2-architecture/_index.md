---
title: "AWS system architecture"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---



The reference architecture separates the web interface, business processing and data storage. The browser loads the React interface and sends data requests to the API. Lambda processes requests and reads or writes DynamoDB records. The architecture consists of two main sections: Main Flow and Support Components:




![PlavSky AWS reference architecture](/images/5-Workshop/5.3-frontend/hahaha.jpg)

## Components

| Component | Role |
|---|---|
| S3 and CloudFront | Store and distribute frontend files in the hosting design. |
| API Gateway | Receives HTTP requests from the application. |
| Lambda | Processes learning, classroom and assignment operations. |   
| DynamoDB | Stores account and business records. |
| Cognito | Provides sign-in in AWS mode. |
| SQS and EventBridge | Support notification and event processing in the design. |
| CloudWatch | Provides logs and operational metrics. |
| IAM | Manages roles and permissions for AWS components. |
| AWS SAM | Describes serverless infrastructure in a template and supports building and deployment. |

## Submission flow

1. A student enters answers in the interface.
2. The frontend sends the submission through API Gateway.
3. Lambda processes the submission and updates a DynamoDB record.
4. The interface displays the response. The teacher can open the submission list for review.

This is a reference architecture. Frontend delivery and event flows should be checked against the deployed AWS environment.
