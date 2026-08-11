# The Harness Gap: What Plaid Builds Next

An independent strategic product memo on AI platform strategy in fintech, using Plaid as a case study.

**Live site:** `https://vaibhavgedigeri.github.io/plaid-aifoundation-memo/` *(active once GitHub Pages is enabled — see below)*

---

## What this is

A two-page microsite: a scannable one-pager that gates a longer, section-by-section memo. The core argument is that foundation models are becoming table stakes across fintech, and the more durable moat is the "harness" around a model, the evaluation, orchestration, state management, and approval gates that let an AI agent act reliably and auditably in production, not just answer questions.

The memo uses Plaid's public 2026 AI strategy (its transaction and sequential foundation models, its Intelligent Finance product suite, and its own engineering writing) as the specific case, benchmarked against Mastercard, Stripe, MX, Bud, and Yodlee, and grounded in the current status of the CFPB's Section 1033 open banking rule.

## Structure

```
index.html              → one-pager (start here)
plaid_memo_full.html    → full memo, seven sections
README.md               → this file
```

## Why this exists

Written following a conversation with Plaid about a Staff Product Manager, AI Foundations role. It's offered here as a case study in platform thinking, not as an official Plaid document.

## A note on sourcing

Every specific claim about Plaid, its competitors, and the regulatory landscape is drawn from public sources current as of August 2026, primarily company blogs, press coverage, and regulatory filings, cited in prose throughout rather than footnoted. Figures attributed to a company (Plaid's own model performance numbers, for example) are that company's reported figures, not independently audited.

## Disclaimer

This is an independent analysis. It is not affiliated with, endorsed by, or produced on behalf of Plaid Inc. All company names, product names, and trademarks referenced belong to their respective owners.

## Author

Vaibhav Gedigeri
[LinkedIn](https://www.linkedin.com/in/vaibhavgedigeri) · vaig279@gmail.com

---

### Deployment

1. Upload `index.html`, `plaid_memo_full.html`, and this `README.md` to the repo root.
2. Settings → Pages → Deploy from branch → `main` → `/ (root)` → Save.
3. Wait ~60 seconds, then visit the Pages URL shown in Settings.
