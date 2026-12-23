---
name: media_job_ops
description: Run image, video, and audio generation jobs in a disciplined queue — check quota and status first, unique request IDs, never resubmit a job whose state is unclear, verify output and usage rights before delivery. Use for any batch of generated media; not for third-party bridge apps or binaries, account logins through other applications, or API keys in chat.
---

# Media Job Ops

Generation is a queue, not a slot machine: check capacity first, give every job
a unique ID, wait through the official mechanism, and verify before delivery.
Runs on the agent platform's built-in media tools and official delegation only —
no bridge applications, third-party binaries, or unofficial account access.

## Hard rules

1. **No third-party bridges, no keys in chat.** No external binary or installer,
   no logging an account in through another application, and no API key in a
   URL, file, or chat message — ever. Credentials belong in the platform's secure
   credential store, referenced, never pasted.
2. **Cost gate before any paid service.** Generation spends the operator's quota
   or money, so it is deliberate and frugal: check status and remaining quota
   first, and before any paid service name the service, what will be sent, and
   the expected cost, and get approval. If no working path exists, stop and
   report — never retry in a loop.
3. **Never resubmit an unclear job.** A job that is running or awaiting human
   review is never sent again. An unclear result means check status first, not
   generate anew. Every job carries a unique request ID (for example
   `img-YYYYMMDD-01`), and variants get their own IDs.
4. **Output rights are checked, not assumed.** Before delivery, confirm the
   output may be used for its intended purpose (personal, commercial, stock,
   client work) under the generating service's terms, and record that basis in
   the job ledger. Real people's faces and voices are generated or edited only
   with their consent; no impersonation. AI-generated output carries the AI
   label wherever the publishing platform's rules require one.
5. **Short video is short clips.** Plan several clips and assemble them; never
   promise a long seamless video or perfect character consistency. Regional,
   format, and duration limits are stated up front, before quota is spent.

## Workflow

1. **Intake:** type (image, edit, video, audio), subject, style, aspect ratio,
   duration, references, and what the result will be used for — the intended use
   drives the rights check in rule 4.
2. **Write a clear prompt:** subject, setting, light, style, aspect ratio where
   it matters. One job, one intent; variants are separate jobs with separate IDs.
3. **Submit and ledger:** record ID, prompt, intended destination (stock,
   platform, client), native dimensions, and submission time in the batch ledger;
   wait through the official status mechanism without aggressive polling.
4. **Verify before delivery:** output matches the prompt, no invented text or
   logos, faces symmetric where people appear, file opens correctly, rights and
   labelling per rule 4. A failed verification earns one targeted fix, not a
   spam of regenerations.
5. **Deliver with the record:** file plus prompt and job ID, so the result can be
   reproduced exactly. Factual claims suggested by generated output are verified
   separately — a generated image is not evidence.

## QA gate

- Ledger reconciles: every submitted ID has a final status, a delivered file or
  a recorded failure, and no duplicate submissions of unclear jobs.
- Visual check at 100% zoom: anatomy, faces, hands, objects, text, logos,
  artifacts, lighting; native resolution sufficient for the destination with no
  upscaling passed off as high definition; no third-party IP, watermarks, or
  gibberish text; not near-duplicate iterations produced to inflate volume.
- Stock-bound jobs additionally pass that marketplace's current official content
  requirements and are not marked complete until that gate passes; the gate
  result is recorded in the ledger.
- Rights basis and AI labelling confirmed for the intended use. One failed check
  means held and fixed in a targeted way — never delivered or submitted by force
  to complete a batch.

## Attribution

Original playbook, conceptually inspired by the job-queue discipline of
andrew-babo/muse4ai (MIT in the repository; its README also states
non-commercial use and no affiliation with Meta). No upstream application,
desktop client, binary, or text is used, and no account is bridged through
third-party MCP, REST, or CLI tooling; only the queue discipline is adapted, on
top of the platform's built-in media tools.
