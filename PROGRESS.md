# Portfolio Implementation Progress

Last updated: 2026-12-04

This tracker distinguishes committed implementation from validation actually executed. The latest full GitHub Actions validation run **46014557514** completed successfully for commit **aa4dbd9fd3321571d2c1d213c3b94ed8feeb8257**. No AWS or Azure resources have been provisioned.

## Project status

| # | Project | Implementation committed | Validation evidence / remaining |
|---|---|---|---|
| 01 | AWS Terraform foundation | VPC, public/private subnets across two AZs, IGW, route tables, optional NAT, restricted default SG, optional CloudWatch VPC Flow Logs and scoped IAM | Terraform fmt, init and validate passed. Checkov passed. No AWS plan/apply or deployment. |
| 02 | FastAPI container | Health/readiness API, Prometheus metrics, non-root Docker image, dependency updates and healthcheck | **4 pytest tests passed** (one Starlette/httpx deprecation warning); route labels are bounded to route templates. Docker image build passed and Trivy found no unresolved HIGH/CRITICAL findings in the scanned image. |
| 03 | Kubernetes Helm | Deployment, Service, probes, resource controls and hardened pod security context | Helm lint and template rendering passed. No Kubernetes cluster deployment. |
| 04 | DevSecOps pipeline | Gitleaks, Checkov and Trivy image scanning | Gitleaks passed, Checkov passed across all Terraform projects, and Trivy container scan passed. |
| 05 | Observability | Prometheus, alert rules, Docker Compose, Grafana datasource/dashboard provisioning | Docker Compose config passed; API health/metrics, Prometheus scrape target and Grafana health integration checks passed. Alertmanager receivers and production hardening remain open. |
| 06 | Azure Sentinel detection | Failed-sign-in burst KQL, low-volume IP hunting KQL, synthetic fixture, detection matrix, analyst guidance and pytest contract/reference suite | **5 tests passed** locally and in GitHub Actions. These tests check KQL text contracts and equivalent reference logic; they do not compile or execute KQL. Live validation requires an authorized Sentinel workspace and synthetic Entra sign-in events. |
| 07 | Secure AI agent runtime | Planner protocol, OpenAI Responses API adapter, allowlisted tools, bounded execution, trace and function-call output handling | **8 pytest tests passed**, including mocked Responses API calls. No live model API call or side-effecting tools connected. |
| 08 | RAG knowledge assistant | Chunking, embedding/generator protocols, cosine retrieval, top-k context, source attribution and OpenAI adapters | **6 pytest tests passed**, including mocked embedding/generation API calls. The index remains in-memory; no persistent vector database or retrieval evaluation suite yet. |
| 09 | AWS serverless platform | API Gateway HTTP API, Lambda, DynamoDB, private VPC subnets, DynamoDB/Logs/X-Ray endpoints, KMS, VPC Flow Logs, X-Ray, concurrency limit, SQS DLQ and IAM authorization on explicit GET/POST routes | **5 Lambda handler tests passed**. Terraform fmt/init/validate passed and Checkov passed. No AWS plan/apply or deployment. |
| 10 | Azure Container Apps platform | Resource group, Log Analytics, Container Apps environment/app, ingress and bounded scaling via Terraform | Terraform fmt/init/validate passed. No Azure plan/apply or live endpoint test. |

## CI trigger hardening (2026-12-04)

Commit `21e56f7425fd3621e4efaa8cbe7b38e8cf51bc2f` updates `.github/workflows/final-validation.yml` so the full validation suite runs on pull requests targeting `main` and pushes to `main` when any of the six core portfolio projects (01-06) or the validation workflow changes. This closes the previous gap where core-project changes outside the Sentinel lab did not automatically trigger the full suite. The commit was pushed to `main` and the workflow file was fetched back from GitHub for verification. At the time this tracker was updated, no workflow run had yet been returned for this commit; therefore no new test result is claimed.

## Latest full validation evidence

GitHub Actions run **46014557514** completed successfully for commit **aa4dbd9fd3321571d2c1d213c3b94ed8feeb8257**:

- Documentation checks: passed.
- Sentinel KQL contract/reference suite: **5 passed**.
- FastAPI tests: **4 passed, 1 deprecation warning**.
- Secure agent tests: **8 passed**.
- RAG tests: **6 passed**.
- AWS Lambda handler tests: **5 passed**.
- Total Python tests: **28 passed, 1 warning**.
- Terraform formatting, initialization and validation: passed for AWS network foundation, AWS serverless and Azure Container Apps.
- Helm lint and template rendering: passed.
- Gitleaks secret scan: passed.
- Checkov IaC scan: passed across the repository's Terraform projects.
- Docker image build and Trivy scan: passed; no unresolved HIGH/CRITICAL findings.
- Observability integration: Docker Compose configuration, API health/metrics, Prometheus scrape and Grafana health all passed.

The Sentinel suite was also run locally from `projects/06-azure-sentinel-detection-lab`:

```bash
python -m pytest -q
# 5 passed in 0.03s
python -m compileall -q tests
# passed
python -m json.tool fixtures/signin-events.json
# passed
```

