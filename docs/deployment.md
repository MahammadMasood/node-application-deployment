# Deployment Procedure

1. Cloned the existing Node.js application repository from GitHub
2. Created a Dockerfile for the application
3. Built the Docker image locally
4. Created an Amazon ECR repository
5. Pushed the Docker image to ECR
6. Created ECS cluster
7. Created task definition using ecsTaskExecutionRole
8. Created ECS service
9. Accessed the application via public IP
