---
name: content_distill_ops
description: Distill a long source the operator has rights to use — book, transcript, podcast, course, interviews, articles — into callable method units with source attribution. Not for summarizing from memory, republishing copyrighted text, or role-playing the author.
---

# Content Distill Ops

Turn long-form material into method an agent can actually invoke: decision frameworks and principles, verified against the source, rewritten in original words. A digest is not the goal; usable capability is.

## Hard rules

1. **Real source text required.** A PDF, EPUB, text file, subtitles, or transcript, plus title, author, and date metadata. Never work from model memory of a work.
2. **Rights gate.** Distill only material the operator owns, licenses, or may lawfully use for this purpose. The output rewrites method in original words with attribution; quotations are short and necessary only, never long reproduction of copyrighted text.
3. **No invented source content.** A unit without textual support is discarded, however plausible it sounds.
4. **Overlap check first.** Compare against the existing skill library; near-duplicates are merged or skipped, not duplicated.
5. **One skill, one clear trigger.** Never build a giant skill containing a whole book.

## Workflow

1. **Understand the whole first:** read the full source; map the main thesis, chapter or section structure, key terms, and claims that deserve criticism. Videos keep timestamps, podcasts keep episodes, courses keep sessions, so every unit traces back to its source location.
2. **Extract in five parallel tracks:** decision frameworks, principles, worked examples, counter-examples and failures, and a glossary. Each track yields candidate method units that stand alone.
3. **Three-layer verification.** A candidate passes only if it is supported by at least two different parts of the source, can answer a new question the source does not state explicitly, and is not common knowledge everyone already has. Expect only some candidates to pass; the rest are discarded.
4. **Promotion gate:** a verified unit still may not deserve its own skill. Weigh source sufficiency, whether an agent can execute it, and real usefulness to the operator's work. Weak units become reference notes only.
5. **Capability cards:** each promoted unit is written as a card — usage trigger, the method itself, an application example from the source, a new application example, execution steps, and limits including when not to use it. Attribution to the source travels on the card.
6. **Link and glossary:** connect related cards and keep one shared glossary so terms never collide under two definitions.
7. **Pressure test:** test prompts in three classes — a normal case, a trap case resembling another skill, and an out-of-bounds case. Units that fail are fixed or demoted to reference.
8. **Compile and hand over:** one router skill or several small skills, plus a plain-language digest for the operator. Pipeline state is recorded in a working file so the job resumes after a context reset.

## QA gate

- Every unit cites its source locations and passed all three verification layers.
- No passage reproduces the source at length; method is rewritten, quotes are short and attributed.
- Pressure tests pass, including the trap and out-of-bounds cases.

## Attribution

Original clean-room playbook informed by the general method idea of turning long content into callable skills (kangarooking/cangjie-skill, found via public research; source license not assumed). No upstream text or code was copied, nothing was installed, and no sponsor or API-key flow is involved.
