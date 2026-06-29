# Credit Risk & Compliance Platform

**An AI-native risk operations platform.** It assesses every customer's credit, fraud, and
compliance risk across their full lifecycle — onboarding, ongoing operation, and enforcement —
assigns a risk tier and financial treatment automatically, and routes only genuine ambiguity to a
human. AI does the reading, scoring, triaging, and drafting at machine scale; humans keep judgment
over every consequential action.

> **Status:** Working end-to-end demo. Phases 1–4 are built and running — rules-based scoring,
> perpetual monitoring, a shadow ML model, and the full suite of AI capabilities (adverse-media
> analysis, AML triage, plain-English rule authoring, AI-drafted compliance artifacts, and case
> management). Built with Next.js, TypeScript, Postgres (Supabase), and the Claude API.

![Credit Risk & Compliance Platform — walkthrough](docs/demo.gif)

<sub>▶ Animated walkthrough. A higher-quality MP4 is in [`docs/demo.mp4`](docs/demo.mp4).</sub>

---

## The problem

Some businesses deliver value *before* they get paid — an Employer of Record pays employees before
invoicing the customer, a lender disburses principal, a SaaS vendor bills on net terms. Every such
customer is effectively borrowing, so each one is a credit decision. As volume scales across
customers and countries, manual underwriting and reactive controls don't keep up, and risk is often
caught only *after* the money is gone.

This platform spots risk early and applies the right financial protections automatically, while
keeping every consequential decision explainable and human-approved.

## The core idea: one engine, many businesses

The scoring **engine is general**; everything that differs between business models lives in a
swappable **business profile** (configuration, not code):

| Swappable part | Remote (EOR) | A lender | A B2B / SaaS vendor |
|---|---|---|---|
| What's at risk | Payroll paid before collection | Loan principal | Unpaid invoice (net terms) |
| Exposure formula | `monthly_payroll × collection_lag` | `principal × term` | `invoice_value × payment_terms` |
| Signals & weights | payroll velocity, footprint… | income, debt, bureau score | usage, billing behaviour |
| Treatments | reserve · limit · pre-payment | rate · decline · collateral | suspend · prepay · credit hold |

Re-targeting the platform at a new kind of business is a profile change — not an engineering
project. The demo ships **three profiles** (EOR, Lender, SaaS) and runs the *same* customers through
all three to show how the same business can be Low risk for one model and High for another.

## What it does

A continuous loop on every customer:

**verify → score → tier → treat → monitor**

1. **Verify** — KYB + sanctions/PEP/watchlist screening.
2. **Score** — a transparent, points-based risk score (0–100) from a configurable signal catalog.
3. **Tier** — Low / Medium / High, with compliance gates that override the score.
4. **Treat** — automatically size the reserve, credit limit, and payment timing.
5. **Monitor** — re-score continuously from live payment/behaviour telemetry; a healthy customer
   today can be in distress in six months.

## AI & ML capabilities

A full AI suite, each capability with a hard human-in-the-loop guardrail. The AI reads, scores,
triages, and drafts at machine scale; humans keep judgment over every consequential action.

- **Adverse-media intelligence** — Claude reads news and filings, resolves whether an article is
  really about *this* company (entity resolution kills the "wrong company, same name" false
  positive), then classifies and extracts financial-distress signals (layoffs, going-concern,
  down-rounds, litigation), weighted by severity × source-trust × recency-decay. The AI reads and
  extracts; a deterministic layer does the scoring, so the math stays auditable.
- **AML screening triage** — Claude pre-clears obvious false-positive sanctions/PEP/watchlist name
  matches (the "different company, same name" problem) using jurisdiction, sector, and entity
  attributes — the named false-positive-reduction KPI. Tuned with asymmetric risk so it *never*
  clears a true hit.
- **Plain-English rule authoring** — an analyst writes a rule in plain English; Claude compiles it
  into an executable, versioned rule with a plain-language readback and a simulated portfolio-impact
  preview before activation. Ops extends the system without engineering.
- **AI-drafted compliance artifacts** — SARs and case summaries auto-drafted from the actual case
  evidence, every claim cited to its source, with "[not in record]" instead of fabrication. The
  human reviews, edits, and files; the AI never files.
- **Agentic case assist** — for a flagged case, an AI agent gathers the evidence (decision, signals,
  screening hits, anomalies, adverse media) and assembles the recommendation packet for the analyst,
  cutting review time.
- **Baseline-relative anomaly detection** — every customer is scored against *their own* normal, so
  behavioural drift ("always paid day 3, now day 20") trips even when no fixed threshold fires; and
  multi-signal combinations escalate when no single signal would.
- **Shadow ML risk model** — a learned model scores alongside the transparent rules
  (champion/challenger) with a live agreement rate, on the path to graduated automation — without
  ever silently making a real decision.

