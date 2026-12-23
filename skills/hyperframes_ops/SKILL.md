---
name: hyperframes_ops
description: HTML-to-video production, local only — deterministic seekable HTML/CSS/JS compositions rendered frame by frame with headless Chrome and FFmpeg, lint/preview/frame-inspect before render. No HeyGen account, cloud render, credits, auth, share links, connectors, or upstream registry blocks.
---

# HyperFrames Ops (clean-room)

Original local skill. General HTML-to-video patterns inspired by the
public heygen-com/hyperframes engine (Apache-2.0, audited 24 Dec 2026).
The vendor funnel is stripped: no Studio account, credits, Pro plan,
cloud/Lambda render, CLI login/share, chat connectors, Figma tokens, or
copied registry components. Telemetry behavior of upstream tooling was
not verified, which is another reason the workflow below is written
generically for local tooling the operator controls.

## Hard rules

1. **Local render, zero-cost default.** Compositions render on the operator's
  machine/VM. Any cloud render or paid model needs explicit approval
  with cost stated first.
2. **Deterministic or it does not ship.** Animation must be seekable:
  frame N is a pure function of time, no wall-clock, random, or
  network dependence inside a composition. Same input, same frames.
3. **Own components.** Check the operator's own component catalog before
  building a named visual (transition, lower-third, kinetic type,
  chart, map); write missing components fresh. Never copy upstream
  registry blocks or another channel's signature look.
4. **Rights before remake.** Frame-by-frame reconstruction is only for
  the operator's own or licensed material. Reverse-engineering another
  creator's video into a remake is rejected; structural measurement
  follows the same originality limits.
5. **Design tokens for camera.** Translate web design specs into frame
  specs: type and spacing scaled for video screens, numbers only from
  script/data, safe zones per destination platform.
6. **Media with papers.** Every music/SFX/icon/voiceover/transcript/
  cutout asset lists its source and license in the project notes.
  Grade dark/flat footage with measured adjustments, not filters
  that hide evidence in product video.

## Workflow

1. Plan the video: beats, duration, ratio, narration/caption source.
2. Write valid HTML with explicit timing/track attributes per scene;
  keep one contract document for timing, captions, and safe zones,
  with format/motion/look references loaded only when relevant.
3. Animate with seekable adapters (CSS, GSAP under `gsap_motion_ops`
  gate, canvas, Lottie, Three.js) — no requestAnimationFrame
  free-running clocks driving the timeline.
4. Lint the composition, preview, and inspect still frames at scene
  boundaries before rendering. Fix overflow, caption occlusion, and
  dead frames at still stage.
5. Render locally frame by frame, encode with FFmpeg, verify duration,
  frame count, loudness, and caption timing on the output file.
6. Slideshow/deck output is a separate navigable artifact, not a
  substitute MP4; label which one was delivered.
7. Log project, render settings, and result so a failed render can be
  reproduced and resumed without re-rendering finished scenes.

## QA gate

- [ ] No account, credit, cloud render, or connector used.
- [ ] Seek test: jumping to random frames shows correct states.
- [ ] Still-frame inspection passed before full render.
- [ ] Asset licenses listed; no copied registry/channel material.
- [ ] Output duration/frames/loudness verified on the final file.

## Output

MP4 (or labelled deck), project folder with composition + asset notes,
and a render log line. No invented view or income claims.
