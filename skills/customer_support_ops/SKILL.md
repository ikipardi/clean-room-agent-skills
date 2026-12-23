---
name: customer_support_ops
description: Customer support operations for a small business or team — shared inbox across email, chat, and messaging, triage, macros, simple SLAs, a lean help center, and AI drafts under human approval. Not for marketing, and never for collecting credentials or promising refunds beyond the operator's authority.
---

# Customer Support Ops

One inbox, honest triage, macros earned from real cases, and a human who sends. The playbook is tool-agnostic: it works with a help-desk product or a disciplined manual inbox.

## Hard rules

1. **A human sends.** AI drafts only. Replies about refunds, complaints, personal data, price or stock promises, and escalations require human approval before sending. No refund or compensation promise beyond the operator's actual authority.
2. **Minimal customer data.** Never ask for identity documents, tax IDs, PINs, one-time codes, passwords, or bank proof in chat. Order number and the relevant contact detail are enough.
3. **Cost stated up front:** server, tool, and messaging-API costs plus manual workload before any setup. Zero-cost default on the inbox that already exists; self-hosting only when the owner understands its server, backup, and update burden. If a copyleft-licensed help-desk is modified and offered to others over a network, its license obligations are checked first, not after selling it hosted.
4. **Never invent policy.** Refunds, warranty, shipping, and SLAs come only from the owner's official documents. No document means ask, not guess.
5. **Customer's language, polite tone, no follow-up spam:** at most one reminder per ticket unless the customer replies.

## Workflow

1. **Map the channels:** email, website live chat, messaging apps, marketplace and social DMs — which ones customers actually use, service hours, and who owns each channel. Quiet channels are not forced in.
2. **Triage into one inbox:** every message becomes a ticket with category (product question, order, shipping, complaint, refund, technical), priority, and owner. Duplicates across channels are merged, never answered twice.
3. **Macros from real cases:** templates only for questions proven repetitive in chat history, with placeholders a human must fill (name, order number, estimate). Macros are re-reviewed whenever policy changes.
4. **Simple SLA:** first-response and resolution targets per priority, clear working hours, automatic escalation to the owner when a target slips. SLA numbers come from real capacity, not marketing promises.
5. **Lean help center:** FAQ from the ten most frequent questions, written from verified macro answers. An AI assistant answers only from this help center; anything outside it goes to a human.
6. **Measure honestly:** ticket count, first-response time, tickets past SLA, top categories, satisfaction where a survey exists. Report numbers as they are; never claim cost savings without a baseline.

## QA gate

- No AI-drafted reply about money, complaints, or personal data left without human approval.
- Every policy statement traces to an owner document; every macro placeholder was filled by a human.
- Metrics reported with their baseline, or labeled as having none.

## Attribution

Original clean-room playbook informed by the general concept of a self-hosted shared support inbox (abhinavxd/libredesk, AGPL-3.0). No upstream code, text, or templates were copied, and nothing was installed or forked.
