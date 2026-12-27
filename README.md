# Multi-Region Microservices on AWS EKS

![AWS](https://img.shields.io/badge/AWS-EKS%20%7C%20ECR%20%7C%20Route%2053-FF9900?logo=amazonaws&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-IaC-7B42BC?logo=terraform&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-CI-D24939?logo=jenkins&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo%20CD-GitOps-EF7B4D?logo=argo&logoColor=white)

A cloud-native online shop running on Amazon EKS in two AWS regions. Infrastructure is provisioned with Terraform, images are built by Jenkins and stored in ECR, Argo CD deploys to Kubernetes, and Route 53 fails over between regions automatically.

## Overview

- 11 microservices running on Kubernetes (AWS EKS)
- Two regions: **Mumbai** (primary) and **N. Virginia** (secondary)
- Automated CI with Jenkins and GitOps deployment with Argo CD
- Automatic DNS failover with Amazon Route 53, verified with a simulated outage
- Monitoring with Prometheus and Grafana

The application code comes from Google's [Online Boutique](https://github.com/GoogleCloudPlatform/microservices-demo) sample app. I configured and operated the infrastructure, pipelines and deployment on AWS.

## Architecture

```mermaid
flowchart LR
    Dev[Developer] -->|git push| GH[GitHub]
    GH --> JK[Jenkins]
    JK -->|build and push image| ECR[Amazon ECR]
    JK -->|update image tag| GH
    GH --> ACD[Argo CD]
    ACD --> PRI[EKS Mumbai - Primary]
    ACD --> SEC[EKS N. Virginia - Secondary]
    User[User] --> R53[Route 53]
    R53 --> PRI
    R53 -.->|failover| SEC
```

## Tech Stack

| Category | Technologies |
|---|---|
| Cloud | AWS EKS, ECR, EC2, VPC, IAM, S3, Route 53 |
| Infrastructure as Code | Terraform |
| Containers | Docker, Kubernetes, Helm |
| CI/CD | Jenkins, Argo CD, Git, GitHub |
| Monitoring | Prometheus, Grafana |

## How It Works

1. A developer pushes code to GitHub.
2. Jenkins builds a Docker image for the service and pushes it to ECR, tagged with the build number.
3. Jenkins updates the image tag in the Kubernetes manifests and commits the change.
4. Argo CD detects the change and deploys it to the EKS cluster.
5. Route 53 sends users to Mumbai. If Mumbai becomes unhealthy, traffic moves to N. Virginia.

## Project Structure

| Folder | Purpose |
|---|---|
| `src/` | Microservice source code |
| `kubernetes-files/` | Kubernetes manifests deployed by Argo CD |
| `jenkinsfiles/` | CI pipeline for each service |
| `ecr-terraform/` | ECR repositories |
| `eks-ap-south-1/` | EKS cluster in Mumbai |
| `us/` | EKS cluster in N. Virginia |

## Failover Test

1. Confirmed the domain resolved to the Mumbai load balancer.
2. Changed the Mumbai load balancer listener from port 80 to another port to simulate an outage.
3. Route 53 detected the failed health check and started routing traffic to `us-east-1`.
4. Restored port 80, and traffic returned to Mumbai.

## What I Learned

- Writing and applying infrastructure with Terraform
- Building CI/CD pipelines with Jenkins and Docker
- GitOps deployments with Argo CD
- Running and troubleshooting Kubernetes on AWS EKS
- Multi-region DNS failover with Route 53 health checks
- Debugging IAM permissions, Docker and cluster configuration

## Author

**Utkarsh Chauhan**
[github.com/Utkarshchauhan01](https://github.com/Utkarshchauhan01)
