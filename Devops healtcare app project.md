# Sr. DevOps Engineer — Take-Home Assessment

**Format:** Weekend assignment
**Estimated effort:
Submission:** GitHub / GitLab / Azure Repos public link + README + optional 5-min Loom

\---

## Context

healthcare-focused SaaS platform operating across **Azure and GCP**. We are HITRUST-aligned, run a modern AI-augmented SDLC, and ship via **Azure DevOps and GitHub Actions** pipelines with strong DevSecOps controls.

You are joining as a **Sr. DevOps Engineer**. This assignment evaluates your ability to build a small but production-grade slice of cloud infrastructure that demonstrates judgment across **IaC, Kubernetes / Cloud Run, CI/CD, DevSecOps, HITRUST controls, and AI-assisted automation**.

This assignment is intentionally open-ended. We are evaluating your **design judgment** and **security posture**, not just whether the code runs.

\---

## Scenario

You are asked to deploy a **Python FastAPI application** that connects to a **PostgreSQL database**. The application handles **healthcare-adjacent data**, so HITRUST / HIPAA-style controls are mandatory — not optional.

You must build the platform that hosts it, the pipeline that ships it, and the security controls that protect it.

\---

## Mandatory Deliverables

### Part 1 — Infrastructure as Code (Terraform) 

### 

### Provision the following on **either Azure OR GCP** (your choice — pick the one you know best). Bonus credit for doing **both clouds with shared module patterns**.

1. **Network:** VPC / VNet with public + private subnets across 2 zones
2. **Compute:** Choose ONE

   * **Option A (GCP):** Cloud Run service deployed privately + VPC connector to reach the DB
   * **Option B (Azure):** AKS cluster with autoscaling node pool, Workload Identity enabled, private API endpoint
3. **Database:** Managed PostgreSQL (Cloud SQL OR Azure PostgreSQL Flexible Server)

   * Private IP only — no public access
   * SSL enforced
4. **Secrets:** GCP Secret Manager OR Azure Key Vault, holding the DB password
5. **Registry:** Artifact Registry OR Azure Container Registry
6. **Identity:** Workload Identity Federation for cloud-to-cloud auth — **no static service account keys anywhere**

**Code requirements:**

* Reusable Terraform modules (e.g., `modules/network`, `modules/compute`, `modules/database`)
* Remote state backend with locking (GCS or Azure blob lease)
* Provider + Terraform version pinning
* Variables per environment (`dev`, `prod`) — no hardcoded values
* Outputs for service URL, DB connection string (sensitive)
* No secrets in `.tf` files or in Git

\---

### Part 2 — Application Deployment 

### 

### Deploy the FastAPI app to your chosen compute target.

**If you chose Cloud Run (GCP):**

* Build and push image to Artifact Registry
* Deploy as private Cloud Run service with min instances = 0, max = 5
* App reads DB credentials from Secret Manager via Workload Identity (NO env-var secrets)
* VPC connector configured to reach private Cloud SQL
* Custom domain + HTTPS via Cloud Load Balancer (or document the steps)

**If you chose AKS (Azure):**

