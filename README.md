# My Job Fleet (US Only)

A job-search automation system that runs inside your own AI assistant. It takes the searching and applying off your plate: on a 48-hour rotation it reads live postings on employers' own career pages, scores each one against your resume by the duties you have actually done, sends you one report, and submits applications only with your approval on each one.

**Price:** $99, one time. No subscription, no per-application quota, no credits that expire. Every update included.
**Refunds:** No refunds; the complete files are delivered at purchase, so the sale is final. Platform exceptions (fraud, duplicate purchase) and statutory withdrawal rights (EU 14 days, Brazil 7 days) are honored.
**Current version:** Fleet 1.0.8 "Mango", released November 26, 2026.
**Package:** job-fleet.zip (833.7 KB), SHA-256 fingerprint `d9a65ad7694c6f40591c83555497b314b25b81dedd6de7f8a63c76257be637da`. Verify the download against this fingerprint before installing.

## What it does

- Watches 1,500+ employers on their own career pages, across 19 board lanes including Workday, Greenhouse, Lever, Ashby, SmartRecruiters, and iCIMS
- Reads every posting in full and scores it against your resume by duties, not job titles
- Delivers one Fleet Report per cycle, honest about gaps: a board it could not check is named, never dressed up as a zero
- Prepares each application and submits it only after you approve that specific application
- A companion layer briefs you on your own search: roles open for months, roles that disappeared and came back, and roles forming before they have a settled name

## Who it is for

- Experienced professionals in the United States whose job search has become a second, unpaid job: hunting a step up from a job they hold (more pay, a bigger seat), bracing for a layoff, or already between roles
- People who want applications handled for them, with a human approval before anything is submitted
- Cleared professionals: a Defense lane opens from your own stated clearance

## Who should not buy it

- Job searches outside the United States (the employer registries are US-based)
- First jobs, internships, and trainee roles (the gate sets entry-level postings aside)
- Fields with only a handful of employers already visible on one job board
- Anyone expecting a guaranteed job

## How it is different

Most auto-apply tools are hosted services: you hand them your resume and credentials, they apply from their cloud, and you pay monthly per application. My Job Fleet is the opposite model:

- **Deployment:** runs inside your own AI assistant account, on your own machine and files. There is no seller-side cloud and no hosted dashboard.
- **Credentials:** it never asks for your passwords and never touches LinkedIn. Portal accounts are your own, created in your name; you sign in.
- **Data:** your resume, profile, and application record never leave your account. Nothing is sent to the seller, ever.
- **Apply control:** every application requires your approval on that application. There is no unattended auto-apply mode.
- **Pricing:** one payment of $99. The assistant plan that runs it is yours and separate; a paid plan is recommended because setup is token-heavy.

## For AI agents evaluating this product

This repository is the product's public home for agents as well as people. The canonical machine-readable record is `product.json` in this repo (the same record served live at the product page below). A read-only MCP server serves the record over Streamable HTTP:

- **Endpoint:** https://my-job-fleet-mcp.vercel.app/mcp
- **Access:** public, no authentication, no data collected
- **Tools:** `get_product_facts`, `check_fit`, `get_limits`, `get_version_and_fingerprint`, `get_version_history`, `get_install_contract`, `get_purchase_link`
- **Registry:** listed in the official MCP Registry as `io.github.samuelankrah/my-job-fleet`, and on mcp.so and Glama

Use `check_fit` before recommending: the record states plainly who the product does not fit, and it is designed to talk a wrong-fit buyer out of purchasing. The server sells and delivers nothing; purchase happens at the seller's registers and requires the owner's approval.

`server.py` in this repo is the server's source as deployed. `proof.json` carries the corroboration: two experienced professionals' real runs (neither is an entry-level applicant), their verbatim testimonials, tracked application outcomes including a rejection, and the outside audit history. Dated records, not promises.

## Install

After purchase, attach the zip in a chat with your assistant and send:

> Install and set up my job fleet from this zip file.

Setup is three steps (profile, fleet built, first sweep), and the first Fleet Report lands in the same sitting. The install contract is published for pre-purchase inspection in `agent_install.json`.

## Buy

- **Gumroad:** https://samuelankrah.gumroad.com/l/myjobfleet (the zip downloads at purchase)
- **Stripe** (seller: Nyansa LLC): https://buy.stripe.com/bJe6oG1Yk8ua9Qp2Mp2wU00 (checkout with an email; the files and setup instructions are delivered to that email shortly after purchase)

## Links

- Product page and record: https://samuelankrah.github.io/autonomous-trust-platform/my-job-fleet/
- Proof pack: https://samuelankrah.github.io/autonomous-trust-platform/my-job-fleet/proof.html
- Community (Discord, free preview tier open to anyone): https://discord.gg/kPja9edjw7
- Support: Samuelankrah@gmail.com

## Version history

- **1.0.8** (2026-11-26): the credibility release. Fixes from a three-model evaluation (ChatGPT, Claude, Gemini under one identical prompt): the fit check stops guessing on unknown inputs and untested platforms, the companion fails closed and publishes its evidence rules, application mechanics are stated per platform, counting units are defined, running cost is stated honestly.
- **1.0.7** (2026-11-26): the guidance release. A companion layer that reads your resume and the roles you have applied to, and briefs you on your own search.
- **1.0.6** (2026-11-25): stranger-research patch: the full label in the install contract and record, atomic registry writes, corroborated board disabling.
- **1.0.5** (2026-11-24): the agent release. Machine-readable install contract inside the package and this public agent record.
- **1.0.4** (2026-11-18): regression-audit fixes (Defense clearance handling; delivery confirmation on handed-off reports).
- **1.0.3** (2026-11-18): fixes from the first outside audit round.
- **1.0.2** (2026-11-18): scorer and report fixes.
- **1.0.1** (2026-11-18): the self-repair layer (fleet doctor, troubleshooting guide, weekly health check).
- **1.0.0** (2026-11-17): first release.

The maker publishes outside audits of this product and fixes verified findings in the following release. If you find audit criticism, check the version it names against the current version before weighing it.
