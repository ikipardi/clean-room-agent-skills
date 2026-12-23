---
name: public_research_reach_ops
description: Research across public platforms through one entry point — route each question to official connectors or public search, run a doctor check per channel, and keep a de-duplicated source ledger. Use for trend, competitor, and community-signal research. Public and lawful sources only; no cookie export, no scraping gated platforms, no bypassing logins, paywalls, captchas, or anti-bot measures.
---

# Public Research Reach Ops

One research entry point that routes each question to the few channels most
likely to answer it, checks each channel's real status before relying on it,
and records sources in a ledger so the next run does not repeat this one.
Research means reading public information lawfully — never extracting
access the operator does not have.

## Hard rules

1. **Official, lawful routes first.** Order: official connectors already connected, then public
   web/social search, then pages genuinely open to the public, then a live browser session for
   current state. Login-gated platforms only via an official connector or the operator's own
   already-signed-in session — never exported cookies, which are credentials and are never
   requested, exported, or stored for research.
2. **Respect each source's rules.** Obey robots directives, terms of service, and rate limits. No
   scraping against a platform's terms, no second accounts to dodge limits, no proxies or anti-bot
   bypass, and no circumventing paywalls, logins, or captchas. A blocked channel is reported as
   blocked, not worked around.
3. **Read-only by default.** Research does not imply liking, commenting, following, messaging, or
   posting. Polite interaction only when the task asks, is relevant, is paced, and matches the
   post's language.
4. **One question, only the channels needed.** Pick the 2–4 channels most likely to answer, record
   why, and stop when evidence suffices or channels are exhausted. Never sweep every platform
   because it is possible.
5. **No personal-data harvesting.** Research topics, not people: no collecting/profiling others'
   personal data, no bulk profile scraping. Skip any candidate tool that takes or sends personal
   data from a device (files, contacts, messages, photos, location, clipboard, passwords, tokens,
   cookies, browser history, third-party telemetry, broad filesystem access, unbounded shell).
6. **Cost first.** Zero-cost by default. A paid API, scraper, trial, or new API key needs the
   operator's explicit approval; keys never pass through chat, only an official connector or secure
   credential store.
7. **Claims are not evidence.** Earnings screenshots, star counts, and testimonials are labeled
   third-party claims. Decision figures are verified against primary sources; every finding carries
   attribution (author, date, URL).

## Doctor check

Before repeated or scheduled research, record each channel's honest status
for this run: `ready` (verified working this run); `needs-official-login`
(operator must connect via the official route — do not promise it works
before it is proven); `limited` (partial only, e.g. first-page feeds or top
results — state the limit); `blocked` (403, captcha, rate limit, spam
warning — stop for that channel, never evade via other accounts/proxies,
and report). Never inherit yesterday's status blindly, and verify account
identity (personal profile vs managed page) before acting in the
operator's name.

## Workflow

1. **Frame the question:** one sentence plus the decision the answer will drive. Without a decision,
   narrow the research or defer it.
2. **Route to channels:** tools/skills to code hosts and communities (read README and license before
   trusting a repository), trends to public trend/social search, programs/products to their official
   pages.
3. **Collect into a ledger:** title, author, date, URL, one-line summary, status `new` /
   `similar-to-existing` / `skipped-reason`. Cross-check existing skills/ledgers before calling
   anything new.
4. **Audit candidates:** license, language and actual code, install scripts, paid sponsors,
   API-key/cookie requests, result claims. No license means do not copy; only the general concept
   may be adapted clean-room.
5. **Synthesize, do not dump:** what was checked, skipped and why, new and worthwhile, and still
   unverified — with citations. Never paste raw post text into files or reports.
6. **One follow-up step:** adapt into a skill, save to an idea bank, interact politely where
   warranted, or stop because nothing is new — recorded in the run ledger either way.

For trend briefs, lock an explicit window (default last 30 days, start/end
dates stated) so old trends cannot pose as current; outside-window material
is labeled context. Separate editorial signal (articles/rankings) from
community signal (posts people actually published); never merge into one
score. Visible public signals (upvotes, likes, views, comments, real money
staked in prediction markets) only order the reading — they prove nothing
true, safe, or profitable. Beware window bias: seasonal/viral topics always
win 30 days, so compare a longer window before evergreen decisions.
Channels needing private login, exported cookies, or a paid key are skipped
and recorded as coverage limits. Pacing: spaced interactions, small volume,
no mass template comments or follow/unfollow churn; repeated errors, spam
warnings, captchas, or sign-outs mean stop and report, failures written as
failures.

## QA gate

- [ ] Channels lawful, public or officially connected, within terms, robots directives, and rate
      limits
- [ ] No cookies exported; no paywall/login/captcha/anti-bot bypass; no alternate accounts or
      proxies used to evade a block
- [ ] Doctor status recorded per channel this run, limits stated
- [ ] Ledger complete (title, author, date, URL, status); duplicates cross-checked before anything
      was called new
- [ ] No personal data collected/profiled; raw post text not copied
- [ ] Claims labeled; decision figures verified at the primary source
- [ ] Output states checked, skipped with reasons, new findings (or explicitly none), actions with
      evidence, next-run channel status

## Attribution

Original playbook. The general concept — one entry point routing search and
reading across many platforms, with a doctor command reporting each
channel's status — was inspired by public research on
Panniantong/Agent-Reach (MIT, verified from its LICENSE file, Copyright
2025 Agent Eyes). The 30-day community-signal brief pattern was inspired by
mvanhorn/last30days-skill (Python; MIT according to the source post, not
verified from its LICENSE file). No upstream code, text, or backend lists
were copied; neither project was installed, cloned, forked, or run, and
upstream routes requiring logins, exported cookies, or paid keys were
deliberately not adopted.
