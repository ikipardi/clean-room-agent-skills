---
name: agent_memory_learning_loop
description: Turn repeated agent work into durable memory and reusable skills — save decisions and quality rules, search before asking again, promote proven workflows into skills, delegate separable work, and run scheduled batches against a verified ledger.
---

# Agent Memory Learning Loop

Original playbook for an agent that improves from its own verified
results instead of restarting from zero each session.

## The loop

1. **Remember what lasts.** Save preferences, decisions, quality rules,
   and platform status to memory or topic files. Never store secrets:
   passwords, one-time codes, API keys, tax or identity numbers, bank
   details, or identity documents.
2. **Search before asking again.** Before answering about earlier work,
   search memory and read the original file. A summary never replaces
   the source when the detail matters.
3. **Promote proven workflows into skills.** After a workflow succeeds
   and will repeat, write it down as a skill: trigger, hard rules,
   workflow, QA gate, and lessons from real failures. One skill, one
   clear job.
4. **Improve skills from outcomes.** Approvals, rejections, platform
   errors, and operator corrections update the relevant skill, with the
   date and evidence recorded — not just reported and forgotten.
5. **Delegate separable work.** Long, independent pieces go to parallel
   workers with self-contained briefs; results are synthesized, not
   forwarded raw. Shared resources that run one at a time (a single
   browser profile) are never promised as parallel.
6. **Schedule with a ledger.** Recurring batches run on a schedule with
   a status ledger (live, scheduled, draft, held, not uploaded) and a
   duplicate cross-check before each run. Login walls, captchas, spam
   warnings, and repeated errors stop the batch and get reported once,
   exactly.
7. **Review for staleness.** Platform rules change and decisions get
   reversed. Periodically re-check skills and schedules; update or
   retire what no longer matches reality instead of leaving half-alive
   plans running.

## Standing rules that travel with the loop

- State cost up front; default to zero-cost routes and never start a
  paid signup, trial, or upgrade without explicit approval.
- Report what is verified, what is not, the exact blocker, and the next
  step. Accepted, queued, or scheduled is progress, not completion.
- A stopped stream stays stopped until the operator revives it by name;
  the latest instruction overrides earlier broad authorization.
