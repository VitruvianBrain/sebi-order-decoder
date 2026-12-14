# SEBI Order Decoder — an AI skill for Indian market filings

[![license](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)
[![standard](https://img.shields.io/badge/standard-source%20first-111111)](./documentation/the-standard.md)
[![docs](https://img.shields.io/badge/docs-documentation%2F-0EA5E9)](./documentation/quickstart.md)

> **Turn a long SEBI enforcement order into a plain story: status first, timeline, how it was caught, penalty table, lesson — no advice.**

Generic chat invents numbers, buries red flags, and drifts into soft advice. This skill locks the agent to: **official document only → cite every figure → weak points first → no verdict.**

**Author:** Abhilash Rathod — trade surveillance and compliance, NISM PGDM (Securities Markets) · [abhilashrathod.com](https://abhilashrathod.com)

---

## About

**SEBI Order Decoder** is an [Agent Skill](https://github.com/vercel-labs/skills) that turns a long **SEBI enforcement order** (adjudication, WTM, settlement, interim) into a plain, structured story a non-lawyer can follow.

### Problem it solves
Generic summaries mix interim and final facts, drop paragraph cites, call people “guilty” beyond the order’s wording, or skip whether the order can go to SAT (including settlement orders under SEBI Act s.15JB(4)).

### What this repo is
- One runnable skill: [`skills/sebi-order-decoder/SKILL.md`](./skills/sebi-order-decoder/SKILL.md)
- Fixed output order: **status first** → five-line story → timeline → how SEBI caught it → rule → penalty/settlement table → defences → lesson (retail / intermediary / compliance) → educational disclaimer
- Worked example on a public order under [`examples/`](./examples/)
- Shared Market Skills rules in [`shared/`](./shared/)

### Who it is for
People studying Indian market abuse and enforcement, compliance learners, and agent users who want **paragraph-cited** educational summaries. Not legal advice. Not a registered research or advisory product. Personal project — not related to any employer.

### What you should attach
The official SEBI order PDF from sebi.gov.in (Enforcement / Orders), not a news rewrite.

### Install
```bash
npx skills add VitruvianBrain/sebi-order-decoder
```
Then restart the agent, attach the order, and run `/sebi-order-decoder`.

Part of the **Market Skills** set (six separate repos, same standard). See sibling links below.

## What you give / what you get

| Give it | You get |
|---|---|
| A SEBI order (adjudication, WTM, settlement, interim) | Status, story, timeline, detection method, penalty, lesson |

Runnable skill: [`skills/sebi-order-decoder/SKILL.md`](./skills/sebi-order-decoder/SKILL.md) · Worked example: [`examples/sebi-order-decoder.md`](./examples/sebi-order-decoder.md)

---

## Install

```bash
npx skills add VitruvianBrain/sebi-order-decoder
```

From a clone: `bash tools/install-skill.sh`

Then restart the agent, attach the official PDF, and run `/sebi-order-decoder` (or ask it to use **sebi-order-decoder**).

Claude.ai: zip `skills/sebi-order-decoder` → Settings → Capabilities → Skills → upload.

Full paths: **[documentation/install.md](./documentation/install.md)**.

---

## Quickstart

```text
1. npx skills add VitruvianBrain/sebi-order-decoder
2. Attach the official filing
3. /sebi-order-decoder
4. Spot-check one cited page
```

More: **[documentation/quickstart.md](./documentation/quickstart.md)**.

---

## How it works

1. **Gate** — refuse news blogs and wrong document types.
2. **Read** — only the attached / official source.
3. **Cite** — page or paragraph; label calculations.
4. **Surface risk first.**
5. **No verdict** — educational disclaimer last.

Deep dive: [how-it-works.md](./documentation/how-it-works.md) · [when-to-use.md](./documentation/when-to-use.md) · [the-standard.md](./documentation/the-standard.md)

---

## The standard

1. **Source first** — official document only. No figures from memory.
2. **Cited** — page or paragraph on every number.
3. **Weak points first** — flags and status before the story.
4. **No verdict** — no buy / sell / subscribe / tender / switch; no price targets.
5. **Plain words** — each term explained once, in time order.
6. **Check, not error** — mismatches wait for a human page read.

---

## Sibling skills

Same standard, separate repos (install only what you need):

| Skill | Repo |
|---|---|
| [IPO Breakdown](https://github.com/VitruvianBrain/ipo-breakdown) | `ipo-breakdown` |
| [Earnings Promise Tracker](https://github.com/VitruvianBrain/earnings-promise-tracker) | `earnings-promise-tracker` |
| [Annual Report Red Flags](https://github.com/VitruvianBrain/annual-report-red-flags) | `annual-report-red-flags` |
| [Corporate Action Explainer](https://github.com/VitruvianBrain/corporate-action-explainer) | `corporate-action-explainer` |
| [MF Factsheet Reader](https://github.com/VitruvianBrain/mf-factsheet-reader) | `mf-factsheet-reader` |

---

## Disclaimer

See [DISCLAIMER.md](./DISCLAIMER.md). Education only. Not investment, tax or legal advice. Not research recommendations or investment advice under the SEBI (Research Analysts) or (Investment Advisers) Regulations. Author is not a SEBI-registered RA or IA. Personal project — not related to any employer.

## License

MIT — see [LICENSE](./LICENSE).
