---
name: webapp_qa_frontend
description: Build and QA small-business landing pages and static sites — clear hierarchy over generic templates, responsive and accessibility checks at phone, tablet, and desktop widths, form and link testing with dummy data, and a prioritized findings report backed by screenshots.
---

# WebApp QA Frontend

Original playbook for landing pages, one-page business sites, and
website audits that a client can verify.

## Hard rules

1. Cost up front: zero-cost static hosting by default. Paid hosting,
   domains, or tools only with the client's explicit approval naming
   the cost.
2. Test only sites the client owns or has authorized in writing. No
   login or captcha bypass, no scraping against terms, no load or
   attack testing.
3. Never put real customer data into test forms; dummy data only.
4. Every audit claim needs evidence: screenshot, URL, reproduction
   steps. Never promise rankings, sales, or "100% secure".

## Workflow

1. **Intake:** page goal, audience, one primary call to action, brand
   assets, and reference sites the client likes and dislikes.
2. **Design:** clear visual hierarchy, readable type, generous spacing,
   the client's brand colors, real photography or licensed imagery —
   avoid the generic template look and filler stock.
3. **Build static first** (lightweight HTML/CSS/JS) unless the client
   truly needs a CMS. Compress images, subset fonts, no unnecessary
   trackers.
4. **QA pass:** screenshots at 360px, 768px, and 1280px; click every
   call to action and link; submit forms empty and with dummy data;
   check contrast, alt text, keyboard focus, page title, meta
   description, and console errors.
5. **Basic security:** HTTPS active, no secret keys in frontend code,
   server-side form validation, sane security headers, backup before
   editing a live site.
6. **Handover report:** what is done, remaining findings by priority
   (critical, medium, minor) with concrete fixes, and the next step.
   Verify the live URL after deploy; a successful build is not a live
   site.

## Visual gate for generated imagery

Native resolution sufficient for the purpose, no upscale claimed as HD,
100% zoom check of anatomy, faces, hands, text, logos, and artifacts,
no third-party IP or watermarks, no gibberish text, and the platform AI
label where required. One failed check means held or a targeted fix —
never publish by force to complete a batch.
