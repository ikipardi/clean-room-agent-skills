---
name: reverse_engineer_artifact_ops
description: Understand how an artifact the operator owns or is licensed to study works, from observed behavior only, then write a clean-room specification and build an independently tested replacement. Not for cloning third-party apps, bypassing DRM, paywalls, or protection, or extracting anyone's credentials or data.
---

# Reverse Engineer Artifact Ops

Observed behavior becomes a specification; the specification becomes an original implementation. Structure and patterns are learned; text, code, assets, and design are never copied.

## Hard rules

1. **Cost first.** Zero-cost default: observation, documents, and tools already available. A paid tool only when the specification provably cannot be obtained for free.
2. **Permission before dissection.** The artifact must be the operator's own, openly licensed, or covered by the owner's written permission. Record the basis of permission in the report's first line; unclear means not done, and work stops at public observation.
3. **Behavior, not contents.** Record observed input to output — file formats, public or authorized API responses, UI flows — never another party's source code, assets, or text.
4. **Every claim carries evidence and confidence:** directly observed, inferred from at least two observations, or conjecture. Conjecture is never written into the specification as fact.
5. **Test against the original.** The replacement runs the same cases as the source artifact; behavior differences are recorded, not hidden.
6. **Stop at protection boundaries.** Encryption, obfuscation, DRM, paywalls, license gates, bot checks, or a login that is not the operator's means stop and report, never look for a way around. No extracting credentials, tokens, API keys, or other users' data, and no running unknown binaries on a primary machine.

## Workflow

1. **Name the question:** one specific thing to understand ("why is this file rejected by the portal", "what is this export format's structure"), not "take everything apart".
2. **Observation inventory:** inputs tried, outputs returned, exact error messages, and conditions (version, size, settings). Screenshots and logs kept as evidence.
3. **Clean-room specification:** format and behavior rules written in original words from the observations, with input-output examples and a confidence level per rule.
4. **Build the replacement:** an original implementation from the specification, without viewing or copying the source implementation.
5. **Equivalence testing:** the same test cases against both; every must-have check passes, and differences become new findings that update the specification.
6. **One-page report:** basis of permission, what was observed, the specification, equivalence results, and what remains conjecture, so the operator can decide whether to continue or stop.

## Variant: authorized website to a typed API client

Instead of guessing from a fragile page layout, observe the requests the site itself makes and write a typed client for the observed endpoints. The order is mandatory:

1. **The official path stays first.** An existing official connector, public API, or documented interface always wins. This variant is only for sites the operator or a client owns with written permission, or public data whose terms and robots rules allow programmatic access. Unclear permission means ordinary manual observation only. Never use a third-party signed-in session to pull data outside official paths.
2. **Narrow goal first:** one data question ("the product catalog of our own store"), not "copy the whole site". The goal decides which requests matter.
3. **Record, then filter.** Browse normally while capturing traffic (for example a HAR export). A raw capture is treated like a credential: it can contain cookies, tokens, and authorization headers. Redact all of them before the file is read by a model or shared, store it outside any repository, and delete it once the specification exists. A recorded token is never reused as a login shortcut.
4. **Separate signal from noise:** mark only endpoints that actually return the goal data; drop analytics, ads, fonts, and tracking. Per endpoint record method, parameters that change the result, response shape, pagination, and empty/error behavior, each with its confidence level.
5. **Write an original typed client:** response types, timeouts, bounded retries that respect rate limits, an honest User-Agent, usage examples, and tests against redacted recorded fixtures so regressions surface without repeatedly hitting the site.
6. **Review before running:** generated code is foreign code. Read it first, run it first in read-only or dry-run mode, and confirm there are no write requests, outbound data sends, or secret storage that nobody asked for.
7. **Regenerate from the recording, not by re-browsing.** Fix the client from the same redacted capture; browse again only when an endpoint provably changed. Resilience to redesign is a hope, not a guarantee: internal endpoints can change any time, so the client must fail with a clear message, never silently return wrong data.

## QA gate

- Permission basis is written down; every specification rule has evidence and confidence.
- Equivalence tests pass on must-haves, with differences documented.
- No copied code, text, assets, or design; no protection bypassed; captures redacted and deleted on schedule.

## Attribution

Original clean-room playbook informed by general concepts from morluto/rea (MIT, verified from its LICENSE) and kalil0321/reverse-api-engineer (MIT, verified from its LICENSE; public README and search results only). No upstream text or code was copied, nothing was installed or run, and no "works on any site" claim is made.
