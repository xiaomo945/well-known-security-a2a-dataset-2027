# 2027 Q1 B2B AI & SaaS `.well-known/` Security & A2A Agent Discovery Dataset (`n = 200`)

> **About UseAITools.me**: UseAITools.me is an independent B2B AI tool directory, software TCO calculator hub, and GEO/MCP readiness benchmark publisher (https://useaitools.me). It is not affiliated with use.ai or any AI-chat subscription aggregator.


**Canonical Research Report**: [UseAITools.me Study #15](https://useaitools.me/blog/b2b-ai-saas-well-known-security-a2a-agent-audit-2027/)
**Free Diagnostic Tools**: [`llms.txt` Generator](https://useaitools.me/tools/llms-txt-generator/) | [B2B GEO AI Search ROI Calculator](https://useaitools.me/tools/b2b-geo-ai-search-roi-calculator/) | [AI Startup GEO Leaderboard](https://useaitools.me/leaderboard/)
**License**: MIT | **Audit Window**: `2026-12-26T10:19:56.613Z` to `2026-12-26T10:20:42.935Z`

![2027 Q1 B2B AI and SaaS .well-known Security and A2A Agent Discovery Audit](charts/study15-200-well-known-security-a2a-2027.svg)

## Key Empirical Findings (`n = 200` Live HTTP-200 B2B AI & SaaS Domains)

| Discovery / Security Metric | Count | Share (`n = 200`) |
|---|---:|---:|
| Valid, unexpired RFC 9116 `/.well-known/security.txt` | 57 / 200 | **28.5%** |
| Published `security.txt` omitting mandatory `Expires:` field | 9 / 200 | **4.5%** |
| Expired `security.txt` in production | 2 / 200 | **1.0%** |
| Valid Google A2A Agent Card (`agent-card.json`: 14, `agent.json`: 3) | 16 / 200 | **8.0%** |
| Valid RFC 9728 `/.well-known/oauth-protected-resource` JSON | 21 / 200 | **10.5%** |
| Valid root `/.well-known/openid-configuration` JSON | 12 / 200 | **6.0%** |
| Returns HTTP 200 HTML Soft-404 on >=1 `.well-known/` URI | 11 / 200 | **5.5%** |
| Enforces `Strict-Transport-Security` (HSTS) | 171 / 200 | **85.5%** |
| Enforces `Content-Security-Policy` (CSP) | 108 / 200 | **54.0%** |

## Cohort Breakdown (`n = 200`)

| Cohort | Audited | Valid Current `security.txt` | `.well-known/` Soft-404 | Valid A2A JSON | Valid RFC 9728 JSON | Avg Gap Score |
|---|---:|---:|---:|---:|---:|---:|
| **B2B SaaS** | 42 | 45.2% (19) | 7.1% (3) | 4.8% (2) | 11.9% (5) | **47.1** |
| **Dev & AI API** | 42 | 26.2% (11) | 2.4% (1) | 26.2% (11) | 9.5% (4) | **53.3** |
| **YC AI Startup** | 41 | 9.8% (4) | 12.2% (5) | 4.9% (2) | 7.3% (3) | **66.2** |
| **Enterprise SaaS** | 39 | 20.5% (8) | 0% (0) | 0% (0) | 7.7% (3) | **57.8** |
| **MCP & AI Infra** | 27 | 40.7% (11) | 7.4% (2) | 3.7% (1) | 14.8% (4) | **53.1** |
| **AI Pricing SaaS** | 9 | 44.4% (4) | 0% (0) | 0% (0) | 22.2% (2) | **43.9** |

## Repository Structure

- `data/study15_200_well_known_security_a2a_sanitized.csv`: Full 200-row sanitized dataset (zero PII, zero email addresses).
- `charts/study15-200-well-known-security-a2a-2027.svg`: Standalone 960x520 SVG chart for journalism and editorial embedding.
- `schema/dataset-jsonld.json`: Schema.org `Dataset` + `DataDownload` JSON-LD metadata.
- `datapackage.json` & `CITATION.cff`: Frictionless Data and academic citation manifests.

### Empirical Research: 2027 B2B AI SaaS Status Page & Incident Platform Wars (#41)
- **Full Empirical Report**: [2027 B2B AI SaaS Status Page & Incident Platform Audit](https://useaitools.me/blog/b2b-ai-saas-status-page-incident-platform-wars-2027/) (Atlassian Statuspage leads at 51 domains vs incident.io at 33 and Better Stack at 10, while 81.4% of YC AI startups lack a public `status.*` endpoint)
