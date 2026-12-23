---
name: approval_tiers_ops
description: Classify every agent approval request into tiers with the narrowest possible scope — routine in-scope work, narrow standing trust, ask-every-time external actions, and never-automate actions such as payments, destructive deletion, logins, and credentials. No auto-clicking approval cards.
---

# Approval Tiers Ops

Original playbook. The idea adapted here is tiered approval with narrow
trust scopes. Auto-clicking an approval prompt is explicitly rejected:
it defeats the human check the prompt exists for, and trusting an action
type ("post to platform X") says nothing about the content being posted.

## The four tiers

- **Tier 0 — run inside approved scope.** Reading public data,
  reversible local work (drafts, staging files, research), and actions
  already covered exactly by a written approval: same stream, schedule,
  volume cap, and pacing. No need to ask again; still log it.
- **Tier 1 — narrow standing trust.** A repeated action that has passed
  many times without incident may be bound to the narrowest scope: one
  site + one action + one job + volume/pacing caps + an expiry date.
  Use only official mechanisms (the narrowest always-allow offered, or
  a pre-approval bound to exact parameters). If the offered scope is
  wider than the job needs, allow once instead.
- **Tier 2 — ask every time.** Irreversible external actions or first
  runs: publishing, messaging, uploading, or pushing to a new
  destination; new sites or accounts; sharing a demo with a new person;
  changing a standing schedule or rule. Show a one-line summary plus
  evidence (final text, preview, or diff) before approval. Approval for
  one action never carries to the next.
- **Tier 3 — never automatic, operator only.** Payments and checkout,
  destructive deletion, logins, passwords, one-time codes, API keys,
  pairing codes, bank/tax/identity data, widening account permissions,
  accepting paid terms. The agent prepares everything up to the final
  screen, stops, and the operator presses the button. No tier, mode, or
  schedule overrides this.

## Scope rules

1. **Narrowest scope that suffices:** this once > this site and job >
   this site > this action > this chat. Blanket "allow everything" is
   not an option.
2. **Content, not just type.** Post text, message recipients, uploaded
   files, and link destinations are verified against the approved scope
   even when the action type is trusted.
3. **Expiry and revocation.** Standing trust carries an expiry date and
   is revoked on the first incident, warning, or scope change.
4. **Log every decision.** Tier, scope, evidence shown, who approved,
   and when — so a later audit can reconstruct why an action ran.
