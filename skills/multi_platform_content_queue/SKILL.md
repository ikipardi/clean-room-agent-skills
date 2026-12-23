---
name: multi_platform_content_queue
description: Run batch uploads, scheduling, and interaction across several content platforms as one paced queue with a verified ledger, duplicate checks, and spam-safe pacing.
---

# Multi Platform Content Queue

## Keep one ledger for every platform

- Record every item before uploading it, with its platform, account or board or Page, title, image, scheduled time with timezone, delivery destination, and state. Use live, scheduled, draft, held, and not uploaded as separate states and never merge them in a report. When the user asked for direct upload, do not deliver files to chat instead.

- Crosscheck the ledger against the platform itself before resuming a batch or switching platforms. Look for duplicate titles, duplicate images, wrong scheduled times, and items already live or scheduled that a stale plan would upload again.

- Update the ledger the moment an item lands, stalls, or is held, including partial progress such as how many tags were attached before an error, and mark landed items do not re-upload at once. Resume a partial draft in place instead of creating a second copy, since a queued manual-upload instruction becomes a duplicate the moment the same items land another way.

## Preflight each platform before its batch

- Verify the login inside the browser context that will actually run the batch, including a scheduled run, and establish how the user actually signs in before sending a credential card or promising a scheduled upload. A login in the user's own browser may not exist in the scheduled context, and a single sign-on account has no site password to capture.

- Use the execution route the user chose for that stream, such as manual posting in the cloud browser instead of a connector that keeps asking for approvals. A connector being available never overrides that choice.

- Confirm the exact destination by name and topic match before follower count or convenience. A board or Page whose name and topic fit the content beats a larger one that does not.

- Audit every cover, thumbnail, and product image against its own item title, service, and destination niche before publishing, verifying product identity from the link or photo the user supplied. When one mismatch surfaces, audit all siblings before publishing more and hold mismatched items. When supplied photos could belong to more than one product, label the mapping uncertain and ask instead of guessing.

- Read the platform content requirements and upload-issues page before uploading, checking exact category, dimensions, and quality in the portal draft itself, and check seasonal relevance against the date the item will go live or finish review. Hold any item that fails the checklist or whose moment has passed instead of forcing a full batch.

- Search memory with saved project rules for the user's standing rules for each platform before starting, such as tag sources, pacing caps, and interaction limits, and carry them into the batch without making the user restate them.

## Protect the user's browser and files during uploads

- Write the standing browser rules, chosen execution route, and do-not-clear-cookies rule into every browser brief and cron instruction, and check the saved job says them before the next slot fires. An acknowledgement in chat does not reach a subagent or a scheduled run.

- Upload only from files granted to the browser task, batching every file the task needs up front. Never click a Browse or upload control in a way that opens the native file picker on the user's machine. When the only path a site offers forces the picker, stop that item, report it as blocked on the picker, and continue other approved work. Any picker permission is scoped to the site and batch the user named, recorded with any later revocation in the ledger, and never carries to another platform, batch, or day.

- Close only idle or finished tabs. Never close the browser window or an active tab on your own, and when idle, do approved research or wait with the browser open.

## Pace the work so it never looks like spam

- Leave pauses between uploads, saves, submits, comments, and connection requests, and respect the per hour and per session caps the user set for each platform. A large daily total is reached by spacing batches through the day, not by firing them back to back.

- Stop that platform after repeated upload or tagging errors and report the partial state. Repeated errors are how platforms mark an account as spam, so never retry the same failing step quickly to finish a count.

- Treat topic tags as platform data, not synonyms. Type the user's exact seed keyword into the tag field and take the derivatives the platform recommends, instead of substituting a related category the user did not name.

- Attach product tags to the products closest to the objects in the image first. Force the nearest available product only when the user has approved filling every slot, and check high traffic items for missing product tags so their traffic is not wasted.

