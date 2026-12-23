---
name: game_studio_ops
description: Run a small game studio loop with an agent — one-page brief, playable browser prototype, discipline routing, measured playtest iteration, QA, and publish. Use for lightweight browser games and interactive prototypes; not for using famous game characters or brands, promising monetisation, or installing upstream studio templates, installers, or sponsor flows.
---

# Game Studio Ops

A small-studio loop sized for one operator and an agent: brief on one page, a
playable vertical slice before feature sprawl, then iteration driven by measured
playtests rather than opinion. Zero-cost and lightweight-browser by default.

## Hard rules

1. **Own or clearly licensed assets and IP only.** Sprites, backgrounds, music,
   and fonts are made by the operator or carry a clear licence recorded with the
   project. Never use famous game characters, marks, or ripped assets without
   the rights to do so. AI-generated assets carry the AI label wherever the
   publishing platform's rules require one, and pass the visual gate below.
2. **Playable prototype before features.** The core loop must be fun to test
   before levels, systems, or polish are added. Monetisation is never promised.
3. **Keep versions and a change log.** Never delete player progress without the
   operator's or client's permission.
4. **Publish only with permission** from the operator or client, with how-to-play
   notes and asset credits included.
5. **Read only the project handed over.** Identify the engine solely from project
   files supplied for the task (for example `project.godot`, `package.json`, or
   a `.uproject` file). Never scan the wider filesystem or read personal files
   outside the supplied project folder.

## Workflow

1. **Ask only what matters:** genre, game feel, look, difficulty, target devices,
   session length. Anything unanswered gets the simplest sensible default,
   recorded in the brief.
2. **One-page brief:** hook, the 30-second core loop, controls, win/lose
   conditions, first level, asset list, and explicit scope limits.
3. **Route disciplines:** pick at most 2–3 disciplines relevant to the request
   (for example controls + level design, or shaders + performance), never every
   topic at once, and state which were chosen and why. Pin the engine version in
   the project notes with the date it was checked; APIs or examples from another
   version are marked unverified until tested in the target editor or browser —
   never claimed working.
4. **Build the vertical slice:** menu, play, score, win/lose, restart, sound only
   as needed, responsive on phone and desktop.
5. **Playtest loop:** write the game-feel hypothesis in one sentence → change
   exactly one variable (speed, gravity, enemy spacing, timer) → short playtest
   session → record measured results (completion time, deaths/failures, confusion
   points) → keep or revert. Repeat from a new hypothesis instead of adding
   features. Rough ideas enter the same loop: brief, slice, feel iteration; new
   features only after other people find the core loop enjoyable.
6. **Iterate one felt change at a time,** log the test result, then add levels or
   features. Publish per rule 4.

## Methods: sprite stacking and pixel lighting

- **Sprite stacking:** an ordered slice-strip representation with pivot, offset,
  spacing, and squash controls; limited palette, depth sorting, fixed-timestep
  update, turntable QA across angles, and a small asset manifest. State the
  honest limit where 2.5D loses to a real 3D engine. Write a minimal canvas
  renderer in-house and parse only own or licensed asset files — model and
  sprite parsers are an attack surface.
- **Pixel lighting:** depth planes; form, surface, and material kept separate;
  light operators and motion operators; palette snap; blockout first; region
  checks; a deterministic clock; look rounds judged at final size and aspect.
  Input images are processed locally only, and only with clear rights.

## QA gate

- Controls tested by touch and keyboard; performance acceptable on target
  devices; collision bugs, unreadable text, and dead ends hunted down — no
  unwinnable or inescapable states.
- Visual gate for generated or stock-bound assets: native resolution sufficient
  for the destination with no upscaling passed off as high definition; 100%-zoom
  check of anatomy, faces, hands, objects, text, logos, artifacts, and lighting;
  no third-party IP, logos, watermarks, or gibberish text; style and anatomy
  consistent across sprites and backgrounds; AI label where the platform
  requires it. Assets destined for a stock marketplace additionally pass that
  marketplace's current official content requirements, checked before production
  and again before upload, per file.
- One failed check means held and fixed at the source — never published or
  submitted by force to complete a batch.

## Attribution

Original playbook, conceptually inspired by Donchitos/Claude-Code-Game-Studios
(MIT, an agent-studio template), by the discipline-router and playtest-loop
pattern of gamedev-skills/awesome-gamedev-agent-skills (Apache-2.0), and by the
sprite-stacking method of danielwh2/sprite-stacking (MIT) and the pixel method
of xikhar/pixelcore (MIT). No upstream text, code, engine, scripts, installers,
galleries, or sponsor flows were copied or installed.
