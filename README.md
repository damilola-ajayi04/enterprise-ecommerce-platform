# Enterprise E-Commerce Platform

An end-to-end enterprise-style e-commerce engineering project
demonstrating Cloud Engineering, DevOps, DevSecOps,
Platform Engineering and Site Reliability Engineering.

## Project Status

In development — Stage 1: Project Foundation.

## Objectives

- Build a functional e-commerce application.
- Automate infrastructure provisioning.
- Implement containerisation and orchestration.
- Establish secure CI/CD pipelines.
- Implement GitOps-based application delivery.
- Establish monitoring, logging and distributed tracing.
- Practise incident response and disaster recovery.
- Develop practical Bash and Python automation.

## Planned Technology Stack

| Area | Technology |
|---|---|
| Frontend | React, TypeScript |
| Backend | Python, FastAPI |
| Database | PostgreSQL |
| Caching | Redis |
| Messaging | RabbitMQ |
| Cloud | AWS |
| Infrastructure as Code | Terraform |
| Configuration Management | Ansible |
| Containers | Docker |
| Orchestration | Kubernetes |
| Packaging | Helm |
| GitOps | Argo CD |
| CI/CD | GitHub Actions, Jenkins, GitLab CI/CD |
| Monitoring | Prometheus, Grafana |
| Logging | ELK Stack |
| Tracing | OpenTelemetry, Jaeger |
| Security | Trivy, Gitleaks, SonarQube |
| Scripting | Bash, Python |
| Testing | pytest, Cypress, Postman, k6 |

## Repository Structure

- application/ — Application source code.
- infrastructure/ — Terraform and Ansible.
- kubernetes/ — Kubernetes manifests.
- helm/ — Helm charts.
- gitops/ — Argo CD configurations.
- pipelines/ — CI/CD configurations.
- observability/ — Monitoring, logging and tracing.
- security/ — Security configurations.
- scripts/ — Operational automation.
- tests/ — Automated testing.
- docs/ — Architecture, decisions and runbooks.

## Documentation

- [Project Requirements](docs/requirements.md)
- [Architecture Overview](docs/architecture/overview.md)
- [Architecture Decision Record](docs/decisions/001-architecture.md)

## Development Strategy

Local-first development with progressive cloud integration.

Cloud resources will only be provisioned after cost
and security considerations have been reviewed.

## Author

Damilola Ajayi
Cloud and DevOps Engineering
