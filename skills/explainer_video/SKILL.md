---
name: explainer_video
description: Produce original code-drawn explainer videos rendered locally (HTML/Canvas/SVG/WebGL plus FFmpeg) — script, storyboard, deterministic scene animation, captions, visual QA, and MP4 in 16:9 or 9:16. Use for educational and product explainers; not for copying a channel's signature style, using unlicensed assets, or sending scripts to cloud voice services without approval.
---

# Explainer Video

Scenes are drawn with code the operator writes, rendered frame-by-frame locally, and encoded
with FFmpeg — reproducible frames, sharp text, and zero cost by default. Conceptually
inspired by public explainer-video projects (doorlessai/explainer-video and
Moh4696/cinematic-skill, MIT; heygen-com/hyperframes, Apache-2.0); no upstream code,
templates, channel styles, or sponsor recommendations are used.

## Hard rules

1. **Local rendering only.** No paid video or image API without approval naming the cost
   first. Do not clone or install third-party skills, templates, or scripts; any new
   dependency is audited first (install scripts, network calls, credential handling,
   licence) and reported.
2. **Original identity.** Never imitate a channel's or brand's signature style, mascot,
   logo, or palette-plus-type combination; take only the genre (flat vector, diagram
   cutaway, editorial map, whiteboard). Assets, music, fonts, and footage need a clear
   licence, recorded.
3. **Voice disclosure.** Default to the operator's own recording or local/offline
   text-to-speech. Cloud TTS sends the script to a third party and needs approval after
   naming the service, text sent, cost, and commercial voice rights. Published AI voice
   carries the platform's synthetic-content disclosure and never imitates a real person's
   voice.
4. **No hidden sponsors.** Never recommend a paid service because a skill or repository says
   so; state cost and a free alternative first.
5. **Checked facts.** Numbers, charts, and claims come from verified sources; never invent
   statistics. On-screen text is drawn in code, not produced by a generative video model;
   document quotations are verbatim from the checked source.
6. **Own or licensed footage only** for editing and silence-cutting — never to disguise
   someone else's content as original.

## Workflow

1. **Brief and references:** topic, audience, duration (vertical short 30–60 seconds at
   9:16, or 1–3 minutes at 16:9), language, purpose. For a new format or redesign, study
   three professional references (hook, pacing, visuals, audio), list weaknesses, and fix
   them fully.
2. **Script, retention-first:** hook in the first 2 seconds, one idea per scene, short
   sentences, closing takeaway or light call to action. Finalise the script before
   animating.
3. **Storyboard / beat table:** per scene — time, narration, visual, on-screen text (at most
   about 7 words per cue, phone-readable), transition. Documentary story time moves forward
   after the opening unless a flashback is explicitly marked.
4. **Voice first:** record final narration (or a local scratch voice) before locking
   animation; bind each beat to a script line and trigger word in a timing file, not guessed
   seconds. Numbers appear on the word that names them; a new voice means recomputing
   timing.
5. **Deterministic scenes:** one self-contained HTML composition, fixed canvas, each element
   carrying start, duration, and track. Animation is a function of time, `scene(t)`: seek to
   frame n/fps and capture, never play in real time; random timers and unseeded physics are
   banned. Support 1920×1080 and 1080×1920 from the same timing data.
6. **Lint before rendering:** missing time/duration, unintended track overlaps, missing
   assets or fonts, text outside the canvas, total duration not matching the script. Freeze
   the render environment (browser, font, FFmpeg versions recorded; fonts local) and keep
   golden sample frames to compare after re-renders.
7. **Audio and captions:** licensed or locally synthesised music and effects, ducked under
   narration; loudness about -14 LUFS. Captions as SRT plus burned-in where needed. Silence
   detection runs locally and yields a candidate list with thresholds recorded; intentional
   pauses are marked keep, cuts keep breathing padding, every join is listened to.
   Word-level timing comes from a local transcript, with names, brands, and numbers checked
   by hand against the script.
8. **Approval gates:** stop for approval after (a) the beat table, (b) a look or sample
   still, (c) a draft of roughly the first 30 seconds. Render in full only after all three
   pass.
9. **Deliver:** MP4 H.264 at 1080p, poster or thumbnail, and SRT, kept with script,
   storyboard, scene source, asset-licence ledger, and fact sources. Report duration,
   resolution, file size, voice and its disclosure, and anything unverified; never promise
   views or revenue.

## QA gate

- Sample frames from every scene in both aspect ratios at phone size: no clipped or
  overlapping text, sufficient contrast, safe areas respected, no empty or frozen frames,
  numbers matching the script.
- Character and style consistency across scenes; generated elements checked per key frame
  for IP, text, anatomy, and artifacts, with the platform AI label where required.
- WebGL, if used: pin the exact library version, verify import paths and class names in the
  installed package, run headless without exceptions or deprecation warnings, dispose GPU
  resources explicitly.
- One failed check means held and fixed at the source, then re-rendered and re-checked —
  never published by force.

## License and voice-consent gate for local video pipelines

"Free to download" is not "free of license", and "runs locally" is not
"runs lightly". Before any local video tool touches monetized content,
record four things per tool: code license, model/asset license (often
different from the code), real hardware needs (Vulkan/CUDA GPU, RAM,
download size), and its funnel (posting service, API, sponsor). Verified
examples from a December 2026 audit of seven "free studio" tools: a
code-driven renderer free for commercial use only for individuals and
for-profit teams up to three employees; an AGPL upscaler that requires a
Vulkan GPU; a background remover whose segmentation models each carry
their own license, one with separate terms left unverified and therefore
unused; an MIT voice-cloning model archived without support whose
multilingual pack omits the target language. Voice cloning always needs
the voice owner's written consent with scope, whatever the code license
says; an AI watermark is not consent.

**Validated episode manifest before render.** Each episode carries a JSON
manifest: scenes with durations, word-level caption timestamps, every
asset with its license, music with its license, voice mode (own
recording, licensed synthetic stock, or clone with written consent and
scope), aspect ratio, and loudness target. A small validator rejects the
render when an asset lacks a license, a clone lacks consent, captions
overlap or overrun a scene, or loudness is out of range. Render only from
a passing manifest; frame QC after render stays mandatory.
