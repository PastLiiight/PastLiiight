<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./banner-light.svg" />
  <img alt="Past Light — Deterministic developer tools, commercial data feeds, and launch engineering" src="./banner-dark.svg" width="100%" />
</picture>

Past Light builds deterministic engineering software: **7/7 live offline JetBrains Marketplace plugins** wired to a zero-port stdio MCP hub with **7 60fps launch films** and **5 free CI GitHub Actions**; **16 daily self-updating open-source public-data CLI & n8n starters** backed by **5 live commercial [Apify Store](https://apify.com/zhengheee) Actors and 40 live SEO example feeds**; and reproducible engineering audits and product launch films.

---

### Pinned — 7/7 Live JetBrains IDE Plugins, Zero-Port MCP Hub & 5 Free GitHub Actions

**Unified Zero-Port MCP Hub:** **[PastLiiight/local-precommit-mcp-gates](https://github.com/PastLiiight/local-precommit-mcp-gates)** [![CI](https://github.com/PastLiiight/local-precommit-mcp-gates/actions/workflows/ci.yml/badge.svg)](https://github.com/PastLiiight/local-precommit-mcp-gates/actions/workflows/ci.yml) [![Glama MCP](https://glama.ai/mcp/servers/@PastLiiight/local-precommit-mcp-gates/badge)](https://glama.ai/mcp/servers/@PastLiiight/local-precommit-mcp-gates) — Auto-discovers installed JetBrains plugins & bundled JBR across Windows, macOS, and Linux to connect **Claude Code, Cursor, Codex CLI, Windsurf, and Junie** to 7 offline zero-port `stdio` JVM analyzers with zero cloud uploads and zero open localhost TCP ports.

| Plugin | Local Scope & Zero-Port Stdio MCP | JetBrains Marketplace (7/7 Live) | Launch Film (60fps) | Free GitHub Action (PR Gate) |
| --- | --- | --- | --- | --- |
| **LogSieve** | Multi-GB crash log forensics, error cluster triage, and stack-trace extraction | [#37223 (Live)](https://plugins.jetbrains.com/plugin/37223-logsieve--large-log-error-triage--mcp) | [Watch (YouTube)](https://www.youtube.com/watch?v=ejzqolD0RlU) | Local IDE & MCP |
| **CycleCut** | Architecture dependency guard and minimal cycle cut-edge planner | [#37284 (Live)](https://plugins.jetbrains.com/plugin/37284-cyclecut--architecture-guard-cut-planner--mcp) | [Watch (YouTube)](https://www.youtube.com/watch?v=YXmmsEuvfoM) | Local IDE & MCP |
| **DiffVise** | Pre-commit AI patch audit: secret redaction, AI slopsquatting/supply-chain gate, RLS/auth bypass & silent-error guard | [#37455 (Live)](https://plugins.jetbrains.com/plugin/37455-diffvise--ai-patch-audit-supply-chain-gate--mcp) | [Watch (YouTube)](https://www.youtube.com/watch?v=TDcwnxmPoK0) | [diffvise-ai-patch-gate-action](https://github.com/PastLiiight/diffvise-ai-patch-gate-action) |
| **SchemaBrace** | Zero-downtime SQL migration lock gate (`ACCESS EXCLUSIVE`/`SHARE`), Expand-Contract rewrite planner & ORM N+1 guard | [#37458 (Live)](https://plugins.jetbrains.com/plugin/37458-schemabrace--zero-downtime-migration-lock-gate--mcp) | [Watch (YouTube)](https://www.youtube.com/watch?v=T1i6P1KLN_Y) | [schemabrace-migration-gate-action](https://github.com/PastLiiight/schemabrace-migration-gate-action) |
| **BurnValve** | Cloud FinOps & AI spend gate: runaway LLM loops missing `max_tokens`/timeouts & Terraform/K8s/Serverless cost bombs | [#37459 (Live)](https://plugins.jetbrains.com/plugin/37459-burnvalve--cloud-finops-ai-spend-gate--mcp) | [Watch (YouTube)](https://www.youtube.com/watch?v=sY5_yhCiVlw) | [burnvalve-finops-gate-action](https://github.com/PastLiiight/burnvalve-finops-gate-action) |
| **SpecCinch** | Structural Git `HEAD`-vs-staged breaking-change gate across OpenAPI 3, Protobuf/gRPC, GraphQL, AsyncAPI & TypeScript DTOs | [#37460 (Live)](https://plugins.jetbrains.com/plugin/37460-speccinch--api-contract-breaking-change-gate--mcp) | [Watch (YouTube)](https://www.youtube.com/watch?v=idO6ujGVofo) | [speccinch-contract-gate-action](https://github.com/PastLiiight/speccinch-contract-gate-action) |
| **PiiWeir** | PII / HIPAA / PCI-DSS / SOC 2 leak gate across logs, OpenTelemetry/Sentry spans, `toString()`, URL queries & Luhn PAN literals | [#37461 (Live)](https://plugins.jetbrains.com/plugin/37461-piiweir--pii-hipaa-pci-data-flow-leak-gate--mcp) | [Watch (YouTube)](https://www.youtube.com/watch?v=LLgh7fGPyW8) | [piiweir-compliance-gate-action](https://github.com/PastLiiight/piiweir-compliance-gate-action) |

---

### 16 Daily Self-Updating Open-Source Data Starters & 40 Live Apify SEO Example Feeds

Every repository ships a zero-dependency MIT Python 3 CLI, a ready-to-import 5-node n8n workflow JSON, and a daily GitHub Actions `LIVE-*.md` snapshot refreshed directly from official public endpoints. Feeds #1–#5 are live on Apify Store with **40 pre-configured public SEO example feeds** (8 vertical configurations per Actor).

#### 1. Wall Street, Capital Markets & KYB Intelligence

| Feed & Commercial Status | Open-Source Repo, Daily Live Index & n8n Template | CI |
| --- | --- | --- |
| **SEC Form D & 8-K Deal Feed** — [Apify Store](https://apify.com/zhengheee/sec-formd-8k-deal-feed) · [8 Live Examples](#40-live-apify-store-seo-example-feeds-8-per-actor) | **[sec-formd-8k-n8n-starter](https://github.com/PastLiiight/sec-formd-8k-n8n-starter)** · [LIVE-SEC-DEALS.md](https://github.com/PastLiiight/sec-formd-8k-n8n-starter/blob/main/LIVE-SEC-DEALS.md) · [n8n JSON](https://github.com/PastLiiight/sec-formd-8k-n8n-starter/blob/main/n8n-sec-deal-alert.json) | [![CI](https://github.com/PastLiiight/sec-formd-8k-n8n-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/PastLiiight/sec-formd-8k-n8n-starter/actions/workflows/ci.yml) |
| **SEC 13D/13G Activist & 13F Whale Diff** — `OSS & n8n Live · Apify Store Queued` | **[sec-13d-13f-whale-diff-starter](https://github.com/PastLiiight/sec-13d-13f-whale-diff-starter)** · [LIVE-WHALE-FILINGS.md](https://github.com/PastLiiight/sec-13d-13f-whale-diff-starter/blob/main/LIVE-WHALE-FILINGS.md) · [n8n JSON](https://github.com/PastLiiight/sec-13d-13f-whale-diff-starter/blob/main/n8n-sec-whale-alert.json) | [![CI](https://github.com/PastLiiight/sec-13d-13f-whale-diff-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/PastLiiight/sec-13d-13f-whale-diff-starter/actions/workflows/ci.yml) |
| **SEC Form 4 Insider Cluster Buys & Form 144** — `OSS & n8n Live · Apify Store Queued` | **[sec-form4-144-insider-diff-starter](https://github.com/PastLiiight/sec-form4-144-insider-diff-starter)** · [LIVE-INSIDER-SIGNALS.md](https://github.com/PastLiiight/sec-form4-144-insider-diff-starter/blob/main/LIVE-INSIDER-SIGNALS.md) · [n8n JSON](https://github.com/PastLiiight/sec-form4-144-insider-diff-starter/blob/main/n8n-sec-insider-alert.json) | [![CI](https://github.com/PastLiiight/sec-form4-144-insider-diff-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/PastLiiight/sec-form4-144-insider-diff-starter/actions/workflows/ci.yml) |
| **GLEIF LEI KYB & Corporate Ownership Risk** — `OSS & n8n Live · Apify Store Queued` | **[gleif-lei-kyb-n8n-starter](https://github.com/PastLiiight/gleif-lei-kyb-n8n-starter)** · [LIVE-GLEIF-KYB.md](https://github.com/PastLiiight/gleif-lei-kyb-n8n-starter/blob/main/LIVE-GLEIF-KYB.md) · [n8n JSON](https://github.com/PastLiiight/gleif-lei-kyb-n8n-starter/blob/main/n8n-gleif-kyb-alert.json) | [![CI](https://github.com/PastLiiight/gleif-lei-kyb-n8n-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/PastLiiight/gleif-lei-kyb-n8n-starter/actions/workflows/ci.yml) |

#### 2. Life Sciences, Biotech & Regulatory Suite

| Feed & Commercial Status | Open-Source Repo, Daily Live Index & n8n Template | CI |
| --- | --- | --- |
| **US FDA & EU Safety Gate Recalls** — [Apify Store](https://apify.com/zhengheee/us-eu-product-recall-warning-unified) · [8 Live Examples](#40-live-apify-store-seo-example-feeds-8-per-actor) | **[us-eu-recall-n8n-starter](https://github.com/PastLiiight/us-eu-recall-n8n-starter)** · [LIVE-RECALLS.md](https://github.com/PastLiiight/us-eu-recall-n8n-starter/blob/main/LIVE-RECALLS.md) · [n8n JSON](https://github.com/PastLiiight/us-eu-recall-n8n-starter/blob/main/n8n-recall-alert.json) | [![CI](https://github.com/PastLiiight/us-eu-recall-n8n-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/PastLiiight/us-eu-recall-n8n-starter/actions/workflows/ci.yml) |
| **ClinicalTrials.gov v2 Biotech Catalysts** — [Apify Store](https://apify.com/zhengheee/clinicaltrials-biotech-diff) · [8 Live Examples](#40-live-apify-store-seo-example-feeds-8-per-actor) | **[clinicaltrials-biotech-n8n-starter](https://github.com/PastLiiight/clinicaltrials-biotech-n8n-starter)** · [LIVE-BIOTECH-CATALYSTS.md](https://github.com/PastLiiight/clinicaltrials-biotech-n8n-starter/blob/main/LIVE-BIOTECH-CATALYSTS.md) · [n8n JSON](https://github.com/PastLiiight/clinicaltrials-biotech-n8n-starter/blob/main/n8n-biotech-catalyst-alert.json) | [![CI](https://github.com/PastLiiight/clinicaltrials-biotech-n8n-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/PastLiiight/clinicaltrials-biotech-n8n-starter/actions/workflows/ci.yml) |
| **FDA 510(k), PMA & Drugs@FDA Approvals** — `OSS & n8n Live · Apify Store Queued` | **[fda-approvals-n8n-starter](https://github.com/PastLiiight/fda-approvals-n8n-starter)** · [LIVE-FDA-APPROVALS.md](https://github.com/PastLiiight/fda-approvals-n8n-starter/blob/main/LIVE-FDA-APPROVALS.md) · [n8n JSON](https://github.com/PastLiiight/fda-approvals-n8n-starter/blob/main/n8n-fda-approvals-alert.json) | [![CI](https://github.com/PastLiiight/fda-approvals-n8n-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/PastLiiight/fda-approvals-n8n-starter/actions/workflows/ci.yml) |
| **PubMed Clinical Trials, Drugs & NIH Grants** — `OSS & n8n Live · Apify Store Queued` | **[pubmed-biomed-n8n-starter](https://github.com/PastLiiight/pubmed-biomed-n8n-starter)** · [LIVE-PUBMED-SIGNALS.md](https://github.com/PastLiiight/pubmed-biomed-n8n-starter/blob/main/LIVE-PUBMED-SIGNALS.md) · [n8n JSON](https://github.com/PastLiiight/pubmed-biomed-n8n-starter/blob/main/n8n-pubmed-biomed-alert.json) | [![CI](https://github.com/PastLiiight/pubmed-biomed-n8n-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/PastLiiight/pubmed-biomed-n8n-starter/actions/workflows/ci.yml) |

#### 3. Cloud, AI & AppSec Operations

| Feed & Commercial Status | Open-Source Repo, Daily Live Index & n8n Template | CI |
| --- | --- | --- |
| **SaaS, Cloud & AI API Pricing Diff** — [Apify Store](https://apify.com/zhengheee/saas-ai-pricing-diff) · [8 Live Examples](#40-live-apify-store-seo-example-feeds-8-per-actor) | **[ai-cloud-pricing-watch](https://github.com/PastLiiight/ai-cloud-pricing-watch)** · [LIVE-PRICING-INDEX.md](https://github.com/PastLiiight/ai-cloud-pricing-watch/blob/main/LIVE-PRICING-INDEX.md) · [n8n JSON](https://github.com/PastLiiight/ai-cloud-pricing-watch/blob/main/n8n-pricing-diff-alert.json) | [![CI](https://github.com/PastLiiight/ai-cloud-pricing-watch/actions/workflows/ci.yml/badge.svg)](https://github.com/PastLiiight/ai-cloud-pricing-watch/actions/workflows/ci.yml) |
| **CISA KEV, GitHub GHSA & EPSS Zero-Days** — `OSS & n8n Live · Apify Store Queued` | **[cisa-kev-ghsa-n8n-starter](https://github.com/PastLiiight/cisa-kev-ghsa-n8n-starter)** · [LIVE-KEV-GHSA.md](https://github.com/PastLiiight/cisa-kev-ghsa-n8n-starter/blob/main/LIVE-KEV-GHSA.md) · [n8n JSON](https://github.com/PastLiiight/cisa-kev-ghsa-n8n-starter/blob/main/n8n-kev-ghsa-alert.json) | [![CI](https://github.com/PastLiiight/cisa-kev-ghsa-n8n-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/PastLiiight/cisa-kev-ghsa-n8n-starter/actions/workflows/ci.yml) |
| **AI API & Cloud Live Outage / Failover Diff** — `OSS & n8n Live · Apify Store Queued` | **[ai-cloud-outage-diff-starter](https://github.com/PastLiiight/ai-cloud-outage-diff-starter)** · [LIVE-CLOUD-STATUS.md](https://github.com/PastLiiight/ai-cloud-outage-diff-starter/blob/main/LIVE-CLOUD-STATUS.md) · [n8n JSON](https://github.com/PastLiiight/ai-cloud-outage-diff-starter/blob/main/n8n-ai-cloud-outage-alert.json) | [![CI](https://github.com/PastLiiight/ai-cloud-outage-diff-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/PastLiiight/ai-cloud-outage-diff-starter/actions/workflows/ci.yml) |

#### 4. GovCon, Public Tenders, Grants & Federal Compliance

| Feed & Commercial Status | Open-Source Repo, Daily Live Index & n8n Template | CI |
| --- | --- | --- |
| **EU TED v3 & UK Find a Tender Diff** — [Apify Store](https://apify.com/zhengheee/eu-uk-public-tender-diff) · [8 Live Examples](#40-live-apify-store-seo-example-feeds-8-per-actor) | **[eu-uk-tender-mcp-n8n-starter](https://github.com/PastLiiight/eu-uk-tender-mcp-n8n-starter)** · [LIVE-TENDERS.md](https://github.com/PastLiiight/eu-uk-tender-mcp-n8n-starter/blob/main/LIVE-TENDERS.md) · [n8n JSON](https://github.com/PastLiiight/eu-uk-tender-mcp-n8n-starter/blob/main/n8n-tender-alert.json) | [![CI](https://github.com/PastLiiight/eu-uk-tender-mcp-n8n-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/PastLiiight/eu-uk-tender-mcp-n8n-starter/actions/workflows/ci.yml) |
| **US Federal Contract Awards & Recompete** — `OSS & n8n Live · Apify Store Queued` | **[us-govcon-awards-n8n-starter](https://github.com/PastLiiight/us-govcon-awards-n8n-starter)** · [LIVE-GOVCON-AWARDS.md](https://github.com/PastLiiight/us-govcon-awards-n8n-starter/blob/main/LIVE-GOVCON-AWARDS.md) · [n8n JSON](https://github.com/PastLiiight/us-govcon-awards-n8n-starter/blob/main/n8n-govcon-award-alert.json) | [![CI](https://github.com/PastLiiight/us-govcon-awards-n8n-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/PastLiiight/us-govcon-awards-n8n-starter/actions/workflows/ci.yml) |
| **US Federal Register Compliance Deadlines** — `OSS & n8n Live · Apify Store Queued` | **[us-reg-compliance-n8n-starter](https://github.com/PastLiiight/us-reg-compliance-n8n-starter)** · [LIVE-COMPLIANCE-DEADLINES.md](https://github.com/PastLiiight/us-reg-compliance-n8n-starter/blob/main/LIVE-COMPLIANCE-DEADLINES.md) · [n8n JSON](https://github.com/PastLiiight/us-reg-compliance-n8n-starter/blob/main/n8n-reg-compliance-alert.json) | [![CI](https://github.com/PastLiiight/us-reg-compliance-n8n-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/PastLiiight/us-reg-compliance-n8n-starter/actions/workflows/ci.yml) |
| **US Federal Grants & SBIR Funding** — `OSS & n8n Live · Apify Store Queued` | **[us-grants-funding-n8n-starter](https://github.com/PastLiiight/us-grants-funding-n8n-starter)** · [LIVE-FEDERAL-GRANTS.md](https://github.com/PastLiiight/us-grants-funding-n8n-starter/blob/main/LIVE-FEDERAL-GRANTS.md) · [n8n JSON](https://github.com/PastLiiight/us-grants-funding-n8n-starter/blob/main/n8n-grants-funding-alert.json) | [![CI](https://github.com/PastLiiight/us-grants-funding-n8n-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/PastLiiight/us-grants-funding-n8n-starter/actions/workflows/ci.yml) |
| **SAM.gov Active Federal RFPs & Set-Asides** — `OSS & n8n Live · Apify Store Queued` | **[sam-gov-contracts-n8n-starter](https://github.com/PastLiiight/sam-gov-contracts-n8n-starter)** · [LIVE-SAM-OPPORTUNITIES.md](https://github.com/PastLiiight/sam-gov-contracts-n8n-starter/blob/main/LIVE-SAM-OPPORTUNITIES.md) · [n8n JSON](https://github.com/PastLiiight/sam-gov-contracts-n8n-starter/blob/main/n8n-sam-contracts-alert.json) | [![CI](https://github.com/PastLiiight/sam-gov-contracts-n8n-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/PastLiiight/sam-gov-contracts-n8n-starter/actions/workflows/ci.yml) |

#### 40 Live Apify Store SEO Example Feeds (8 per Actor)

<details>
<summary>Expand all 40 pre-configured public Apify Store example tasks (1-click run & API endpoints)</summary>

- **SaaS, Cloud & AI API Pricing Diff (8):**
  [AI API Pricing](https://apify.com/zhengheee/saas-ai-pricing-diff/examples/ai-api-pricing-tracker-openai-anthropic) ·
  [LLM & Voice AI](https://apify.com/zhengheee/saas-ai-pricing-diff/examples/llm-api-token-pricing-diff-monitor) ·
  [Cloud & Database](https://apify.com/zhengheee/saas-ai-pricing-diff/examples/cloud-hosting-database-pricing-monitor) ·
  [DevTools & Automation](https://apify.com/zhengheee/saas-ai-pricing-diff/examples/devtools-automation-pricing-change-alerts) ·
  [Ecommerce & SaaS](https://apify.com/zhengheee/saas-ai-pricing-diff/examples/ecommerce-saas-enterprise-pricing-tracker) ·
  [AI Agent Coding Stack](https://apify.com/zhengheee/saas-ai-pricing-diff/examples/ai-agent-coding-stack-pricing-monitor) ·
  [Serverless & Payments](https://apify.com/zhengheee/saas-ai-pricing-diff/examples/serverless-edge-payments-api-pricing) ·
  [Observability & Ops](https://apify.com/zhengheee/saas-ai-pricing-diff/examples/observability-product-ops-saas-pricing)
- **EU TED v3 & UK Find a Tender Diff (8):**
  [General EU/UK Feed](https://apify.com/zhengheee/eu-uk-public-tender-diff/examples/eu-uk-public-tender-diff-task) ·
  [Cybersecurity & IT](https://apify.com/zhengheee/eu-uk-public-tender-diff/examples/eu-uk-cybersecurity-it-public-tenders) ·
  [Healthcare & MedTech](https://apify.com/zhengheee/eu-uk-public-tender-diff/examples/eu-uk-healthcare-medtech-tenders) ·
  [Cloud, AI & Digital Gov](https://apify.com/zhengheee/eu-uk-public-tender-diff/examples/eu-uk-cloud-ai-digital-gov-tenders) ·
  [Green Energy & CleanTech](https://apify.com/zhengheee/eu-uk-public-tender-diff/examples/eu-uk-green-energy-cleantech-tenders) ·
  [Defense & Aerospace](https://apify.com/zhengheee/eu-uk-public-tender-diff/examples/eu-uk-defense-aerospace-security-tenders) ·
  [Infrastructure & Transport](https://apify.com/zhengheee/eu-uk-public-tender-diff/examples/eu-uk-infrastructure-smart-transport-tenders) ·
  [Finance, Legal & Audit](https://apify.com/zhengheee/eu-uk-public-tender-diff/examples/eu-uk-finance-legal-consulting-tenders)
- **US FDA & EU Safety Gate Recalls & Warning Letters (8):**
  [Class I & Safety Gate](https://apify.com/zhengheee/us-eu-product-recall-warning-unified/examples/fda-class-1-recalls-warning-letters-feed) ·
  [Food & Allergen Class I](https://apify.com/zhengheee/us-eu-product-recall-warning-unified/examples/fda-food-allergen-class-1-recalls) ·
  [Medical Device Recalls](https://apify.com/zhengheee/us-eu-product-recall-warning-unified/examples/fda-medical-device-safety-recalls) ·
  [Pharma & Warning Letters](https://apify.com/zhengheee/us-eu-product-recall-warning-unified/examples/fda-pharma-supplement-warning-letters) ·
  [EU RAPEX Consumer](https://apify.com/zhengheee/us-eu-product-recall-warning-unified/examples/eu-safety-gate-consumer-product-recalls) ·
  [Rx & OTC Drug Recalls](https://apify.com/zhengheee/us-eu-product-recall-warning-unified/examples/fda-rx-otc-pharmaceutical-drug-recalls) ·
  [Supplements & Infant](https://apify.com/zhengheee/us-eu-product-recall-warning-unified/examples/fda-dietary-supplement-infant-safety-alerts) ·
  [EU Toys & Electronics](https://apify.com/zhengheee/us-eu-product-recall-warning-unified/examples/eu-safety-gate-toys-electronics-recalls)
- **SEC EDGAR Form D & 8-K Deal Feed (8):**
  [$1M+ Funded Startups](https://apify.com/zhengheee/sec-formd-8k-deal-feed/examples/newly-funded-us-startups-sec-form-d-leads) ·
  [US AI & SaaS Seed/A](https://apify.com/zhengheee/sec-formd-8k-deal-feed/examples/us-ai-saas-seed-series-a-form-d-leads) ·
  [Biotech & Healthcare](https://apify.com/zhengheee/sec-formd-8k-deal-feed/examples/us-biotech-healthcare-form-d-funding) ·
  [Real Estate Funds](https://apify.com/zhengheee/sec-formd-8k-deal-feed/examples/us-real-estate-fund-form-d-filings) ·
  [Public 8-K M&A & C-Suite](https://apify.com/zhengheee/sec-formd-8k-deal-feed/examples/us-public-company-8k-ma-executive-changes) ·
  [FinTech & Banking](https://apify.com/zhengheee/sec-formd-8k-deal-feed/examples/us-fintech-banking-insurance-form-d-leads) ·
  [Energy & Manufacturing](https://apify.com/zhengheee/sec-formd-8k-deal-feed/examples/us-energy-manufacturing-industrial-form-d) ·
  [New VC, Hedge & PE Funds](https://apify.com/zhengheee/sec-formd-8k-deal-feed/examples/us-new-vc-hedge-private-equity-funds-form-d)
- **ClinicalTrials.gov v2 Biotech Catalysts (8):**
  [All Phase 2/3 Catalysts](https://apify.com/zhengheee/clinicaltrials-biotech-diff/examples/phase-2-3-biotech-trial-catalysts-feed) ·
  [Oncology Phase 3](https://apify.com/zhengheee/clinicaltrials-biotech-diff/examples/oncology-phase-3-biotech-catalysts) ·
  [GLP-1 & Obesity](https://apify.com/zhengheee/clinicaltrials-biotech-diff/examples/glp1-obesity-metabolic-clinical-trials) ·
  [Gene Therapy & CRISPR](https://apify.com/zhengheee/clinicaltrials-biotech-diff/examples/rare-disease-gene-therapy-trial-readouts) ·
  [CNS & Neurology](https://apify.com/zhengheee/clinicaltrials-biotech-diff/examples/cns-neurology-phase-2-3-pharma-trials) ·
  [Immunology & Autoimmune](https://apify.com/zhengheee/clinicaltrials-biotech-diff/examples/immunology-autoimmune-phase-2-3-trials) ·
  [Cardiovascular & HF](https://apify.com/zhengheee/clinicaltrials-biotech-diff/examples/cardiovascular-heart-failure-biotech-trials) ·
  [Vaccines & Infectious](https://apify.com/zhengheee/clinicaltrials-biotech-diff/examples/vaccines-infectious-disease-trial-catalysts)

</details>

---

### Engineering Audits, Private Watchlists & Launch Films

- **Past Light Studio & Private Watchlists ($199/mo+):** [pastlight.dev](https://pastlight.dev/) — managed competitor pricing, SEC deal-flow/13F/insider, FDA/biotech/PubMed, recall, GLEIF KYB, GovCon/SAM/grants, and Federal Register briefings delivered to Slack, email, or webhook.
- **AI App Rescue & Production Hardening Audits:** [pastlight.dev/ai-rescue.html](https://pastlight.dev/ai-rescue.html) — deterministic security, RLS, dependency, and architecture rescue for AI-built codebases before production scale.
- **Deterministic ADA / WCAG Storefront Audits:** [pastlight.dev/ada-audit.html](https://pastlight.dev/ada-audit.html) — automated catalog accessibility verification with reproducible evidence reports.
- **PDF / WCAG Document Accessibility Remediation:** [pastlight.dev/pdf-accessibility.html](https://pastlight.dev/pdf-accessibility.html) — verifiable PDF/UA & WCAG compliance audits and remediation for public-sector and enterprise libraries.
- **Checkout Integrity & MAP Brand Enforcement:** [pastlight.dev/checkout-guard.html](https://pastlight.dev/checkout-guard.html) · [pastlight.dev/map-guard.html](https://pastlight.dev/map-guard.html)
- **Developer Product Launch Films:** [pastlight.dev/launch-film.html](https://pastlight.dev/launch-film.html) · YouTube [@PastLiiight](https://www.youtube.com/@PastLiiight)
