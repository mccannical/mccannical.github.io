# Jesse McCann

**Staff Infrastructure Engineer - Cloud Platforms, Kubernetes & SRE**

Philadelphia, PA | jesse@mccannical.com | 818-403-8142
linkedin.com/in/jessemccann | github.com/mccannical | mccannical.com

---

## PROFESSIONAL SUMMARY

Fifteen years building and operating production infrastructure across regulated cloud platforms, a rocket company's mission systems, a national-security R&D lab, a pre-IPO hyperscale company, and multi-tenant Kubernetes environments. The throughline never changes: turn fragile, manual operations into deterministic automation, cut MTTR with better tooling, and help the engineers around me ship reliably. Multi-cloud (AWS, AWS GovCloud, GCP, GCP Assured Workloads), Kubernetes, OpenTofu/Terraform, Go/Python, FedRAMP Moderate & NIST 800-171; mentor to 10+ engineers.

## TECHNICAL SKILLS

- **Cloud & Orchestration:** AWS (Commercial & GovCloud), GCP (Commercial, Assured Workloads, GKE, Cloud Run, PSA/Andromeda), Kubernetes, ArgoCD, Docker, Linux
- **IaC, Languages & CI/CD:** OpenTofu / Terraform, Ansible, Python, Go, Bash, GitHub Actions, Cloud Build, GitLab CI
- **Data & Observability:** OpenSearch (Operator, Canonical Charmed/Juju, AWS, Aiven), Grafana / LGTM Stack, CloudWatch, Cloud Monitoring, Neo4j / CNCF Cartography
- **Security & Compliance:** FedRAMP Moderate, NIST 800-171, FIPS-compliant containers, Zero Trust, Microsoft Entra ID, Workload/Workforce Identity Federation (WIF), OIDC/SAML, least-privilege IAM, air-gapped deployments
- **AI & Platform Engineering:** Internal Developer Platforms (IDP), Vertex AI, Google ADK, multi-agent orchestration harnesses, MCP tooling

## PROFESSIONAL EXPERIENCE

### Site Reliability Engineer, DAS Cloud
**DTEX Systems - Greater Philadelphia | May 2024 - Present**

- Greenfielded the FedRAMP-aligned **GCP Assured Workloads** environment (hybrid Linux VM application tier + Kubernetes data plane) and operate multi-tenant DAS Cloud across four regulated environments: **AWS, AWS GovCloud, GCP, and GCP Assured Workloads**.
- Built end-to-end, zero-touch environment provisioning with **OpenTofu/Terraform, Ansible, Python, and Bash**, cutting new-customer deployments from days of manual setup to one command (~1 hour); automated app-to-data-plane connectivity across GCP Private Service Access (Andromeda internal networking mesh).
- Delivered production **GKE + OpenSearch Operator** and **Canonical Charmed/Juju OpenSearch** architectures alongside AWS/Aiven evaluations (Cluster Insights, UltraWarm/cold storage, in-place upgrades), and shipped **FIPS-compliant container builds** and a **Docker-packaged air-gapped installer** for restricted customer environments.
- Reduced MTTR by building custom **Python/TUI diagnostic dashboards** and automated log + GCP/AWS API scanners for rapid incident triage; led customer-impacting incident resolution across OpenSearch health, storage exhaustion, certificate expiry, and message-queue pressure.
- Closed critical **FedRAMP Moderate** controls (SSH hardening, key rotation, SAML protection for Nessus, scanner evidence, Salt/Zabbix remediation, GitLab CI/server upgrades) and hardened production IAM, multi-AZ RDS, immutable backups, and CloudWatch-to-Slack alerting.
- Defined Terraform module standards and facade patterns, split the SRE monorepo into independently managed repositories, automated local developer setups with Python and `mise`, and mentored/scaled the SRE team.

### Principal Infrastructure Consultant (Fractional)
**BlackLine - Greater Philadelphia | May 2025 - Present**

- Architected a standalone, **OpenTofu/Terraform-managed multi-tenant GCP platform** for AI and agent workloads - org/folder isolation, least-privilege IAM, GKE/ArgoCD GitOps foundations, reusable business-unit modules, and TTL-cleaned sandboxes.
- Built an **Internal Developer Platform (IDP)** governing Vertex AI, Google ADK, and Cloud Run workloads with **CNCF Cartography + Neo4j IAM blast-radius/access graphs**, Cloud Monitoring + Grafana/LGTM observability, automated posture/drift checks, and **keyless Microsoft Entra ID-to-GCP Workforce Identity Federation (WIF)** with OIDC replacing static credentials and legacy admin tiers.
- Designed reusable agentic engineering harnesses, MCP/skill libraries, and GitHub Actions/IaC release discipline (Terraform state migrations, semantic versioning, CI/CD pipelines) to standardize platform delivery.

### Sr. Cloud Systems Engineer / Technical Lead
**Confluent - Mountain View, CA | Nov 2020 - Apr 2024**

- Built and operated **Go and Python backend infrastructure services** on GCP Cloud Run (content-based email interception and routing) with GitHub + Cloud Build CI/CD, and maintained Terraform-managed GKE infrastructure.
- Led a multi-quarter global **Zero Trust VPN rollout (Palo Alto)** through pre-IPO and IPO growth, writing allow-list automation that enabled zero-disruption cutover across the global workforce.
- Evaluated a proposed GitHub EMU migration by building proof-of-concept analysis quantifying security posture and **Go codebase/module blast radius**; presented findings to InfoSec, TPM, and Engineering leadership to steer the company away from GitHub Enterprise.
- Scaled infrastructure team capabilities and mentored **10 engineers** through rapid pre-IPO to post-IPO growth.

### Staff System Engineer
**BlackLine - Woodland Hills, CA | Feb 2018 - Nov 2020**

- Migrated 4 Nutanix clusters, 30 servers, and 10 applications into audited GCP infrastructure using Python and Terraform; operated the Atlassian stack (3,000 users) in high availability and automated deployment, patching, and HRIS workflows (saving 10-15 hours/week).
- Mentored the systems engineering team and upskilled engineers on Git, DevOps workflows, Infrastructure as Code (Terraform), and GCP.

### Senior System Engineer to IT Manager
**Applied Minds - Burbank, CA | 2014 - 2018**

- National-security R&D lab spanning AI, cybersecurity, and systems engineering; led **NIST 800-171** compliance and a **99.99%-uptime AWS migration**.

### Senior Systems Engineer
**Virgin Galactic - Mojave, CA | 2012 - 2014**

- Multidisciplinary infrastructure across rockets, simulators, and mission systems in a high-consequence startup environment.

### Server Support Engineer
**Publix Super Markets - Lakeland, FL | 2007 - 2012**

- Operated high-availability, redundant enterprise Linux/Windows systems at scale.

## EDUCATION & CERTIFICATIONS

- AWS Certified Solutions Architect - Associate
- Technical Mentor, Princeton University