The local tests use synthetic identities under `example.invalid` and RFC 5737 documentation IP ranges only. No customer data or credentials are included.

## Pipeline controls

- `.github/workflows/final-validation.yml` supports manual `workflow_dispatch` and also runs on pushes to `main` that change the Sentinel lab or this workflow.
- `ci.yml` and `security.yml` remain manual-trigger only.
- The final validation workflow covers documentation, Python suites, Terraform fmt/init/validate, Helm, Gitleaks, Checkov, Trivy and Docker Compose integration, plus the Sentinel contract suite.
- GitHub Actions emitted a Node.js 20 deprecation notice for the current checkout/setup-python action versions. Update action major versions after reviewing compatibility.

## Remaining work before production claims

1. Validate Sentinel KQL with synthetic events in an authorized test workspace; confirm the live `SigninLogs` schema, run the queries, and capture analytics-rule evidence.
2. Deploy the Helm chart to a disposable Kubernetes cluster and capture real rollout evidence.
3. Add deployment workflows using AWS OIDC and Azure federated identity, with approval gates and teardown procedures.
4. Run reviewed AWS/Azure plans and live deployment tests only after explicit account and cost approval.
5. Add persistent vector storage, document ingestion/parsing and retrieval-quality evaluations to the RAG project.
6. Exercise the OpenAI agent/RAG adapters against a live API account only when an API key and budget are configured; current tests mock the HTTP API.
7. Add Alertmanager receivers, persistent observability volumes, TLS/authentication hardening and production dashboards.
8. For production Lambda deployment, switch code-signing policy from Warn to Enforce and sign the release artifact in a trusted pipeline.
9. Review the FastAPI test dependency warning and update GitHub Actions checkout/setup-python versions to remove the Node.js 20 deprecation notice.

## Environment and cost guardrails

The local execution container has Python 3.13.5 and pytest 9.0.2, but does not include Terraform, Helm or Docker. The new Sentinel suite was run locally; the full cross-project validation was run in GitHub Actions using Python 3.12 and the pinned tool versions. No billable AWS or Azure resources were created. NAT Gateways, KMS keys, CloudWatch ingestion/retention, DynamoDB, Log Analytics and Container Apps can incur charges. Cloud apply/deploy operations require explicit approval and cost review. Never commit credentials, tokens, Terraform state, kubeconfigs or customer data.


## 2026-12-06 — Homepage architecture layout correction

- Inspected the current `main` history, repository tree, open issues (none), and latest GitHub Pages workflow before editing. Latest pre-change commit was `ee5527a03ef7a465bd8ad3502d2828472673fdf7`; its Pages workflow run #10 completed successfully.
- Corrected the hero composition: the simplified architecture flow had been nested inside the terminal card, coupling two independent visual elements and contributing to narrow-screen layout pressure. It now renders as a separate, full-width companion immediately below the hero.
- Kept the diagram explicitly labelled as a simplified platform architecture; it is a conceptual summary, not a claim that every listed service participates in one deployed workload.
- Validation performed in this run: inspected the exact current HTML and performed guarded string-structure checks before committing. No browser/device screenshot test, Lighthouse audit, or full local build was run in this environment.
- Commit: `16442c1a8cd7fb1aaf558d777a998a561aa36718`.
- Pending: verify the new Pages workflow result and public URL after deployment; test at actual mobile/tablet viewports. No cloud resources were provisioned.


## 2026-12-07 — Visual project catalogue and detail pages

- Inspected latest main commits (HEAD before this increment: `11db7b1b5beed698b8b14f98c21ec8f8199b7463`), open issues (none), repository tree and recent Actions runs before editing.
- Added `projects.html`, a responsive catalogue for the six core engineering labs, plus six standalone detail pages under `project-pages/`. Each page includes a clearly labelled conceptual flow, verified implementation summary, reproducible commands, source/README links and explicit validation/cloud limitations.
- Updated homepage navigation and hero CTA to expose the project catalogue.
- Updated Pages workflow path filters so catalogue/detail page changes trigger deployment; previously the workflow only watched `index.html` and itself.
- Existing Pages workflow run `47656176034` succeeded for commit `16442c1a8cd7fb1aaf558d777a998a561aa36718`. That confirms the prior deployment workflow, not these newly added pages.
- No local browser/Lighthouse/device rendering test was available in this run. New HTML was generated from the six project READMEs inspected in this run; CI must validate publication after the workflow change.
- No cloud resources provisioned. The latest full project validation remains run `47353525202` (success) for commit `21e56f7425fd3621e4efaa8cbe7b38e8cf51bc2f`; it predates this website-only increment.

- Added all six detail-page URLs to `sitemap.xml`; the Pages workflow path filter now includes sitemap changes as well.
- Follow-up verification: GitHub API confirms the new catalogue, homepage navigation, Pages path filters, README and progress tracker are present on `main`. Pages runs triggered by this increment were still pending/in progress at the last poll; no successful deployment of the new catalogue is claimed yet. Direct public URL verification was blocked by DNS resolution failure in the execution container.
