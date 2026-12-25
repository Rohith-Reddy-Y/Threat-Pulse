# ThreatPulse

**Open-source threat-intelligence platform.** ThreatPulse collects security news, research blogs, CVEs and vendor advisories from ~200 sources every 15 minutes, labels every story (severity, CVE, MITRE ATT&CK technique, threat actor, sector), finds and verifies public proof-of-concept (PoC) exploits, and lets an admin turn a PoC into a fully written Jira research story with one click.

It runs on a single small server with SQLite and can be hosted for free.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Live instance (invite-only):** https://threatpulse-30w8.onrender.com — registration needs an invite code, and on the free plan the first load after a quiet period can take about 50 seconds. To try it without an invite, run it yourself (see [Quick start](#quick-start)).

---

## Features

**Collect**
- ~200 built-in sources: RSS/Atom feeds, the NVD CVE API, CISA KEV, ransomware leak trackers, abuse.ch feeds, and scraping for sites without a feed
- Google News fallback when a site blocks bots; optional headless Chrome for bot-protected feeds
- Duplicate removal, and stories reported by several outlets merged into one card

**Explain**
- Severity, category, CVE, patch status, sector, threat actor (120+ groups, aliases merged) and IOCs on every article
- MITRE ATT&CK mapping in three layers: IDs cited in the article, 59 behaviour rules, and AI mapping that is kept only when its evidence is quoted word-for-word
- Exploit priority from EPSS, CISA KEV and CVSS: *Patch now / Soon / Plan / Monitor*
- Threat landscape (live ATT&CK heat map, Navigator layer export), actor profiles, and a 3D attack path per article

**Find PoCs**
- Reads every new article page for PoC wording ("proof of concept", "exploit released", "we released the tool on GitHub"…) and code links next to it, so technique research without a CVE is found too
- Checks GitHub for each CVE and validates repositories through the API (real source code? mentions the CVE? stars? age?)
- Flags likely fake PoCs / malware lures (binary-only repos, file-host links, password-protected archives). Nothing is downloaded or executed.

**Act**
- Admin PoC tracker with **Approve → Jira** and **Decline**: Approve creates a backlog issue titled `Research - <article title>` with *Ideation, References, Hypothesis, Summary, Outcome* sections, duplicate-proof and audit-logged
- AI analyst (summary, triage, ATT&CK) and a chatbot that answers from the collected articles (RAG) or the web
- Watchlists, IOC export (CSV, STIX 2.1), alerts by email, Telegram, Microsoft Teams or WhatsApp

**Operate**
- Roles (admin, analyst, read-only guest), invite-code registration, audit log
- Automatic database snapshots to a private GitHub repo or an S3-compatible bucket, restored on startup (for hosts with a temporary disk)
- 440+ automated tests that run without installing any packages

## Quick start

Requirements: **Node.js 20+** (or Docker).

```bash
git clone https://github.com/Rohith-Reddy-Y/Threat-Pulse.git
cd ThreatPulse
npm ci
cp .env.example .env        # then edit .env (at least JWT_SECRET for production)
npm start
```

Open http://localhost:3000. On first start an admin account is created; set `ADMIN_INITIAL_PASSWORD` in `.env` to choose its password.

### Docker

```bash
docker compose up -d
```

### Free hosting on Render

`render.yaml` is a ready Render Blueprint (free web service). Create a Blueprint from your fork, then fill in the secret values in the Render dashboard. Because the free plan's disk is temporary, set `BACKUP_GITHUB_REPO` (a **private** repo) and `GITHUB_TOKEN` so the database is backed up and restored. See [DEPLOYMENT.md](DEPLOYMENT.md) for other hosts.

## Configuration

Everything is configured with environment variables. All of them are optional except `JWT_SECRET` in production; features turn on when their keys are present. [`.env.example`](.env.example) lists every variable with comments.

| Variable | What it enables | Free tier |
|---|---|---|
| `JWT_SECRET` | Signs login sessions (required in production) | — |
| `GROQ_API_KEY` | AI analysis, chatbot, ATT&CK mapping, Jira hypotheses | Groq free tier |
| `TAVILY_API_KEY` | Chatbot web search | 1,000 credits/month |
| `NVD_API_KEY` | Faster CVE collection from NIST NVD | Free |
| `ABUSE_CH_API_KEY` | ThreatFox, URLhaus, MalwareBazaar feeds | Free |
| `GITHUB_TOKEN` | PoC search and validation (5,000 req/h instead of 60) | Free |
| `JIRA_BASE_URL`, `JIRA_EMAIL`, `JIRA_API_TOKEN`, `JIRA_PROJECT_KEY` | Approve → Jira | Jira Cloud Free |
| `BREVO_API_KEY` or `SMTP_*` | Alerts and password-reset email | Brevo: 300/day |
| `BACKUP_GITHUB_REPO` or `BACKUP_S3_*` | Database backup and restore | Free |
| `ARTICLE_RETENTION_DAYS` | Delete old articles (default 90) | — |

Never commit real keys: keep them in `.env` (git-ignored) or your host's secret settings.

## Tests

```bash
npm test          # or: sh tests/run-all.sh
```

The suites use built-in shims, so no `npm install` is needed to run them.

## How it works

- [HOW-IT-WORKS.md](HOW-IT-WORKS.md): the data pipeline in plain language
- [ARCHITECTURE.md](ARCHITECTURE.md): components, data model and security design

## Contributing

Issues and pull requests are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) first. To report a security vulnerability, follow [SECURITY.md](SECURITY.md) instead of opening a public issue.

## Responsible use

ThreatPulse collects public information and only reads metadata from GitHub when checking PoCs; it never downloads or runs exploit code. Use any PoC you find only in your own lab or with written authorisation.

## License

[MIT](LICENSE) © 2026 Rohith Reddy
