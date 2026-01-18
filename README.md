# Deployment of a Node.js Web Application using AWS ECS

This repository documents the deployment of an existing Node.js web application using Amazon Web Services (AWS) Elastic Container Service (ECS) and Elastic Container Registry (ECR).

The focus of this project is on containerization, cloud deployment, and AWS service configuration.

---

## Project Objective
- Deploy an existing Node.js web application using AWS ECS
- Store Docker images in Amazon ECR
- Configure IAM roles and security groups
- Expose the application via public IP

---

## Application Source
The Node.js web application used in this project was obtained from an open-source GitHub repository.

This project **does not focus on application development**, but on **deployment and infrastructure management**.

---

## Technologies Used
- Node.js (application source)
- Docker
- AWS ECS
- AWS ECR
- IAM
- Linux (Ubuntu)

---

## AWS Services Used
- Elastic Container Service (ECS)
- Elastic Container Registry (ECR)
- Identity and Access Management (IAM)
- CloudWatch Logs
- Security Groups

---

## Deployment Overview
User → Internet → ECS Service → ECS Task → Docker Container → Node.js App

---

## Application Access
The application was accessed using:

http://16.170.15.166:8000

---

## Challenges Faced
- ECS service-linked role error
- CloudFormation stack conflict
- Task execution role issues
- Security group port restrictions
- HTTPS connection issues

---

## Resolution
All issues were resolved by properly configuring IAM roles, deleting failed CloudFormation stacks, and updating security group rules.

---

## Screenshots
Screenshots related to the deployment process are available in the `docs/screenshots` folder.

---

## Conclusion
This project provided hands-on experience with AWS ECS deployment, IAM role configuration, and real-world DevOps troubleshooting.