## Architecture (high level)

Event-driven: things happen (a customer onboards, a payment slips, a news article appears), each
emits an event, and the relevant subsystem re-scores.

```
External sources ─▶ Signal ingestion ─▶ Signal store ─▶ Scoring engine (rules + shadow model)
                                                              │
        Audit & governance ◀─ Monitoring ◀─ Enforcement ◀─ Decisioning engine
                                                  │               │
                                                  └─▶ Case management (human review)
```

Every subsystem is config-driven and exposes its decisions **with reason codes** — so every outcome
is explainable and audit-ready. An append-only audit log records every decision, screening result,
anomaly, rule change, and analyst action.

## The screens

A clean, fintech-grade admin console:

- **Portfolio** — every customer scored, tiered, and routed; live business-profile switcher.
- **Monitoring** — early-warning watchlist and anomalies from live telemetry.
- **Cases** — the analyst review queue, with AI-drafted recommendations and accept/override/escalate.
- **Rules** — author, preview-impact, and manage rules in plain English.
- **Model** — the shadow ML model vs the rules, with an agreement rate.
- **Compare** — the same customers across all three business profiles.
- **Customer detail** — full score breakdown with per-signal drill-down, AML screening, and
  adverse-media evidence.

## Screenshots

**Customer detail** — score breakdown with per-signal drill-down, AML screening, and adverse-media evidence:

![Customer detail](docs/screenshots/customer-detail.png)

**AI-drafted Suspicious Activity Report** — drafted from the case evidence, every claim cited to its source, "[not in record]" instead of fabrication; a human reviews and files:

![AI-drafted SAR](docs/screenshots/case-sar.png)

**Plain-English rule authoring** — write a rule in English, see the compiled logic and a simulated portfolio impact, then approve:

![Rule authoring](docs/screenshots/rules.png)

**Case queue** — everything routed to a human, with AI-drafted recommendations:

![Case queue](docs/screenshots/cases.png)

**Perpetual monitoring** — early-warning watchlist and anomalies from live telemetry:

![Monitoring](docs/screenshots/monitoring.png)

**One engine, three business profiles** — the same customers under EOR, Lender, and SaaS; different tiers, no code change:

![Compare profiles](docs/screenshots/compare.png)

## Tech stack

- **Next.js + React + TypeScript** — full-stack app, server components, API routes.
- **Tailwind CSS** — design-token-driven UI.
- **PostgreSQL (Supabase)** — cloud database, migrations, append-only audit log.
- **Claude API (Anthropic)** — the AI triage, classification, extraction, rule compilation, and
  drafting.

## Governance & safety by design

- **Rules are the floor and the fallback** — the transparent, points-based scorer is always the
  baseline; the learned model runs in shadow.
- **Human-in-the-loop on consequential actions** — AI recommends, drafts, and triages; a human
  approves anything that files a report, rejects a customer, or moves money controls.
- **Explainability everywhere** — reason codes and source citations on every output.
- **Auditability** — an immutable, append-only decision log; overrides require justification.

## Why it's defensible (the moat)

Risk and compliance is a domain where most AI can't actually ship: black-box models can't pass an
audit, and manual teams can't scale. The defensibility comes from doing both at once.

- **Defensible by design.** A transparent rules floor + an immutable, append-only audit log + model
  governance (versioning, champion/challenger, reason codes on every decision) make every automated
  outcome reconstructable and explainable to a regulator. That is what lets AI operate inside a
  regulated money-flow at all — most competitors can't.
- **A compounding data flywheel.** Every decision, outcome, and per-customer behavioural baseline is
  proprietary training signal. The model sharpens, more segments earn graduated automation, and the
  automation rate rises *without* raising losses — a gap that widens with volume.
- **One engine, many credit models.** The same core serves an EOR, a lender, or a SaaS vendor through
  a config profile — expanding the addressable market without re-engineering, and making each new
  vertical cheaper than the last.
- **Embedded in the money flow.** Wired into billing, treasury, and collections, and the system of
  record for *why* every decision was made — switching cost is high once it is running.
- **The human–AI split is the unlock.** Competitors either stay manual (and don't scale) or go
  black-box (and can't pass audit). Doing the reading, scoring, triaging, and drafting at machine
  scale *while* keeping human judgment on every consequential action is what cuts manual review and
  false positives and stays defensible.

## Roadmap

- **Graduated automation** — promote model-made decisions only in segments where the model provably
  matches or beats the rules, segment by segment, with human sign-off and full reversibility.

---

## About

A portfolio project exploring AI-native risk operations: the design, the scoring/decisioning engine,
the compliance workflows, and the human-in-the-loop AI. The full source lives in a private
repository; happy to walk through it or share access on request.
