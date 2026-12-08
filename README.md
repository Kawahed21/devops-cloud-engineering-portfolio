# Khan Abdul Wahed
### Senior DevOps Engineer · AWS · Azure · Terraform · Platform Engineering

A practical portfolio of **4 years of professional DevOps experience**, production cloud engineering case studies, and hands-on platform engineering projects.

[![Portfolio](https://img.shields.io/badge/Portfolio-Visit%20website-72e6f3?style=for-the-badge)](https://kawahed21.github.io/devops-cloud-engineering-portfolio/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/abdul-wahed-khan-20037824a)
[![GitHub](https://img.shields.io/badge/GitHub-Kawahed21-181717?style=for-the-badge&logo=github)](https://github.com/Kawahed21)

---

## Quick navigation

| Resource | Description |
|---|---|
| [Live portfolio](https://kawahed21.github.io/devops-cloud-engineering-portfolio/) | Professional profile, experience, skills and featured work |
| [Project catalogue](https://kawahed21.github.io/devops-cloud-engineering-portfolio/projects.html) | Six hands-on DevOps project pages |
| [Production case studies](case-studies.html) | Detailed production initiatives and architecture |
| [Web resume](resume.html) | Browser-friendly resume |
| [LinkedIn](https://www.linkedin.com/in/abdul-wahed-khan-20037824a) | Professional profile |
| [GitHub profile](https://github.com/Kawahed21) | Source repositories |

## Professional profile

Senior DevOps Engineer with four years of professional experience designing, automating, securing and operating production cloud infrastructure across AWS and Azure. Core areas include Terraform, ECS/Fargate, Docker, CI/CD, database modernisation, cloud security, observability and GenAI infrastructure.

## Professional experience

| Company | Role | Period |
|---|---|---|
| **Aecor Digital** | Senior DevOps Engineer | March 2024 – Present |
| **XcelTec Interactive Pvt. Ltd.** | DevOps Engineer | December 2022 – March 2024 |

The public experience timeline intentionally presents these two employers and a four-year professional-experience positioning.

## Hands-on project labs

Explore the [visual project catalogue](projects.html) or open an individual project:

| # | Project | Focus | Project detail |
|---:|---|---|---|
| 01 | AWS Terraform Foundation | VPC, networking, subnets, routing, NAT and IAM | [Open project](project-pages/aws-terraform-foundation.html) |
| 02 | Python FastAPI Microservice | Containerised API, Docker and health checks | [Open project](project-pages/fastapi-container.html) |
| 03 | Kubernetes Helm Platform | Helm chart, Kubernetes workloads and probes | [Open project](project-pages/kubernetes-helm.html) |
| 04 | DevSecOps CI Pipeline | Security scanning and CI quality gates | [Open project](project-pages/devsecops-pipeline.html) |
| 05 | Prometheus & Grafana Observability | Metrics, dashboards and alerting | [Open project](project-pages/prometheus-grafana.html) |
| 06 | Azure Sentinel Detection Lab | KQL detections and security investigation | [Open project](project-pages/azure-sentinel-kql.html) |

**Source code:** Implementation, configuration, tests and project documentation are organised under the [`projects/`](projects/) directory.

## Production projects documented

The [production case-study collection](case-studies.html) documents work and major initiatives across Aecor Digital and XcelTec Interactive:

1. Multi-client GenAI NL-to-SQL platform and agent engineering.
2. RDS MySQL 8.0 → 8.4 modernisation, legacy MySQL 5.7 → 8.4 upgrade and Keycloak PostgreSQL 17 consolidation.
3. FleetMaster and JobMaster PHP platform migrations, website migration and dedicated JobMaster VPC.
4. Fleet Insights NestJS microservice and ECS Fargate microservices.
5. Terraform multi-account foundations, resource import, S3 remote state and assumed-role deployments.
6. PHP2Shell incident response, ISO 27001 infrastructure governance and security remediation.
7. Teleport UAT access, SSM-only production access, WAF, IAM, malware scanning and S3 MFA Delete.
8. CI/CD security gates using GitHub Actions, CodeBuild, Jenkins, SonarQube and Gitleaks.
9. Observability, Grafana, Fluent Bit, CloudWatch alerting, disaster recovery and telematics investigation.
10. AWS cost optimisation, Reserved Instance analysis, S3 Glacier Deep Archive and resource cleanup.
11. AWS Transfer Family SFTP onboarding and Paperclip AI deployment.
12. Azure Magento/Laravel hosting, Truffle Restaurant POS SaaS, SVP Ship Management SaaS and Zimbra mail infrastructure.

## Selected production outcomes

| Outcome | Result |
|---|---|
| RDS modernisation | 25 production MySQL instances modernised from 8.0 to 8.4 |
| Database cutovers | 17 production switchovers completed without client-facing disruption |
| GenAI platform | Reusable Terraform foundations supporting six enterprise clients; production deployment serves three clients |
| Fleet platform | Seven application servers rebuilt for 70 FleetMaster client sites |
| Observability | 16 Amazon Managed Grafana dashboards delivered |
| CI/CD | Deployment time reduced by 50% at XcelTec |
| FinOps | AWS spend reduced by 20% at XcelTec |

## Technical capabilities

| Domain | Technologies |
|---|---|
| Cloud | AWS, Microsoft Azure |
| Infrastructure as Code | Terraform, CloudFormation |
| Containers & platforms | Docker, ECS, Fargate, EKS, Kubernetes, Helm |
| CI/CD | GitHub Actions, Jenkins, GitLab CI/CD, Azure DevOps, CodeBuild, CodePipeline |
| Security | IAM, WAF, GuardDuty, CloudTrail, Trivy, Semgrep, Gitleaks, OWASP ZAP, ISO 27001 |
| Observability | CloudWatch, Prometheus, Grafana, New Relic, Fluent Bit |
| Data platforms | RDS MySQL, PostgreSQL, Redis, OpenSearch, Redshift, Glue, Athena, DynamoDB |
| Automation | Bash, Python/boto3, PowerShell |
| GenAI | Amazon Bedrock, Claude, Titan Embeddings, RAG, OpenSearch vector search, pgvector |

## Evidence, scope and integrity

- Professional experience is presented as four years across Aecor Digital and XcelTec Interactive.
- Production claims are based on the supplied professional experience record.
- Architecture diagrams are simplified and anonymised; they do not expose customer infrastructure details.
- Savings opportunities are labelled as identified or potential and are not presented as realised savings unless explicitly stated.
- Hands-on repository labs are not represented as customer production deployments.
- No customer credentials, account identifiers, secrets or private data belong in this repository.

## Repository structure

```text
.
├── .github/workflows/       # CI, security and GitHub Pages workflows
├── docs/                    # Portfolio and security documentation
├── project-pages/           # Individual visual project pages
├── projects/                # Source code, infrastructure and tests
├── case-studies.html        # Production engineering case studies
├── projects.html            # Hands-on project catalogue
├── resume.html              # Web resume
├── index.html               # Main portfolio homepage
└── README.md                # This document
```

## Run and validate project labs

Each project directory contains its own README with prerequisites and project-specific validation commands. Begin with the project documentation before running infrastructure commands.

**Cloud-cost safety:** Some Terraform examples may create billable resources when applied. Review the plan, region, resource sizing and estimated costs before running `terraform apply`. No cloud deployment is implied by the presence of source code in this repository.

## License

MIT. See [LICENSE](LICENSE).
