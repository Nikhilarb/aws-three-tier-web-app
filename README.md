# AWS Three-Tier Web Application

## Overview

Built a complete serverless three-tier web application on AWS by integrating presentation, logic, and data layers using managed cloud services.

## AWS Services Used

* Amazon CloudFront
* Amazon S3
* Amazon API Gateway
* AWS Lambda
* Amazon DynamoDB
* AWS IAM

## Architecture

### Presentation Tier

* Hosted website assets in Amazon S3
* Distributed content globally using CloudFront
* Configured Origin Access Control (OAC) for secure access

### Logic Tier

* Built an AWS Lambda function to process user requests
* Configured API Gateway to expose application endpoints
* Integrated API Gateway with Lambda for serverless processing

### Data Tier

* Created a DynamoDB table to store user information
* Queried records using UserID as the partition key
* Returned data dynamically through Lambda

## Key Features

* Three-tier architecture
* Serverless application design
* API integration
* DynamoDB data retrieval
* CloudFront website delivery
* Secure S3 access using OAC

## Troubleshooting & Challenges

One of the main challenges was resolving CORS issues between CloudFront and API Gateway.

To resolve this:

* Enabled CORS on API Gateway resources
* Configured allowed origins
* Updated Lambda responses to return CORS headers
* Corrected API endpoint configuration in script.js

## Skills Demonstrated

* Serverless architecture
* API development
* CloudFront content delivery
* DynamoDB integration
* Lambda functions
* CORS troubleshooting
* End-to-end application integration

## Project Documentation

Detailed project documentation is included in this repository.
