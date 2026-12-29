# Payment API — DORA Metrics Lab

A simulated Payments API repository structured with Conventional Commits, Semantic Versioning tags, and Architecture Decision Records (ADRs) to practice tracking and measuring **DORA (DevOps Research and Assessment) metrics**.

---

## Architectural Flow Diagram

```mermaid
flowchart LR
    subgraph Row1 [1. Local Development & Tagging]
        direction LR
        A[Local Workspace<br/>~/labs/dora-metrics] -->|git commit| B(Local Git Repo<br/>main branch)
        B -->|git tag -a| C{Release & Incident<br/>Milestones}
    end

    subgraph Row2 [2. Metrics, ADR & Remote Sync]
        direction LR
        D[DORA Analytics<br/>CFR: 25%] -->|Document| E[ADR 0001<br/>Trunk-Based Dev]
        E -->|git push| F[(GitHub Remote<br/>DORA-METRICS)]
    end

    C -->|Shell Metrics| D
```

    
```

---

## Jobs Done

* **Repository Initialization:** Created the local project workspace (`~/labs/dora-metrics`), initialized a Git repository on the `main` branch, and created the initial `README.md`.
* **Simulated Feature Releases:** Delivered three iterative feature milestones (`card payments`, `refund`, and `webhooks`) using `VERSION` file updates and Conventional Commits (`feat:`).
* **Production Tagging:** Created annotated Semantic Versioning release tags (`v1.0.0`, `v1.1.0`, `v1.2.0`) to mark production deployments.
* **Incident & Hotfix Simulation:** Simulated a production bug (`incident INC-12`), applied a hotfix (`fix: refund rounding`), and deployed patch tag `v1.1.1`.
* **DORA Metrics Calculation:** Computed deployment frequency (`4` deploys), lead time in minutes, and change failure rate (`25%`) directly from Git history and tags.
* **Architecture Decision Record (ADR):** Documented `ADR 0001` adopting trunk-based development to reduce lead time and change failure rate.
* **Remote Repository Sync:** Connected the local repository to GitHub (`Berenice2425/DORA-METRICS.git`) and pushed the commit history to `origin/main`.

---

## Commands Executed & Execution Screenshots

### 1. Workspace & Repository Setup
```bash
mkdir -p ~/labs/dora-metrics && cd ~/labs/dora-metrics
git init -q -b main
printf "# Payment API\n" > README.md && git add . && git commit -qm "chore: initial commit"
```
**Diag 1: Workspace Initialization & Initial Commit**
![Diag 1: Workspace Initialization](docs/images/diag-1.png)

---

### 2. Feature Releases & Hotfix Simulation
```bash
# v1.0.0 — Card Payments
printf "v1\n" > VERSION && git add . && git commit -qm "feat: card payments"
git tag -a v1.0.0 -m "deploy to production"

# v1.1.0 — Refunds
printf "v1.1\n" > VERSION && git add . && git commit -qm "feat: refund"
git tag -a v1.1.0 -m "deploy to production"

# v1.1.1 — Production Incident Hotfix
printf "v1.1.1\n" > VERSION && git add . && git commit -qm "fix: refund rounding (incident INC-12)"
git tag -a v1.1.1 -m "hotfix deploy"

# v1.2.0 — Webhooks
printf "v1.2\n" > VERSION && git add . && git commit -m "feat: webhooks"
git tag -a v1.2.0 -m "deploy to production"
```
**Diag 2: Release v1.0.0 (`card payments`) & v1.1.0 (`refund`)**
![Diag 2: Release v1.0.0 and v1.1.0](docs/images/diag-2.png)

**Diag 3: Hotfix v1.1.1 (`INC-12`), Release v1.2.0 (`webhooks`), & Tag Verification**
![Diag 3: Hotfix v1.1.1 and Release v1.2.0](docs/images/diag-3.png)

---

### 3. DORA Metrics & Architecture Decision Record (ADR)
```bash
# Calculate total deployments and failed deployments (incidents)
echo "deploys=\((git tag \vert{} wc -l) failed=\)(git log --oneline | grep -c incident)"

# Calculate Change Failure Rate (CFR)
echo "change_failure_rate=\$(( 100 * \((git log --oneline \vert{} grep -c incident) /\)(git tag | wc -l) ))%"

# Create ADR 0001
mkdir -p docs/adr && cat > docs/adr/0001-trunk-based-development.md << 'INNER_EOF'
# 1. Adopt trunk-based development

Status: Accepted · Date: 2026-10-14

## Context
Change failure rate is 25% and lead time is several days because features wait on long-lived branches.

## Decision
Merge small changes to main at least daily behind feature flags; every merge runs CI and can deploy.

## Consequences
+ Smaller batches, faster feedback, lower risk per deploy.
- Needs good test coverage and feature-flag hygiene.
INNER_EOF
```
**Diag 4: DORA Metrics Output & ADR 0001 Creation**
![Diag 4: DORA Metrics and ADR 0001](docs/images/diag-4.png)

---

### 4. Commit ADR & Push to GitHub
```bash
git add docs && git commit -qm "docs: ADR 0001 trunk-based development"
git remote add origin https://github.com
git push -u origin main
```
**Diag 5: Committing ADR 0001 & Pushing to GitHub**
![Diag 5: Pushing to GitHub](docs/images/diag-5.png)
