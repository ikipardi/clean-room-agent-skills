---
name: music_generation_brief
description: Music brief and generation gate, prompt-only by default — genre/tempo/structure/lyrics brief, output-rights checklist, and explicit cost approval before any paid music generation on any service. No EachLabs API key, account, MCP, or autonomous spending.
---

# Music Generation Brief (clean-room)

Original local skill. Audit note (24 Dec 2026): the eachlabs/skills
repo has no LICENSE file (README claims MIT in one word; default is
all-rights-reserved), and its core requires an API key/account with
pay-as-you-go billing, including face-swap skills. Integration is
therefore skipped; only the generic music-brief pattern below, written
from scratch, is kept.

## Hard rules

1. **No API key, no account, no autonomous spend.** Music generation
  on any paid service happens only after the operator approves the exact
  cost, model, and rights terms in that conversation. Keys never
  pass through chat; approved credentials live in a secure credential vault.
2. **Rights before release.** Before a generated track is used
  commercially, record the service's output license, commercial-use
  terms, and any attribution requirement on that date. Free tiers
  often forbid commercial use; assume so until proven otherwise.
3. **No voice/face likeness.** No cloning a singer's voice or style
  identity, no face-swap/try-on media of real people without consent.
4. **Local first.** Synthesized-in-code beds and clearly licensed
  library tracks are the zero-cost default for shorts and product video.

## Music brief workflow

1. Purpose and placement: stream, duration, where it sits under voice.
2. Brief fields: genre, tempo/BPM, key/mood, structure with timestamps
  (intro/build/drop/outro), instrumentation, vocal or instrumental,
  lyric language and theme if any, negative constraints (no famous
  melody, no artist name as style prompt, no copyrighted lyrics).
3. Loudness target and ducking plan under narration; loop point if the
  track must loop.
4. Cost gate: quote per generation and per usable minute, number of
  takes budgeted, stop rule. The operator approves before any paid run.
5. QA: listen for artifacts, wrong lyrics, sudden endings; verify
  duration, loudness, and that the file delivered matches the brief;
  archive prompt, model, date, cost, and license note with the track.

## QA gate

- [ ] Brief complete before any generation, paid or free.
- [ ] Cost approved explicitly before paid runs; spend logged.
- [ ] Output license recorded before commercial use.
- [ ] No artist likeness, no copyrighted melody/lyrics.

## Output

Music brief, approved generation plan or local alternative, delivered
track with prompt/cost/license record.