* Build and push image to ACR
* Deploy via **Helm chart you authored** (no public charts)
* App reads DB credentials from Key Vault via CSI driver + Workload Identity (NO Kubernetes Secrets in Git)
* Liveness + readiness probes configured
* HPA at 70% CPU target
* NetworkPolicy restricting egress to DB + DNS only
* Ingress with HTTPS (cert-manager + Let's Encrypt OR App Gateway)

\---

### Part 3 — CI/CD Pipeline 



Build pipelines on **Azure DevOps OR GitHub Actions** (your choice — bonus for building one of each).

**Pipeline requirements:**

1. Triggers on PR + push to `main`
2. Stages: **lint → unit test → SAST → build → container scan → push image → deploy to dev → manual approval → deploy to prod**
3. Image tagged with Git SHA + semver
4. **OIDC / Workload Identity Federation** for cloud auth — no PATs or service account keys stored as pipeline secrets
5. **DevSecOps gates** (all in pipeline, blocking on critical findings):

   * SAST: SonarQube OR CodeQL OR Snyk Code
   * Dependency scan: Snyk OR Dependabot
   * Container scan: Trivy OR Snyk Container OR Microsoft Defender for Containers
   * IaC scan: Checkov OR tfsec OR Trivy IaC
   * Secret scan: gitleaks OR trufflehog
6. Manual approval gate before prod
7. Rollback strategy documented (and ideally implemented)

Include a **screenshot of a successful pipeline run** in the README.

\---

### Part 4 — HITRUST / Security Controls 

Map your design to HITRUST r2 control categories. In your README, explicitly answer:

1. **Access Control (HITRUST 01):** How is least-privilege enforced? Where is RBAC defined?
2. **Audit Logging (HITRUST 06):** What gets logged, where, and for how long? (Cloud Audit Logs, Log Analytics, etc.)
3. **Encryption (HITRUST 10):** At rest? In transit? Key management?
4. **Configuration Management (HITRUST 09):** How is drift detected? How are manual changes prevented?
5. **Vulnerability Management (HITRUST 10):** How are CVEs in containers + dependencies caught and resolved?
6. **Network Security (HITRUST 08):** How is the DB protected from public access? Service-to-service controls?
7. **Secrets Management (HITRUST 10):** Where do secrets live? How are they rotated?

Don't write essays — bullet points and references to your actual code are better than vague compliance talk.

\---

### Part 5 — AI-Augmented Automation 

&#x20;uses AI throughout our SDLC. Show us at least **one** AI-driven automation in your submission. Pick ONE:

* **AI-assisted code review:** Add a GitHub Actions / ADO step that calls Claude / GPT / Copilot to review the PR diff and post comments
* **AI-driven RCA:** A script that takes a Kubernetes / Cloud Run error log and uses an LLM to summarize the issue + suggest fixes
* **AI-augmented infra docs:** Use an LLM (in your local workflow) to generate Terraform documentation from your modules — include the prompt you used and the generated output
* **AI-assisted IaC:** Use Copilot / Claude / Cursor to scaffold your Terraform — document one specific decision the AI got wrong and how you corrected it
* **Your own creative idea** — pitch it in the README

Be **honest about what AI generated vs what you wrote**. We use AI heavily; we want to see how you collaborate with it, not whether you can hide it.

\---

### Part 6 — Documentation (README) 

A single `README.md` at the repo root with:

1. **Architecture diagram** (Mermaid / ASCII / image)
2. **How to deploy** — exact commands, in order, working
3. **Design decisions** — explicitly answer:

   * Why this cloud (Azure or GCP)?
   * Why Cloud Run vs AKS (or vice versa)?
   * Why Workload Identity Federation over static keys?
   * HITRUST control mapping (cross-reference Part 4)
   * Where did AI help, where did it not?
4. **What you would improve given more time** — show prioritization
5. **Known limitations** — what's stubbed, what's skipped, why







## Rules

1. **Use AI tools liberally — we expect it.** Copilot, Claude, ChatGPT, Cursor, etc. Be transparent about what you generated vs wrote. We will ask follow-ups, so you must understand everything you submit.
2. **No cloud bill required.** Trial credits, `terraform plan` outputs, `kind` / `minikube` for K8s, or local mocks are all fine. Show your work via plan output + screenshots if you can't apply.

\---

## Submission Format

* A **public GitHub / GitLab / Azure Repos link**
* A **single README.md** at the repo root

\---

\---

## Optional Starter App

To reduce setup friction, the candidate may use this minimal FastAPI app:

```python
# main.py
from fastapi import FastAPI
import os
import asyncpg

app = FastAPI()

@app.get("/health")
async def health():
    return {"status": "ok"}

@app.get("/db-check")
async def db\\\\\\\_check():
    conn = await asyncpg.connect(os.environ\\\\\\\["DATABASE\\\\\\\_URL"])
    version = await conn.fetchval("SELECT version()")
    await conn.close()
    return {"db\\\\\\\_version": version}
```

```dockerfile
# Dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
CMD \\\\\\\["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

```
# requirements.txt
fastapi==0.115.0
uvicorn==0.30.0
asyncpg==0.29.0
```

\---

\---

