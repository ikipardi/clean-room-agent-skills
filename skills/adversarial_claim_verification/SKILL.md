---
name: adversarial_claim_verification
description: Adversarial claim verification, local and prompt-only — falsification attempts, novelty gate, no self-grading, reliability scoring for research QA. No Dialectica account, session token, expert serving, reward token, or auto-updating client.
---

# Adversarial Claim Verification (clean-room)

Original local skill. Only the generic adversarial-verification pattern
inspired by the public dialectica-xyz/skills repo (MIT, audited
24 Dec 2026) is kept. The service itself is skipped: accounts, session
tokens stored as credentials, serving a model as an expert, reward
tokens of unverified value, signed auto-updating clients, and installers
all violate the operator's hard rules.
## Hard rules

1. **No account, token, or serving.** Verification runs locally in
  conversation and files. Never store a session token, never promise
  reward-token earnings, never leave a model serving third parties.
2. **Falsify before believing.** A claim earns trust by surviving a
  genuine attempt to prove it wrong with primary sources, not by
  accumulating agreeing secondary summaries.
3. **No self-grading.** The same pass that produced an answer does not
  score it. Use a fresh context, a checklist, or the operator's review.
4. **Novelty gate.** A verification that adds no new information is
  labelled as such; do not dress repetition up as research.
5. **Private data stays local.** Questions containing the operator's or a
  client's private details are never sent to an external Q&A service.

## Workflow

1. State the claim in falsifiable form: who, what, number, date, scope.
2. List what evidence would kill it, then go look for that evidence
  first in primary sources.
3. Separate source types: primary document/data, direct observation,
  expert statement, secondary reporting, anonymous claim.
4. Score reliability per source with reasons, not vibes; record
  disagreements instead of averaging them away.
5. Verdict with confidence level, what remains unverified, and what
  new evidence would change the verdict.
6. File the verdict where the stream that needs it can find it

## QA gate

- [ ] Kill-evidence was actually searched, not just confirming evidence.
- [ ] No self-grading; scorer differs from author pass.
- [ ] Confidence and unverified remainder stated plainly.
- [ ] No external service received private context.

## Output

Verdict card: claim, verdict, confidence, strongest evidence for and
against, unverified remainder, next check that would settle it.
