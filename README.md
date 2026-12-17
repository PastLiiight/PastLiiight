<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./banner-light.svg" />
  <img alt="Past Light — Deterministic developer tools, commercial data feeds, and launch engineering" src="./banner-dark.svg" width="100%" />
</picture>

Past Light builds deterministic engineering software: offline JetBrains IDE security, architecture, and database safety plugins with zero-port stdio MCP servers; an **11-for-11** vertical matrix of zero-proxy commercial data feeds on Apify Store paired with daily self-updating open-source CLI/n8n starters; and reproducible engineering audits and product launch films.

---

### JetBrains IDE Plugin Family — 100% Local, Offline & Zero-Port Stdio MCP

| Plugin | Local Scope & Agent MCP | Marketplace / Hub |
| --- | --- | --- |
| **LogSieve** | Large-file log error clustering, root-cause triage, and local MCP server for JetBrains IDEs | [JetBrains Marketplace #37223](https://plugins.jetbrains.com/plugin/37223-logsieve--large-log-error-triage--mcp) |
| **CycleCut** | Architecture dependency guard, minimal cycle cut-edge planner, and local MCP server | [JetBrains Marketplace #37284](https://plugins.jetbrains.com/plugin/37284-cyclecut--architecture-guard-cut-planner--mcp) |
| **DiffVise** | Pre-commit AI patch audit: secret leak redaction, AI slopsquatting/supply-chain guard, SQL/RLS bypass check, silent-error detector, and zero-port stdio MCP | [JetBrains Vendor Hub](https://plugins.jetbrains.com/vendor/past-light) · [pastlight.dev](https://pastlight.dev/) |
| **SchemaBrace** | Zero-downtime SQL migration lock gate (Flyway, Liquibase, Prisma, Supabase, Alembic, Rails), Expand-Contract rewrite planner, ORM N+1 guard, and zero-port stdio MCP | [JetBrains Vendor Hub](https://plugins.jetbrains.com/vendor/past-light) · [pastlight.dev](https://pastlight.dev/) |

---

### 11-for-11 Vertical Industry Data & Automation Matrix (Apify Store + Daily Auto-Updated OSS Starters)

Every vertical pairs a hosted, 128 MB zero-proxy [Apify Store Actor](https://apify.com/zhengheee) (MCP & n8n/Clay/Make ready) with a zero-dependency MIT Python CLI, a 5-node n8n alert template, and a daily scheduled GitHub Actions `LIVE-*.md` index.

#### 1. Wall Street & FinTech Intelligence

| Commercial Feed (Apify Store) | Open-Source CLI, n8n Template & Daily Live Index | CI |
| --- | --- | --- |
| **[sec-formd-8k-deal-feed](https://apify.com/zhengheee/sec-formd-8k-deal-feed)** — SEC EDGAR Form D operating startup raises (pooled funds filtered) & Form 8-K material events | **[sec-formd-8k-n8n-starter](https://github.com/PastLiiight/sec-formd-8k-n8n-starter)** · [LIVE-SEC-DEALS.md](https://github.com/PastLiiight/sec-formd-8k-n8n-starter/blob/main/LIVE-SEC-DEALS.md) | [![CI](https://github.com/PastLiiight/sec-formd-8k-n8n-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/PastLiiight/sec-formd-8k-n8n-starter/actions/workflows/ci.yml) |
| **[sec-13d-13f-whale-diff](https://apify.com/zhengheee/sec-13d-13f-whale-diff)** — Schedule 13D/13G activist stakes & Form 13F-HR institutional holdings diffs | **[sec-13d-13f-whale-diff-starter](https://github.com/PastLiiight/sec-13d-13f-whale-diff-starter)** · [LIVE-WHALE-FILINGS.md](https://github.com/PastLiiight/sec-13d-13f-whale-diff-starter/blob/main/LIVE-WHALE-FILINGS.md) | [![CI](https://github.com/PastLiiight/sec-13d-13f-whale-diff-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/PastLiiight/sec-13d-13f-whale-diff-starter/actions/workflows/ci.yml) |

#### 2. Life Sciences & Regulatory Trilogy

| Commercial Feed (Apify Store) | Open-Source CLI, n8n Template & Daily Live Index | CI |
| --- | --- | --- |
| **[us-eu-product-recall-warning-unified](https://apify.com/zhengheee/us-eu-product-recall-warning-unified)** — US openFDA (Food/Drug/Device), FDA Warning Letters & EU Safety Gate recalls | **[us-eu-recall-n8n-starter](https://github.com/PastLiiight/us-eu-recall-n8n-starter)** · [LIVE-RECALLS.md](https://github.com/PastLiiight/us-eu-recall-n8n-starter/blob/main/LIVE-RECALLS.md) | [![CI](https://github.com/PastLiiight/us-eu-recall-n8n-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/PastLiiight/us-eu-recall-n8n-starter/actions/workflows/ci.yml) |
| **[clinicaltrials-biotech-diff](https://apify.com/zhengheee/clinicaltrials-biotech-diff)** — ClinicalTrials.gov v2 Phase 2/3 biotech catalysts, completions, readouts & trial halts | **[clinicaltrials-biotech-n8n-starter](https://github.com/PastLiiight/clinicaltrials-biotech-n8n-starter)** · [LIVE-BIOTECH-CATALYSTS.md](https://github.com/PastLiiight/clinicaltrials-biotech-n8n-starter/blob/main/LIVE-BIOTECH-CATALYSTS.md) | [![CI](https://github.com/PastLiiight/clinicaltrials-biotech-n8n-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/PastLiiight/clinicaltrials-biotech-n8n-starter/actions/workflows/ci.yml) |
| **[fda-approvals-clearances-diff](https://apify.com/zhengheee/fda-approvals-clearances-diff)** — FDA 510(k) clearances, Class III PMA approvals & Drugs@FDA NDA/BLA/ANDA decisions | **[fda-approvals-n8n-starter](https://github.com/PastLiiight/fda-approvals-n8n-starter)** · [LIVE-FDA-APPROVALS.md](https://github.com/PastLiiight/fda-approvals-n8n-starter/blob/main/LIVE-FDA-APPROVALS.md) | [![CI](https://github.com/PastLiiight/fda-approvals-n8n-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/PastLiiight/fda-approvals-n8n-starter/actions/workflows/ci.yml) |

#### 3. Cloud, AI & AppSec Ops

| Commercial Feed (Apify Store) | Open-Source CLI, n8n Template & Daily Live Index | CI |
| --- | --- | --- |
| **[saas-ai-pricing-diff](https://apify.com/zhengheee/saas-ai-pricing-diff)** — Deterministic SHA-256 pricing baselines & unified diffs across 25+ AI API, cloud & SaaS vendors | **[ai-cloud-pricing-watch](https://github.com/PastLiiight/ai-cloud-pricing-watch)** · [LIVE-PRICING-INDEX.md](https://github.com/PastLiiight/ai-cloud-pricing-watch/blob/main/LIVE-PRICING-INDEX.md) | [![CI](https://github.com/PastLiiight/ai-cloud-pricing-watch/actions/workflows/ci.yml/badge.svg)](https://github.com/PastLiiight/ai-cloud-pricing-watch/actions/workflows/ci.yml) |
| **[cisa-kev-ghsa-cve-diff](https://apify.com/zhengheee/cisa-kev-ghsa-cve-diff)** — Cross-correlated CISA KEV zero-days, GitHub GHSA advisories & live FIRST.org EPSS | **[cisa-kev-ghsa-n8n-starter](https://github.com/PastLiiight/cisa-kev-ghsa-n8n-starter)** · [LIVE-KEV-GHSA.md](https://github.com/PastLiiight/cisa-kev-ghsa-n8n-starter/blob/main/LIVE-KEV-GHSA.md) | [![CI](https://github.com/PastLiiight/cisa-kev-ghsa-n8n-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/PastLiiight/cisa-kev-ghsa-n8n-starter/actions/workflows/ci.yml) |
| **[ai-cloud-outage-diff](https://apify.com/zhengheee/ai-cloud-outage-diff)** — Live AI API & cloud status incidents, degradations, and failover triggers across major providers | **[ai-cloud-outage-diff-starter](https://github.com/PastLiiight/ai-cloud-outage-diff-starter)** · [LIVE-CLOUD-STATUS.md](https://github.com/PastLiiight/ai-cloud-outage-diff-starter/blob/main/LIVE-CLOUD-STATUS.md) | [![CI](https://github.com/PastLiiight/ai-cloud-outage-diff-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/PastLiiight/ai-cloud-outage-diff-starter/actions/workflows/ci.yml) |

#### 4. GovCon, Tenders & Federal Compliance

| Commercial Feed (Apify Store) | Open-Source CLI, n8n Template & Daily Live Index | CI |
| --- | --- | --- |
| **[eu-uk-public-tender-diff](https://apify.com/zhengheee/eu-uk-public-tender-diff)** — Official EU TED v3 & UK Find a Tender OCDS procurement notices & corrigenda diffs | **[eu-uk-tender-mcp-n8n-starter](https://github.com/PastLiiight/eu-uk-tender-mcp-n8n-starter)** · [LIVE-TENDERS.md](https://github.com/PastLiiight/eu-uk-tender-mcp-n8n-starter/blob/main/LIVE-TENDERS.md) | [![CI](https://github.com/PastLiiight/eu-uk-tender-mcp-n8n-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/PastLiiight/eu-uk-tender-mcp-n8n-starter/actions/workflows/ci.yml) |
| **[us-govcon-awards-diff](https://apify.com/zhengheee/us-govcon-awards-diff)** — USAspending.gov federal contract awards, NAICS targeting & recompete window radar | **[us-govcon-awards-n8n-starter](https://github.com/PastLiiight/us-govcon-awards-n8n-starter)** · [LIVE-GOVCON-AWARDS.md](https://github.com/PastLiiight/us-govcon-awards-n8n-starter/blob/main/LIVE-GOVCON-AWARDS.md) | [![CI](https://github.com/PastLiiight/us-govcon-awards-n8n-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/PastLiiight/us-govcon-awards-n8n-starter/actions/workflows/ci.yml) |
| **[us-reg-compliance-diff](https://apify.com/zhengheee/us-reg-compliance-diff)** — U.S. Federal Register significant final rules, proposed rules & compliance deadline tracker | **[us-reg-compliance-n8n-starter](https://github.com/PastLiiight/us-reg-compliance-n8n-starter)** · [LIVE-COMPLIANCE-DEADLINES.md](https://github.com/PastLiiight/us-reg-compliance-n8n-starter/blob/main/LIVE-COMPLIANCE-DEADLINES.md) | [![CI](https://github.com/PastLiiight/us-reg-compliance-n8n-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/PastLiiight/us-reg-compliance-n8n-starter/actions/workflows/ci.yml) |

---

### Engineering Audits, Private Watchlists & Launch Films

- **Past Light Studio & Private Watchlists ($199/mo+):** [pastlight.dev](https://pastlight.dev/) — managed competitor pricing, SEC deal-flow/13F, FDA/biotech, recall, GovCon, and Federal Register compliance briefings delivered to Slack, email, or webhook.
- **AI App Rescue & Production Hardening Audits:** [pastlight.dev/ai-rescue.html](https://pastlight.dev/ai-rescue.html) — deterministic security, RLS, dependency, and architecture rescue for AI-built codebases before production scale.
- **Deterministic ADA / WCAG Storefront Audits:** [pastlight.dev/ada-audit.html](https://pastlight.dev/ada-audit.html) — automated catalog accessibility verification with reproducible evidence reports.
- **PDF / WCAG Document Accessibility Remediation:** [pastlight.dev/pdf-accessibility.html](https://pastlight.dev/pdf-accessibility.html) — verifiable PDF/UA & WCAG compliance audits and remediation for public-sector and enterprise libraries.
- **Checkout Integrity & MAP Brand Enforcement:** [pastlight.dev/checkout-guard.html](https://pastlight.dev/checkout-guard.html) · [pastlight.dev/map-guard.html](https://pastlight.dev/map-guard.html)
- **Developer Product Launch Films:** [pastlight.dev/launch-film.html](https://pastlight.dev/launch-film.html) · YouTube [@PastLiiight](https://www.youtube.com/@PastLiiight)
