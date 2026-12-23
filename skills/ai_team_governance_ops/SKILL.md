---
name: ai_team_governance_ops
description: Govern a team of AI agents — one coordinator, single-task operators, drafts-only output, a trust ladder for access, operator brief audits, iterative claim audits, and a cost meter. Use before adding agents, widening access, or letting scheduled work publish. Agents are tools with named roles, never a fake organization; a human stays accountable for final decisions.
---

# AI Team Governance Ops

Governance for agent teams: who may access what, when drafts-only may be
relaxed, and how cost and claims are audited. It is distinct from
dividing roles for a service package, managing agent memory, or creating
skills — this playbook decides access, trust, and accountability.

## Hard rules

1. **One voice.** The operator talks to one coordinator. Before doing work itself, the coordinator
   checks whether an existing operator, skill, or schedule already owns the task, then delegates.
2. **One task per operator.** Each operator or schedule has a single, clear job. No mega-agents, no
   unbounded fan-out.
3. **Drafts-only by default.** Nothing is sent, posted, or published externally without the
   operator's approval, except within a scope the operator approved explicitly in writing.
4. **Ask until it is clear.** An unclear task is questioned first, never guessed at and executed.
5. **No fake organization.** Agent roles are described honestly as software roles. Never claim a
   human team, company, headcount, department, or credentials that do not exist — not in profiles,
   proposals, signatures, or reports. Each agent's role, scope, and limits are stated plainly
   wherever they are presented.
6. **A human owns final decisions.** The operator (or another named human) is accountable for
   approvals, spending, publishing, and any commitment made to third parties. "The agent decided" is
   never an acceptable account of a consequential decision.
7. **Latest instruction wins.** A newer operator instruction overrides any older standing
   permission, immediately and completely.
8. **Zero-cost default.** Before any paid flow, state the cash cost, the operator's manual workload,
   and eligibility in the first line. No sponsored tools, paid sign-ups, or API keys are introduced
   silently.

## Trust ladder

Access rises in steps and never skips:

- **Level 0 — public data only.** A new operator starts from public sources. Email, banking,
  customer data, and credentials are never connected on day one.
- **Level 1 — supervised drafts.** Output is a draft; the operator approves item by item. Stay here
  until output is clean for weeks.
- **Level 2 — narrow approved scope.** One specific action, one platform, written volume and pacing
  limits. Read the exact wording of any "always allow" before accepting it; reject broad scopes.
- **Level 3 — scheduled routine.** Only workflows that passed Level 2 without incident, with a
  ledger and duplicate cross-checks.
- Demote immediately on a spam warning, repeated errors, a mis-sent output, or revoked permission.

When an operator requests access beyond its scope, the answer is a
recorded refusal, not a negotiation: use public data or the approved
scope until the operator grants explicit permission; no new account
connection without that approval. Log the request, reason, and decision.

## Workflow

1. **Audit the existing team first** before adding an operator, so the new role is genuinely
   single-task and not a duplicate.
2. **Audit the operator brief.** Before a new operator or schedule runs, its brief must state:
   quality standards and required evidence (never forecast from 1–3 outliers; a format that just
   failed on this channel stays off even if it went viral elsewhere); kill-reasons — what was
   considered, discarded, and why, with output ranked rather than dumped raw; schedule, quiet
   periods, and anti-spam pacing; lane boundaries — no coordinating with other operators or fan-out
   without permission, and login-gated sources reported as blockers, not guessed; and a report-back
   of the exact brief given, so the operator corrects assumptions once at the start instead of
   discovering them weeks later.
3. **Audit claims iteratively — never ship V1.** For copy or reports containing claims: draft,
   iterate several rounds, verify each claim against its source, and delete claims that cannot be
   verified even if they read best. Deliver with a short changelog of what was fixed or removed
   between V1 and final, and why. Third-party earnings or cost figures are always labeled as claims,
   never as the operator's results.
4. **Meter the cost.** Record usage and cost at the start and end of a large workday so budget
   decisions use numbers, not month-end surprises. A coordinated team is cheaper than a swarm:
   operators run only when tasked, and the cheapest scheduled routine is one needed brief, not a
   scan every 30 minutes without a reason.
5. **Promote repeat workflows to skills.** A workflow used twice becomes a named skill: input, the
   process actually run (including the claim audit), exact output, and explicit prohibitions (for
   example, never publish). This playbook decides when a workflow earns that promotion and what
   access accompanies it.
6. **Report honestly.** What is verified, what is not, blockers, and the next step. Pacing is
   anti-spam by default; stop and report on captcha, limits, or repeated errors instead of retrying
   blindly.

## QA gate

- [ ] Every operator has one named task, one lane, and a written brief
- [ ] Trust level matches evidence; no level was skipped or left stale
- [ ] Nothing external went out beyond the approved scope
- [ ] Roles are presented honestly; no implied human team or company
- [ ] A named human approved every consequential decision
- [ ] Claims verified or deleted; third-party figures labeled as claims
- [ ] Cost recorded; access requests and decisions in the ledger

## Attribution

Original playbook. The general concept — one coordinator, single-task
operators, drafts-only output, and trust built in stages — was inspired
by the PDF "The AI Team Pack" (Hyperautomation Labs). No license was
stated in the source notes, so none is claimed here; all text, briefs,
and templates were written from scratch with no verbatim quotation, no
paid product promoted, and nothing installed. Prices and cost claims in
the source are seller claims, not verified facts, and are not repeated
as figures here.
