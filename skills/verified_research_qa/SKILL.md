---
name: verified_research_qa
description: Answer research questions adversarially — split a claim into checkable sub-claims, gather supporting and opposing evidence from primary sources, and return a verdict per sub-claim with confidence and what would change it. No paid account or API key required.
---

# Verified Research QA

Original playbook. Built for claims that would cost money, a large
batch of time, or account reputation if believed wrongly: tool and
course pitches, market figures, platform limits, monetization rules,
and country eligibility.

## Workflow

1. **State the claim exactly.** Who claims it, when, and what they gain
   if believed (course sales, affiliate revenue, sponsorship).
2. **Split it into sub-claims** that can be checked one by one: facts,
   figures, cause-and-effect, and promised outcomes are separated.
3. **Find supporting evidence in primary sources:** official docs,
   platform pricing and rules pages, the repository and its license,
   reproducible data.
4. **Deliberately search for opposing evidence:** limits, hidden
   conditions, costs, excluded regions, failure reports, rule changes.
   Never stop at the first result that agrees.
5. **Grade the sources:** primary > secondary > social post. An income
   screenshot is not evidence; repository stars are not proof of safety.
6. **Verdict per sub-claim:** verified, partly true, unproven, false, or
   not yet checkable — each with its reason, source, a confidence level,
   and what evidence would change the verdict.
7. **Practical decision:** proceed, run a zero-cost small test, defer, or
   reject — with cash cost, manual workload, and account risk stated.

## Rules

- Cost and country eligibility come first, not last: a method that
  cannot pay out to the operator's country is rejected before its
  mechanics are admired.
- Someone else's claimed earnings are never presented as the operator's
  earnings or as a promised result.
- External skills and repositories are audited (license, scripts,
  sponsors, API keys) before any adaptation, and adaptation is
  clean-room.
- Report verdict first, then key evidence, risk, and one next step.

## Decision-research standard (holdout pilot, 24 Dec 2026)

Proven on a 10-task holdout pilot: baseline 86.4 vs this standard
89.2, delta +0.028, inside the effort cap, correct on 6/6
conflict-prone tasks. For figures that drive a decision or a
publication (prices, platform limits, payouts, fees):

1. Primary sources first, cross-check load-bearing figures, cite per
   numeric claim, state date and conditions.
2. **Source-conflict protocol:** when official sources conflict,
   state both values, each source and date, the scope difference
   (app/API, region, plan, upload path), the safest operational
   value, and mark it unresolved. Never silently pick one side.
   Inventing a conflict is also an error.
3. **Effort cap:** about one minute per factual lookup task (pilot:
   15 searches + 12 pages per 10 tasks). Stop once core claims are
   primary-sourced and conflicts are mapped; do not chase peripheral
   completeness. Report cap overruns honestly.
4. Low-risk quick lookups may use a single search; this standard is
   mandatory for decision-grade figures.