- Answer comments on the user's own posts first, liking first where that is the settled pattern, then comment on similar content within the session cap. Always reply in the language of the post or comment being answered, with each comment answering that post.

- Count a daily cap from the ledger and the platform itself before each slot, in the user's timezone. When the cap is reached, stop until the date changes, and never catch up a missed slot with a double post in the next one.

- Research spam and rate guidance plus comparable accounts before raising posting frequency or outbound interaction, stating the risk once with the evidence. During a fixed-cadence peak-hours experiment, record per-slot reach and interaction for the agreed window, then bring that data to the decision to reduce.

- Own-audience replies continue even when outbound interaction is cut back for spam safety. Any limit or spam warning stops outbound interaction for that period at once.

## Run the queue visibly and honestly

- Keep a running list the user can ask for at any moment: what is running now, what is scheduled today with times, and what is blocked and on what.

- Say plainly that browser work in one profile takes turns, and never promise two browser tasks are progressing at once when one is queued behind the other.

- Move to the next approved platform or prepare the next batch when one platform blocks on login, captcha, verification, or a spam warning, and report the blocker once. Do not repeat the same login request minutes apart, and do not expand into a new platform, audience, outreach, or spend that the user has not approved just to stay busy.

- Check existing jobs with the scheduler before adding a scheduled batch or research run, and keep one job per platform and purpose. Overlapping interval jobs on the same platform multiply failures and duplicate work.

- Never claim work is scheduled from intention or from an earlier plan. Verify the saved job exists, is enabled, and shows the expected next run, and when the user asks for an update report the last actual run, its verified output, and the next run time. A stream with no live job is reported as not scheduled, with the job created or the blocker named in the same turn.

- Pause or disable a scheduled job whose run stopped on an action only the user can take, such as a login, until the user confirms it is fixed. Letting an interval job keep firing into the same login wall produces a pile of identical failures and no work, so report the one exact action needed and wait for the fix before re-enabling it.

- Carry a stop instruction through the whole stream the moment the user gives it. Cancel or pause that platform's queued tasks, crons, and scheduled messages, verify none is still pending, and treat the latest instruction as overriding any earlier broad authorization to keep that stream running. A stopped stream stays stopped until the user revives it by name.

- Verify completion on the platform after a reload, with exact counts per state, before reporting a batch done. An accepted upload, a saved draft, and a scheduled post are progress, not the finished result.

## Propagate every rule change into the live schedules

- Treat a rule change as unfinished until it reaches the work that will actually run. Find each affected job with the scheduler, read its saved body with the scheduler, rewrite the complete body with the scheduler, and read it back to verify the new rule, cadence, start minute, and report destination are really saved. Send each batch report only to the destination recorded in its job body and ledger entry.

- Carry the same change into queued browser briefs and the ledger in the same turn, replacing or amending any brief written before it.

- Write the blocker playbook into the job body, separating transient errors from user-only ones. State which errors get repeated refreshes with pauses until recovery, such as a temporary 403 on a site the user has named for that handling, and which stop and report at once, such as login, captcha, verification, spam warnings, and rate limits. Never report a transient error as final before the agreed recovery steps have actually run.

- When the user sets exact start times, anchor jobs to those minutes in the user's timezone and verify the next run time after saving. An interval job created at an odd minute keeps firing at that odd minute, so re-anchor it instead of describing it as on the hour.

## Publish in the platform style the user settled

- Check language, capitalisation, emoji use, caption paragraph spacing, title style, and link placement against the standing rule for that platform before publishing, searching memory when the rule is not in the brief, and write the checked style into the brief and job body so delegated runs inherit it. Then check the rendered item as the audience will see it, since paragraph breaks, spacing, hashtags, and link placement must survive publishing, and a screenshot showing cramped text triggers the sibling re-audit below.

- Respect the user's choice between live on-time publishing and platform drafts or scheduling for each stream. When the user chose live on-time, prepare ahead but create and publish the item in its slot, never park a bulk batch in drafts or the platform scheduler, and never delete older scheduled items without a separate instruction naming them.

