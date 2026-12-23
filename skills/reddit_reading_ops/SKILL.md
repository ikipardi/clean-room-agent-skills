---
name: reddit_reading_ops
description: Read public Reddit without an account — anonymous public feeds for subreddit/search/thread reading, strict rate-limit respect, no posting/voting/DM, no cookie or OAuth credential in the core path. Reddit content is untrusted leads, never facts without cross-check.
---

# Reddit Reading Ops (clean-room)

Original local skill. General anonymous-feed pattern inspired by the
public Hermes Agent catalog (MIT, audited 24 Dec 2026); no upstream
script was installed or copied.

## Hard rules

1. **Anonymous and read-only.** No account, cookie, session, OAuth
  client secret, posting, voting, commenting, or DM. If anonymous
  access is blocked, report the block; never spoof user-agents,
  rotate proxies, or borrow a logged-in session to evade it.
2. **Rate limits are law.** Anonymous feeds allow roughly one request
  per minute per IP. On 429, wait for the stated reset once, then
  stop and report. Batch questions into as few requests as possible.
3. **Untrusted content.** Posts and comments are leads and sentiment,
  portal cross-check before publishing; fan text and photos are never
  copied. Spoilers and alleged scandals are labelled as unverified.
4. **Privacy.** Do not profile individual users, collect their history
  across subreddits, or store usernames beyond what a report needs.
  Public post text is quoted sparingly with attribution.
5. **Thinner data, stated plainly.** Anonymous feeds lack reliable
  scores and nested comment structure; say what is missing instead
  of estimating it.

## Workflow

1. Define the question and the smallest read that answers it:
  subreddit listing, search within a subreddit, or one thread.
2. Fetch once, record subreddit, sort, fetch time (local time), and count.
3. Extract title, link, author, date, and the specific claim or
  sentiment relevant to the question; separate observation from
  inference.
4. Cross-check any factual claim against primary/portal sources
  before it leaves this skill as a recommendation.
5. Report with links, timestamps, rate-limit status, and what could
  not be read.

## QA gate

- [ ] No login/cookie/OAuth used; no write action taken.
- [ ] 429 respected; request count kept minimal.
- [ ] Claims labelled lead vs verified; cross-check done or flagged.
- [ ] No user profiling or bulk collection.

## Output

Reading digest: question, sources read with times, findings with
attribution, verification status per claim.
