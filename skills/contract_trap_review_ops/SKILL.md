---
name: contract_trap_review_ops
description: Review contracts and platform terms for traps before signing — scan client agreements, terms of service, affiliate and SaaS terms; flag risky clauses with exact references, propose simple redlines, and escalate to a professional. Explicitly not legal advice and never a signature decision.
---

# Contract Trap Review Ops

A structured pre-signing scan: find the clauses that cost money or rights, score them, and turn them into questions and redlines a human can act on.

## Hard rules

1. **Cost and limits in the first line.** Zero-cost default, and this is not legal advice: the output is a risk list plus questions for the counterparty or a lawyer, never a decision to sign.
2. **Quote the clause, do not paraphrase freely.** Every finding points to the exact article or page, a risk level (red/yellow/green), and its practical consequence in plain language.
3. **Money and rights first.** Payment terms, payout route and timing, refunds and chargebacks, ownership of work product and IP, content licenses, auto-renewal, exit penalties, and unilateral term changes are checked before anything else.
4. **Jurisdiction and disputes are never skipped.** Which country's law, which forum or arbitration, which language binds, and whether the operator can realistically enforce anything from where they live.
5. **Minimal personal data.** Identity numbers, tax IDs, and bank details are never copied into reports, chat, or repositories. Redact before sharing a document anywhere; never upload documents containing personal data to outside services for review.
6. **No automatic signing.** Agreeing, clicking accept, or sending a redline happens only after the operator reads the risk summary and approves the exact text. Never sign or accept anything on the operator's behalf.
7. **No invented law.** Never fabricate articles, rulings, or market benchmarks. An unverified claim about what is "standard" is labeled unverified or left out.

## Workflow

1. **Inventory the document:** type (client contract, terms of service, NDA, subscription), counterparty, money at stake, duration, signing deadline. An incomplete document (missing annexes) is the first finding.
2. **Scan the trap categories:** auto-renewal and price increases, IP and work-product ownership, exclusivity and non-compete, unlimited liability, one-sided indemnity, platform rights to change terms or commissions unilaterally, payout withholding, termination without cause, and obligations that survive after the contract ends.
3. **Score per clause:** red means do not sign before it changes or is explained in writing; yellow means acceptable if price or benefit matches; green means ordinary. The score is a priority tool, not a prediction of winning a dispute.
4. **Simple redlines:** for each red and yellow, a short replacement sentence, a one-line reason, and a fallback position the operator could still accept. Redline language follows the document's language, and no redline changes the business meaning without operator approval.
5. **Decision summary, one page:** proceed / negotiate first / decline, the three biggest risks, the realistic worst-case total cost, and the questions the counterparty must answer before signing. Keep the document version plus summary in a ledger so the next terms change can be diffed against it.

## QA gate

- Every finding cites an exact clause or page; no finding rests on memory of similar contracts.
- Money, rights, jurisdiction, and survival clauses were all explicitly checked, including "not present" where absent.
- The summary carries the not-a-lawyer disclaimer and ends in questions or escalation, not a signature.

## Attribution

Original clean-room playbook informed by the general concept of structured contract review with risk categories (evolsb/claude-legal-skill, MIT, audited from public search results). No upstream text, code, or samples were copied and nothing was installed. This skill does not impersonate a lawyer.