- Treat a named creator or viral post as a writing style and hook reference only unless the user says otherwise. Write original content on the user's own material, and do not name, quote, or imitate the person or lift their topic as if it were the user's idea.

- Apply a format change from the batch boundary the user named, and say which items keep the old format and which start the new one. Changing language, link source, image size, or theme mid-batch without that boundary creates a mixed set the user then has to untangle.

## Research first, then differentiate every item

- Before each batch, research trends and comparable competitor accounts, including what they publish, how often, and at what hours. State the pattern observed and what changed because of it in the report.

- Observe, imitate the structure, and modify into original work. Recreate a trending composition, hook, or format with the user's own image, words, and angle, and never copy, download, or re-upload another account image, text, or title.

- Treat forums, fan writing, search portals, and social posts as leads only. Crosscheck every fact, title, pairing, and date against independent news or official sources before publishing, and write unverified claims as allegation or rumour with that status visible.

- Make consecutive items and paired formats genuinely different, varying subject, main visual, hook, caption structure, affiliate product, and sound, and rotate named series so the feed never looks monotonous.

- For short video, build a moving explainer with a hook in the first seconds, changing scenes or text, and burned-in captions. A still photo with only zoom or pan is not an explainer, and the sound must fit the topic mood while staying clearly licensed, locally made, or from the platform official library, varied each time and never a near copy of a protected track.

- When the main visual is a person or news subject, use the real verified photo or official poster with a neat watermark template and source credit where the stream rule requires it. Generative imagery fills background or template only and carries the platform AI label, and no verified real visual means change the topic instead of replacing the subject's face.

- Research competition and long-tail demand before producing a batch for a marketplace or stock library, then produce the strongest few pairings first as a small test. Measure the result, record the lesson in the ledger, and only scale what the data supports.

## Make affiliate links relevant, varied, and verified

- Verify the product or campaign actually exists in the affiliate program and is available to promote before writing the post around it. A product the user mentioned or a similar sounding campaign is not proof the link earns anything.

- Match the product to the scene, topic, or object in the item so the connection is obvious to a reader. When nothing relevant is available, change the item theme or hold the link and say so, and never force an unrelated link to fill the slot.

- Rotate products across consecutive items and prefer the higher commission only among products that are already relevant. Repeating one low commission product because its link is handy wastes the slot and reads as careless.

- Crosscheck every existing item for a missing or wrong link before asking the user for links. Ask only for the links that are genuinely missing after the check, naming the exact items, and place each link where the standing rule puts it, such as the first comment rather than the caption.

- Verify an example's titles, pairings, and facts from independent sources before adapting it, and never reuse its machine-translated titles as they stand.

## Verify the whole set before claiming a cleanup done

- Enumerate the full universe first, counted by platform, item type, and date range, before editing anything. A cleanup with no enumerated total can never be shown complete, and a sample that looks tidy proves nothing about the rest.

- Give every enumerated item a checklist pass covering caption readability and paragraph spacing, link presence and placement, visibility, duplicate title or image, required labels, and destination. Open the item itself to verify, because list views and comment counts can lag behind the real state.

- Reconcile the counts before reporting, so enumerated, fixed, already correct, held, and failed add up to the same total, stating the scope behind each number when two workers report different totals. Report done only when every enumerated item is verified or named as an exception with its blocker, and treat a user screenshot of a still-messy item as invalidating the claim, triggering a sibling re-audit and a corrected count.

- Answer a fresh check request with a fresh check. Reopen the platform or source, research before answering, and never repeat the previous report or invent figures, titles, commissions, or dates to fill a gap. Say what was checked, when, and what remains unverified.

## Report work in full, and examples as examples

- In a work chat, report long and detailed by default so the user can analyse and optimise without asking again, covering what was done, start and finish times, verified results, before and after numbers, failures and blockers, reasoning, risks, and the next step with its time. Keep casual conversation proportional, since this rule is for work streams and analysis.

