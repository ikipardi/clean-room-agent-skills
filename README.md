# Clean-Room Agent Skills

A curated library of 47 AI agent skills by [Farid Hawami](https://faridhawami.pages.dev/),
written for real production work: content operations, small-business
websites, research verification, business validation, documents, and
safe agent automation.

Every skill here is an original playbook. Where a public repository
inspired a general pattern, the source was audited first — license,
scripts and installers, paid sponsors, API-key flows, and personal-data
collection — and only the safe pattern was re-implemented in original
words. No upstream text, code, templates, or installers were copied or
run. Inspiration sources and their licenses are recorded in
[NOTICE.md](NOTICE.md) and inside the relevant skills.

## Why clean-room

Agent skills are instructions an AI will follow with your tools, your
accounts, and sometimes your money. Installing them unexamined is how
sponsor funnels, credential leaks, and personal-data collection get
into an agent's behavior. This library takes the opposite route:

- **Audit before trust** — license, scripts, sponsors, API keys, and
  data collection are checked before anything is adapted.
- **Hard rules first** — every skill opens with its non-negotiables:
  cost stated up front, zero-cost default, no credentials in chat, no
  personal-data collection, pacing that never looks like spam.
- **Verified, not claimed** — work is reported from evidence (live URL,
  ledger state, test output), never from intention or queue acceptance.
- **Original content only** — reference material may teach structure;
  it is never copied, re-uploaded, or imitated as someone else's work.

## Skills

### Agent Operations & Safety (15)

| Skill | What it does |
| --- | --- |
| [clean_room_skill_audit](skills/clean_room_skill_audit/SKILL.md) | Audit third-party skills for license, scripts, sponsors, API keys, and data collection; adapt safe patterns clean-room |
| [approval_tiers_ops](skills/approval_tiers_ops/SKILL.md) | Four approval tiers with narrowest-scope trust; payments, deletion, and credentials are never automatic |
| [agent_memory_learning_loop](skills/agent_memory_learning_loop/SKILL.md) | Durable memory, search-before-asking, and promoting proven workflows into reusable skills |
| [planning_with_files_ops](skills/planning_with_files_ops/SKILL.md) | Plan, verified state, and append-only log per task so long work resumes without repeats |
| [adversarial_claim_verification](skills/adversarial_claim_verification/SKILL.md) | Falsification-first claim checking with a novelty gate and no self-grading |
| [verified_research_qa](skills/verified_research_qa/SKILL.md) | Split claims into sub-claims, gather pro and contra primary evidence, verdict with confidence |
| [engineering_discipline_ops](skills/engineering_discipline_ops/SKILL.md) | Spec, vertical-slice tickets, red-green-refactor, diagnosis loops, deep modules, and release gates |
| [repo_agent_readiness_ops](skills/repo_agent_readiness_ops/SKILL.md) | Read-only repo inventory, evidence-backed gap report, selective context packs, and impact maps for agents |
| [cli_harness_ops](skills/cli_harness_ops/SKILL.md) | Narrow agent-native CLI harnesses over official software paths: dry-run, dual output, tests, safety gates |
| [harness_tuning_eval_ops](skills/harness_tuning_eval_ops/SKILL.md) | Measurable agent-setup tuning: frozen task set, one variable per trial, frozen guardrails, rollback |
| [workspace_folder_architect](skills/workspace_folder_architect/SKILL.md) | Numbered-stage workspaces with markdown stage contracts, migration maps, and cold-reader walk tests |
| [reverse_engineer_artifact_ops](skills/reverse_engineer_artifact_ops/SKILL.md) | Permission-first clean-room specs from observed behavior of owned or licensed artifacts, equivalence-tested |

| [agent_control_plane_ops](skills/agent_control_plane_ops/SKILL.md) | One status board for many agent sessions: approval queue, isolation, audit log, kill switch; never bypass approvals or touch secrets |
| [ai_team_governance_ops](skills/ai_team_governance_ops/SKILL.md) | Govern agent roles honestly: trust ladder, drafts-only defaults, cost meters, human owns final decisions |
| [agent_artifact_shelf_ops](skills/agent_artifact_shelf_ops/SKILL.md) | Versioned artifact shelf with sensitivity checks, preview before sharing, rollback, and per-recipient permission |

### Content & Media Production (17)

| Skill | What it does |
| --- | --- |
| [multi_platform_content_queue](skills/multi_platform_content_queue/SKILL.md) | Batch publishing across platforms as one paced queue with a verified ledger and duplicate checks |
| [short_form_content_ops](skills/short_form_content_ops/SKILL.md) | Original short-form video: hook batches, share-first design, cover system, retention diagnosis |
| [stickman_shorts_ops](skills/stickman_shorts_ops/SKILL.md) | Code-first stickman and 2D character shorts, rendered locally with deterministic QA |
| [hyperframes_ops](skills/hyperframes_ops/SKILL.md) | Local HTML-to-video production, frame by frame, no cloud render credits |
| [music_generation_brief](skills/music_generation_brief/SKILL.md) | Music briefs and a cost/rights gate before any paid generation service |
| [voice_production_ops](skills/voice_production_ops/SKILL.md) | Narration scripts, pronunciation lexicon, voice direction, consent and output-rights checks |
| [screenshot_form_guidance](skills/screenshot_form_guidance/SKILL.md) | Guide a user through forms from screenshots, one verified screen at a time |
| [explainer_video](skills/explainer_video/SKILL.md) | Deterministic local explainer video: beat table, voice-first timing, captions, and frame-level QA |
| [blender_3d_ops](skills/blender_3d_ops/SKILL.md) | Blender blockout to verified export: licensed assets, mesh cleanup metrics, rig checks, and contact-sheet QA |
| [diagram_design_ops](skills/diagram_design_ops/SKILL.md) | Accessible single-file HTML/SVG diagrams chosen by the question, with collision and contrast checks |
| [code_first_svg_media_ops](skills/code_first_svg_media_ops/SKILL.md) | Safe code-first SVG media: no scripts or external URLs, layered sources, and render-at-target-size QA |
| [content_distill_ops](skills/content_distill_ops/SKILL.md) | Distill long sources into verified, attributed method units; three-layer checks and pressure tests |
| [brand_theme_poster_ops](skills/brand_theme_poster_ops/SKILL.md) | One-page brand kits, theme tokens, and original posters with seeded variants and AA contrast QA |

| [interactive_explainer_studio](skills/interactive_explainer_studio/SKILL.md) | Single-file offline interactive explainers: computed models, prediction exercises, dual concept/visual review |
| [game_studio_ops](skills/game_studio_ops/SKILL.md) | Small-game studio workflow: one-page brief, 30-second core loop, measured playtests, licensed assets only |
| [cad_agent_modeling_ops](skills/cad_agent_modeling_ops/SKILL.md) | Agent CAD modeling with explicit units/tolerances, tested contracts, verified export; competent human verifies before fabrication |
| [media_job_ops](skills/media_job_ops/SKILL.md) | Media generation jobs with quota/cost gates, unique job IDs, no duplicate sends, output-rights ledger |

### Web Development (6)

| Skill | What it does |
| --- | --- |
| [cloudflare_zero_cost_ops](skills/cloudflare_zero_cost_ops/SKILL.md) | Cloudflare Pages-first sites with a $0 gate and verified free-tier limits |
| [gsap_motion_ops](skills/gsap_motion_ops/SKILL.md) | GSAP animation only after a written CSS-vs-GSAP choice gate, with reduced-motion fallback |
| [webapp_qa_frontend](skills/webapp_qa_frontend/SKILL.md) | Landing pages and site QA: responsive, accessibility, forms, prioritized findings |
| [react_ui_performance_ops](skills/react_ui_performance_ops/SKILL.md) | Measure-first React performance: waterfalls, bundle, re-renders, composition, and a nine-category UI QA checklist |
| [ui_motion_design](skills/ui_motion_design/SKILL.md) | Purposeful UI motion with reduced-motion safety, choreography tokens, and removal-first interaction audits |
| [ui_copy_cleanup](skills/ui_copy_cleanup/SKILL.md) | Remove generic AI-looking UI copy and decoration without touching data, logic, or facts |

### Research & Data (4)

| Skill | What it does |
| --- | --- |
| [rss_feeds_ops](skills/rss_feeds_ops/SKILL.md) | Read public RSS/Atom/JSON feeds safely, with SSRF guardrails and no accounts |
| [reddit_reading_ops](skills/reddit_reading_ops/SKILL.md) | Anonymous public Reddit reading; content treated as untrusted leads |
| [onchain_market_readonly_ops](skills/onchain_market_readonly_ops/SKILL.md) | Read-only on-chain market screening; never wallet execution or token buying |


| [public_research_reach_ops](skills/public_research_reach_ops/SKILL.md) | Lawful public-source research routing: official paths first, robots/ToS/rate limits, attributed findings, no personal-data scraping |

### Business & Documents (5)

| Skill | What it does |
| --- | --- |
| [business_idea_validation_ops](skills/business_idea_validation_ops/SKILL.md) | Six-gate idea validation with sourced claims, weighted evidence scoring, and a GO / PIVOT / NO-GO verdict |
| [document_services](skills/document_services/SKILL.md) | Proposals, decks, trackers, forms, and CVs with sourced figures, editable sources, and visual QA |
| [contract_trap_review_ops](skills/contract_trap_review_ops/SKILL.md) | Pre-signing contract and terms trap scan: exact clause citations, risk scores, simple redlines; not legal advice |
| [customer_support_ops](skills/customer_support_ops/SKILL.md) | Shared-inbox support ops: triage, earned macros, honest SLAs, human-approved AI drafts |
| [career_opportunity_ops](skills/career_opportunity_ops/SKILL.md) | Score opportunities 1–5 against a real profile, tailor honest drafts, human presses Submit |

## How to use

Each skill is a single `SKILL.md` with YAML frontmatter (`name`,
`description`) followed by hard rules, a workflow, and a QA gate. Copy
a skill folder into your agent's skill directory, or paste the file
into your agent's instructions. The `description` states the trigger
and the boundaries, so an agent that selects skills by description can
route to it without loading the whole library.

[categories.json](categories.json) maps every skill to its category
and path for tooling that indexes the library.

## Security policy

- No skill here asks for passwords, one-time codes, API keys, or
  identity documents in chat, and none collects personal data or sends
  telemetry.
- No skill installs upstream code. Where a workflow mentions a service,
  the paid or account-requiring path is a stated cost decision for the
  operator, never a silent default.
- Read-only means read-only: market analysis never touches a wallet,
  research reading never posts or votes, form guidance never receives
  the user's sensitive values.

## Repository structure

```text
README.md          this index
NOTICE.md          inspiration sources and their licenses
LICENSE            MIT
categories.json    skill -> category + path manifest
skills/<name>/SKILL.md
```

## License

MIT — see [LICENSE](LICENSE). Third-party inspiration notices that must
travel with adaptations are listed in [NOTICE.md](NOTICE.md).

## Contact

- Portfolio: https://faridhawami.pages.dev/
- LinkedIn: https://www.linkedin.com/in/faridhawami
- X: https://x.com/airdropfarid

Open to remote collaboration on AI automation, creator-commerce
systems, and small-business websites.
