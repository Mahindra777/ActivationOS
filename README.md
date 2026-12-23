# ActivationOS

**An onboarding risk tool for B2B SaaS customer success teams.**

ActivationOS answers one question for a SaaS business: *which new customers are stuck in onboarding, why, and what should we do about it before they churn?*

🔗 **[Open the live app](https://claude.ai/artifact/A7cPqLQmexFtN7YAG3vcvT)** — loads with 260 sample accounts, no setup required.

![status](https://img.shields.io/badge/status-portfolio%20project-blue) ![data](https://img.shields.io/badge/data-synthetic-lightgrey) ![stack](https://img.shields.io/badge/stack-HTML%2FJS-informational)

---

## The problem

Most B2B SaaS companies lose a meaningful share of new customers in the first 30–90 days — not because the product is bad, but because the customer never reached the point where it became part of their workflow. Small customer success (CS) teams usually catch this late, if at all, because:

- Activation signals are scattered across the product, the CRM, and support tickets.
- Enterprise-grade tools (Gainsight, ChurnZero, Vitally) are built for teams with a data analyst and a six-figure budget.
- Without a clear "why," a CSM can see an account is unhappy but not know what to do about it.

ActivationOS is a lightweight, transparent alternative aimed at that underserved segment: **mid-market B2B SaaS companies with 1–5 CSMs and no dedicated analyst.**

## What it does

| Tab | What you see |
|---|---|
| **Overview** | An activation funnel across four onboarding milestones, the single biggest drop-off point, and an auto-generated insight (e.g. *"accounts without an integration by day 14 activate at half the rate"*). |
| **At-risk accounts** | Every account scored 0–100, tiered (Critical / At-risk / Watch / Healthy), with the specific reasons it was flagged and a recommended next action with an owner and SLA. One click drafts a personalized outreach email or WhatsApp message. |
| **Playbook & ROI** | Adjustable assumptions (risk threshold, churn probability, save rate, cost per intervention) that recompute recoverable ARR and return on the playbook live. The full signal → owner → action table and a plain-language explanation of the scoring rules. |

You can explore it with the built-in synthetic dataset, or upload your own CSV of accounts (see [`data/`](./data)) — everything runs client-side; no data leaves your browser.

## Why this design

- **Rule-based, not a black box.** The health score is a transparent weighted formula (see [`docs/case-study.md`](./docs/case-study.md#how-the-score-works)), not a trained model. A CSM can see *exactly* why an account was flagged, which matters more for adoption than a marginally more accurate model nobody trusts.
- **Decision-first, not dashboard-first.** Every flagged account comes with an owner, a deadline, and a drafted message — the point is to shorten the time from "insight" to "action."
- **Built for a real constraint.** Assumes no analyst, no data warehouse, and a CSM team that needs to act same-day — hence CSV upload instead of a complex integration layer.

## Repo structure

```
activationos/
├── app/
│   └── index.html          # The full app — open directly in any browser, no build step
├── data/
│   ├── generate_sample_data.py   # Regenerates the synthetic dataset (documented assumptions)
│   └── sample_accounts.csv       # 260-row sample, ready to upload into the app
├── docs/
│   └── case-study.md       # One-page problem → diagnosis → recommendation → impact writeup
└── README.md
```

## Run it locally

No build, no dependencies — it's a single static HTML file.

```bash
git clone https://github.com/<your-username>/activationos.git
cd activationos
open app/index.html        # macOS
# or: xdg-open app/index.html   (Linux)
# or: just double-click it on Windows
```

## Try it with your own data

The app accepts a CSV with these columns (see the in-app "CSV format" button for a template):

```
name,arr,days_since_signup,setup,integration,invite,workflow,logins_7d,tickets,days_inactive
```

`setup` / `integration` / `invite` / `workflow` are 1 (done) or 0 (not done) for each onboarding milestone — swap in whatever milestones match your own product.

## What's synthetic here, and what isn't

The sample dataset is **generated**, not real customer data (see [`data/generate_sample_data.py`](./data/generate_sample_data.py) for the exact logic and every assumption). The scoring weights, SLAs, and ROI assumptions in the Playbook tab are starting points I'd expect to recalibrate against real churn data in a live deployment — that recalibration is the natural "next step" for this project, and I've written it up as such in the case study.

## Roadmap (if this were a real product)

- [ ] Replace rule-based scoring with a model trained on historical activation/churn outcomes, keeping the rule-based version as an explainable fallback
- [ ] Native integrations (product analytics + CRM) instead of CSV upload
- [ ] Slack/Teams alerting instead of in-app only
- [ ] Cohort trends over time, not just a point-in-time snapshot

## Background

Built as a product/strategy portfolio project spanning product management, strategy, operations, analytics, and front-end engineering. Full writeup: [`docs/case-study.md`](./docs/case-study.md).

## License

MIT — see [LICENSE](./LICENSE). Use, fork, or adapt freely.
