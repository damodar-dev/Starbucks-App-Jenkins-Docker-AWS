# Starbucks Clone App – End-to-End DevOps CI/CD Pipeline

## Project Workflow

```text
                    Developer
                        │
                 Push Source Code
                        │
                        ▼
              GitHub Repository
                        │
        GitHub Webhook Trigger
                        │
                        ▼
              Jenkins Pipeline
                        │
        ┌───────────────┼────────────────┐
        │               │                │
        ▼               ▼                ▼
 Clone Repository   Build Docker Image   Verify Build
        │
        ▼
 Stop Existing Container
        │
        ▼
 Remove Existing Container
        │
        ▼
 Run New Docker Container
        │
        ▼
        AWS EC2 Instance
        │
        ▼
 Starbucks Web Application
        │
        ▼
 Access via Public IP : Port
```

## Technologies Used

- Git & GitHub
- GitHub Webhooks
- Jenkins
- Docker
- AWS EC2
- Linux
- HTML, CSS & JavaScript

## CI/CD Pipeline

1. Developer pushes code to GitHub.
2. GitHub Webhook automatically triggers Jenkins.
3. Jenkins clones the latest source code.
4. Jenkins builds the Docker image.
5. Existing container is stopped and removed.
6. A new container is deployed.
7. The application becomes available on the AWS EC2 public IP.

## Outcome

- Automated CI/CD pipeline
- Zero manual deployment
- Faster and consistent releases
- Dockerized application deployment
- Event-driven automation using GitHub Webhooks