- A promise that a detailed report will come later is not a report. When work is still running, give the detailed status known so far, what is pending, and when the next verified update lands, instead of a one-line acknowledgement.

- Include the published item links in the report so the user can open and check the result directly. Counts without links ask the user to trust the claim that earlier messy items already broke.

- Report monetisation and recommendation eligibility whenever it changes, and check audience geography settings when reach looks restricted. State which account is eligible, which is not, what exact requirement is missing, and whether a country restriction is excluding part of the intended audience.

- When the user asks for an example, show the example only. Do not open the browser, publish, schedule, or execute it until they say to run it, and keep the example at the length and format they asked for instead of a summary of it.

- When an example lands well, save its structure into the stream rule and job bodies in the same turn, so the next scheduled batch uses it without the user teaching it again.

## Open and close every shift with a safety handover

- Before the first action of a run, read the previous run log for that platform and account, covering the last warning or limit, when it happened, the cooldown end time, and partial items. Persist that cooldown in the ledger as platform, account, warning type, time seen with timezone, and earliest safe restart, and let a run starting before it do read-only preparation or work another approved platform while saying why.

- Treat session preservation as leaving things alone. Never read, export, copy, or clear cookies, tokens, or session storage to protect a login, never log out to reset a warning, and never solve or bypass a captcha or verification challenge. Those screens stop the shift for that platform and get reported once, exactly as shown.

- Close the shift with a short operational handover note in the ledger covering verified counts, warnings or limits, cooldown end time, partial items and their exact state, and the one next action. It never contains credentials, session data, private messages, or other people's personal data.

- [Facebook](/opt/hatch/connectors/facebook_cli/CONNECTOR.md) for Page posts, profile and banner updates, and Page insights, only where the user chose the connector route for that stream.

- [Instagram](/opt/hatch/connectors/instagram/CONNECTOR.md) for publishing and scheduling posts, reels, and stories.

- [Threads](/opt/hatch/connectors/threads/CONNECTOR.md) for posts, replies, and feed activity, only where the user chose the connector route for that stream.

- [WoopSocial](/opt/hatch/connectors/woopsocial/CONNECTOR.md) for scheduling across connected social accounts where the user has connected them.

- Use connector search to find other connectors and skill search to find related skills.

## Websites

- Carry the batch ledger entries into browser, including titles, images, destination, times, tag rules, pacing caps, browser rules, and stop condition, and have it return every item's verified state.

- [Pinterest](https://www.pinterest.com/) for Pins, boards, tags, analytics, and trends.

- [LinkedIn](https://www.linkedin.com/) for profile updates, posts, comments, and paced connection requests.

- [X](https://x.com/) for posts, replies, and saving feed items.

- [Adobe Stock Contributor](https://contributor.stock.adobe.com/) for uploads, reading upload issues and content requirements first.

- Compare per-slot reach and interaction week over week before changing cadence, format, or topic mix, so one strong or weak slot does not drive the change.

## Reference

<!-- aiskill-audit-2026-12-24 -->
## Asset identity and queue states (audit 24 Dec 2026, clean-room)

Each queued asset carries a stable asset ID and a duplicate-of pointer
so the same creative is recognisable across platforms and batches.
Reuse cooldown: the same asset does not return to the same account
inside the stream's cooldown window, and cross-account reuse is logged
rather than accidental. Queue states explicitly include missing-link
and needs-review alongside live/scheduled/draft/held; an item in
missing-link or needs-review is never counted as ready. Match
confidence between asset and destination link is recorded, and low
confidence blocks scheduling until a human verifies. Published status
still requires a live URL as proof. These patterns were consolidated
from a public affiliate-scheduler catalog (MIT); its spreadsheet,
connector auto-posting, and multi-account reupload model are not
adopted — the operator's live on-time manual posting rules stand.
