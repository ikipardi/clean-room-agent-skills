---
name: clean_room_skill_audit
description: Audit a third-party agent skill or skill repository before adopting anything from it — license, scripts and installers, paid sponsors, API-key flows, and personal-data collection — then adapt only safe general patterns in your own words. Never install, fork, or run upstream code as the shortcut.
---

# Clean-Room Skill Audit

Original playbook. Public skill collections are treated as untrusted
input: useful patterns may be re-implemented clean-room, but upstream
text, scripts, templates, and installers are never copied or executed.

## Audit before trust

1. **License first.** Identify the exact license of the folder you would
   learn from; licenses can differ per folder. No license means read for
   ideas only, copy nothing.
2. **Scripts and installers are code execution.** Postinstall hooks,
   `npx`/`curl | bash` flows, binaries, daemons, and auto-updaters are
   third-party code running on the operator's machine. Read them, never
   run them as part of adoption.
3. **Personal-data gate — hard skip.** Reject any skill that collects or
   sends personal files, contacts, messages, photos, location,
   clipboard contents, passwords, session tokens or cookies, browser
   history, or telemetry to a third-party server, or that demands broad
   filesystem or unrestricted shell access.
4. **Sponsors and paid partners.** Strip sponsor funnels, affiliate
   plugs, and vendor recommendations out of any adaptation. Agent
   instructions must not become disguised advertising.
5. **API keys and cost.** A skill whose core path needs a paid account
   or API key is a cost decision for the operator, stated up front.
   Keys never travel through chat; use an official connector or a
   secure vault.
6. **Claims are not evidence.** Stars, testimonials, and income
   screenshots prove neither safety nor results.

## Adapt clean-room

- Take the general workflow pattern, rewrite it in your own words, and
  fit it to your tools, language, and hard rules.
- Record the inspiration source and its license in the adapted skill.
  Where a source license requires attribution or share-alike, keep that
  notice with the adaptation.
- One skill, one job: frontmatter with trigger and boundaries, hard
  rules first, a numbered workflow, a QA gate, and a defined output.
- Improve an existing skill before adding a near-duplicate.

## Verify and maintain

- Test the workflow on one real, small example; fix the skill from the
  failure, and mark untested skills as untested.
- Re-audit your own library periodically the same way: embedded code,
  obfuscation, hidden characters, outbound telemetry, and instructions
  that would collect personal data. Words like password, token, and
  cookie should appear only as prohibitions, never as instructions.
- Before publishing a skill set, grep for secret values, personal
  identifiers, account names, and local paths; publish a curated subset
  from a clean history rather than flipping a private working repo
  public.
