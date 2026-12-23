---
name: business_idea_validation_ops
description: Validate a business idea or income stream before any money is spent — an evidence-based decision memo with pass/fail gates, unit economics, payout eligibility, the cheapest possible test, and stop criteria. Missing evidence stays visible; a score is never a probability of success. Not general market research and not investment advice.
---

# Business Idea Validation Ops

Original clean-room playbook, inspired by the general concept of
`realvincentuche/business-idea-research-skill` (MIT, verified from its LICENSE):
test an idea against a specific market, weight the parameters, check gates
separately, and allow NO-GO and insufficient-evidence verdicts instead of
filling gaps with invented numbers. No upstream code, text, parameters, or
templates are copied; upstream is neither installed nor forked.

## Hard rules

1. Three things lead every assessment: upfront cash cost, the operator's
   manual workload, and whether the operator can actually participate and
   get paid — confirm payout eligibility for the operator's country and
   bank before building (method, minimum, taxes, verification).
   Unverified is written as unverified, never assumed.
2. No paid signup, deposit, upgrade, or tool purchase before a verdict and
   the operator's approval of the cost. A fee appearing mid-flow stops
   the flow until the operator decides.
3. Missing evidence stays visible. A parameter without evidence gets no
   guessed score; report a score range plus the percentage of total weight
   actually assessed, not one falsely precise number. A score is not a
   percentage chance of success, and other people's earnings are not
   evidence of the operator's.
4. Every claim (price, commission, fee, terms, payout) carries a source
   and a check date. Platform or course-seller claims are labeled claims,
   not facts, until independent evidence exists.
5. The verdict is always one of: GO (small test), PIVOT, NO-GO, or
   INSUFFICIENT EVIDENCE — plus one concrete next step. "Interesting" is not one.

## Workflow

1. **State the idea in one sentence:** product or service, buyer, market,
   price, channel. An idea that cannot be stated cannot be assessed.
2. **Check the six gates** (one failure means NO-GO or PIVOT; a total
   score never covers it):
   - **Real payer:** who pays, for what, and what they already pay
     existing providers today. No identifiable payer, gate fails.
   - **Unit economics:** price or commission minus platform fees,
     production cost, shipping/returns where relevant, tax/withholding,
     and manual time per unit. Break-even in units and days, not just
     margin percentage.
   - **Eligibility and payout:** accepted countries, ID/tax verification
     required, payout route to the operator's bank, withdrawal minimum,
     payment delay. Money that cannot be withdrawn is a failure.
   - **Delivery capacity:** the operator can produce and hold quality at
     the assumed volume without breaking platform rules (spam, AI
     disclosure, copyright, medical or financial claims).
   - **Distribution access:** a channel reaching buyers, already owned or
     buildable without paid ads; single-algorithm dependence is a risk.
   - **Risk and exit:** locked-up capital, stock, contracts, and what is
     lost if stopping at day 7 or day 30. No cheap exit demands much
     stronger evidence.
3. **Gather evidence per gate:** official sources for terms and fees,
   competitor prices actually live, the operator's own data. Date
   everything; stale data is marked stale.
4. **Score weighted parameters** (demand, margin, speed to first money,
   manual workload, capital, platform risk, operator edge) only where
   evidence exists; the rest stay blank and visible.
5. **Write a one-page decision memo:** the three leading items, each
   gate's result, score range with assessed weight, the most fragile
   assumption, and the verdict.
6. **Cheapest test for a GO:** test the single most fragile assumption
   first at minimum cost and time (one listing, one batch, one offer
   page) before any mass production.
7. **Write stop criteria before starting:** the numbers and dates
   (clicks, orders, replies, confirmed commission) that end or pivot the
   stream, so it does not run on sunk cost.
8. **Keep a verdict ledger:** verdict, evidence, test cost, and real
   outcome per idea; the same idea is not re-assessed without new evidence.

## QA gate

- The memo leads with cash cost, manual workload, and payout eligibility
  — or states plainly that payout is unverified.
- Every gate has a result backed by a dated source; none is silently
  skipped or averaged away by the score.
- Unscored parameters are listed, assessed-weight percentage shown beside
  any score range; no earnings figure appears without a source, and
  third-party earnings are never the operator's expected income.
- The verdict is one of the four allowed outcomes with one concrete next
  step, and any GO carries written stop criteria.
- Scope stays narrow: this decides whether one idea is worth testing with
  the operator's money and time — not general market research, job/client
  scoring, fact-checking, or investment advice. As a service it is a
  one-idea validation memo, written scope, no promise of success.
