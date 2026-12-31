# DevOps & SRE Engineering Platform

An end-to-end DevOps and SRE engineering project focused on automating application delivery, managing Kubernetes workloads, implementing GitOps workflows, and building an integrated observability and reliability platform.

The project brings together modern DevOps practices and Site Reliability Engineering principles to demonstrate automated deployments, infrastructure management, system monitoring, distributed tracing, and service reliability.

## Architecture Overview

The platform integrates the following engineering components:

- **Infrastructure & Cloud:** AWS, Terraform
- **Containerization:** Docker
- **Container Orchestration:** Kubernetes (kind)
- **CI/CD:** GitHub Actions
- **GitOps:** Argo CD
- **Monitoring:** Prometheus, Grafana
- **Logging:** Loki, Grafana Alloy
- **Distributed Tracing:** OpenTelemetry, Jaeger
- **Reliability Engineering:** SLIs, SLOs, Error Budgets, Alerting

## Key Implementations

### Infrastructure & Automation
- Provisioning cloud infrastructure using Terraform.
- Managing infrastructure configurations through Infrastructure as Code (IaC).
- Containerizing applications using Docker.

### CI/CD & GitOps
- Automating application build and delivery workflows using GitHub Actions.
- Deploying and managing Kubernetes applications through Argo CD.
- Maintaining declarative Kubernetes configurations in a separate GitOps repository.
- Implementing Git-based deployment workflows and reconciliation.

### Observability
- Collecting application and infrastructure metrics using Prometheus.
- Building monitoring dashboards and visualizations using Grafana.
- Centralizing application logs using Loki and Grafana Alloy.
- Implementing distributed tracing using OpenTelemetry and Jaeger.
- Configuring alerting for monitoring system and application health.

### Site Reliability Engineering
- Defining Service Level Indicators (SLIs) and Service Level Objectives (SLOs).
- Understanding and tracking error budgets.
- Monitoring service health and reliability.
- Connecting metrics, logs and traces for troubleshooting and root cause analysis.

## Architecture

```text
Developer
    |
    v
GitHub Repository
    |
    v
GitHub Actions (CI)
    |
    v
Docker Image
    |
    v
Kubernetes Cluster
    |
    +---- Argo CD (GitOps)
    |
    +---- Prometheus (Metrics)
    |
    +---- Grafana (Dashboards)
    |
    +---- Loki + Alloy (Logs)
    |
    +---- OpenTelemetry + Jaeger (Traces)
    |
    +---- Alerting & SLO Monitoring
```

## Technology Stack

| Category | Technologies |
|---|---|
| Cloud | AWS |
| IaC | Terraform |
| Containers | Docker |
| Orchestration | Kubernetes |
| CI/CD | GitHub Actions |
| GitOps | Argo CD |
| Monitoring | Prometheus, Grafana |
| Logging | Loki, Alloy |
| Tracing | OpenTelemetry, Jaeger |
| SRE | SLIs, SLOs, Error Budgets |

## Related Repository

**GitOps Repository:** [devops-sre-gitops](https://github.com/ashwakShaik-dev/devops-sre-gitops)

Contains declarative Kubernetes manifests, Helm configurations and Argo CD application definitions used to manage deployments.

## Project Goals

- Demonstrate practical DevOps engineering workflows.
- Automate application delivery and deployment.
- Implement GitOps-based Kubernetes management.
- Establish end-to-end observability across metrics, logs and traces.
- Apply SRE principles to measure and improve service reliability.

---

**Project:** DevOps & SRE Engineering Platform  
**Focus:** DevOps Engineering | Kubernetes | GitOps | Observability | Site Reliability Engineering
