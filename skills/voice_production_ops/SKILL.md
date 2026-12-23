---
name: voice_production_ops
description: Voice and TTS production discipline, prompt-only by default — narration script chunking, pronunciation lexicon, voice direction, SFX/music prompt specs, transcript and loudness QA, consent and output-rights checklist before any voice service. No ElevenLabs API key onboarding, SDK install, or voice cloning without consent.
---

# Voice Production Ops (clean-room)

Original local skill. Audit note (24 Dec 2026): elevenlabs/skills is
MIT for the skill text, but every skill requires an API key and
commercial use sits behind paid tiers whose free tier lacks a
commercial license; onboarding that writes keys into project env files
is rejected. Only generic voice-production patterns, written from
scratch, are kept.

## Hard rules

1. **No key in chat, no key in project files.** Any approved voice
  service credential lives in a secure credential vault and is used through
  the approved connection path only. Cost and quota are stated and
  approved before generation; free-tier output is assumed
  non-commercial until the current terms prove otherwise.
2. **Consent for every voice.** Clone or imitate only a voice whose
  owner consented in writing for this use. Dubbing/voice-changing
  another person's recording needs the same consent plus disclosure.
3. **Local first.** The operator's own recording and local TTS are the zero-cost
  default. Cloud voice sends script and audio out; that is a data
  decision the operator approves per project, not a default.
4. **Disclosure.** AI narration is labelled where the platform
  requires it and never presented as a real customer, artist, or
  eyewitness.

## Workflow

1. Script for the ear: short sentences, numbers and names spelled for
  pronunciation, chunked at natural breath points with pause marks.
2. Pronunciation lexicon per project: names, brands, drama titles,
  and foreign terms with the intended reading, reused across episodes.
3. Voice direction: age/energy/emotion in plain words, pace target,
  emphasis words marked; audition on the opening line before a full
  render.
4. SFX/music prompt specs: source, action, room, duration, loop or
  one-shot, negative constraints; generated audio archived with
  prompt, model, date, cost, and license note.
5. QA: transcript check against script (names and numbers exact),
  loudness and peak measured, artifacts and sudden cuts listened for,
  timing fits the edit with ducking under narration.
6. Rights record before publish: voice consent, output license,
  commercial terms checked that date, disclosure placed.

## QA gate

- [ ] Consent documented for any cloned/imitated voice.
- [ ] Cost/quota approved before paid generation; spend logged.
- [ ] Transcript matches script; names/numbers pronounced right.
- [ ] Loudness/peak measured; disclosure applied where required.

## Output

Narration/SFX files with script, lexicon, prompt/cost/license record,
and QA notes.
