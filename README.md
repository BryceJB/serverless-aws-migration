# Migrating a MEAN App to AWS Serverless

Notes and configuration from moving a full stack MEAN application (Angular front end, Node/Express API, MongoDB) off local containers and onto a fully serverless AWS deployment.

## Steps
1. **Containerize:** ran the Angular front end and the API in Docker, orchestrated with Docker Compose on a shared external network (`docker-compose.yml`)
2. **Front end to S3:** built the Angular app and hosted it as a static website on Amazon S3
3. **API to Lambda:** rebuilt the back-end routes as AWS Lambda functions behind Amazon API Gateway
4. **Database to DynamoDB:** moved the data from MongoDB to DynamoDB and implemented read, write, find and delete operations
5. **Security:** IAM roles and policies, plus a secured API Gateway to Lambda connection

## What I took away
- Docker Compose makes a multi-container stack easy to run the same way everywhere
- Serverless removes server management and scales on demand, with pay-for-use pricing that suits uneven traffic
- MongoDB can read and write the same document in a single transaction, while DynamoDB favors simple single-item operations, so the data access code has to change, not just the connection string

I also presented the migration as a recorded conference-style talk for technical and non-technical audiences.

---
Built as a class project during my B.S. in Computer Science (2024). Names from the original project brief have been changed.
