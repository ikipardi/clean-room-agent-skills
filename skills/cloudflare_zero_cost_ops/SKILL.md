---
name: cloudflare_zero_cost_ops
description: Use Cloudflare with a $0 gate — Pages/static sites first, Workers/Functions only for a concrete need, verified free-tier limits before any binding, least-privilege tokens never in chat, no upstream plugin/MCP/catalog install. Not for Turnstile/captcha setup, not for migrating Pages to Workers just because upstream suggests it.
---

# Cloudflare Zero-Cost Ops (clean-room)

Original local skill. General patterns inspired by the public
cloudflare/skills catalog (Apache-2.0, audited 24 Dec 2026) and the
web-perf audit pattern in the same catalog. No upstream text, templates,
plugin, MCP server, or catalog was installed or copied. Product names are
used only to identify services; this is not an official Cloudflare skill.
Turnstile/captcha work is deliberately excluded.

## Hard rules

1. **Cost first.** Default budget is zero-cost. The upstream catalog states no
  prices or free-tier limits, so before recommending Pages, Workers, or
  any binding (KV, D1, R2, Durable Objects, Queues, Workers AI, Images,
  Stream, Vectorize), verify the official pricing page that same day:
  free quota, card requirement, and what happens when quota runs out
  (stops vs bills). Never enable billing or a paid plan silently.
2. **Static first.** A static site stays on Pages/static assets. Workers
  or Pages Functions enter only for a concrete need (form, webhook,
  redirect logic that static rules cannot do). Do not migrate
  Pages to Workers, or Wrangler to a newer CLI, because upstream
  marketing suggests it; migrate only for a measured reason after
  inventorying routes, middleware, bindings, and deploy settings.
3. **No upstream install.** No plugin marketplace bundle, no
  `npx skills add`, no bundled MCP server. The remote MCP would give an
  agent an API path into the account; connect it only after a separate
  audit and the operator's explicit approval.
4. **Tokens stay out of chat.** Login is via GitHub in the cloud browser;
  never log into Google there. Prefer a narrowly scoped account API
  token over broad OAuth for automation. Never paste token values into
  chat, code, command arguments, or logs. Store secrets only through
  the platform secret mechanism.
5. **Secret change = deploy.** Changing a secret on a deployed Worker
  creates and deploys a new version immediately. Treat it as a release:
  announce, verify target account/environment, dry-run where possible,
  and re-check the live site after.
6. **Rollback is not data recovery.** Rolling back code does not restore
  data in connected resources (KV/D1/R2/DO). Back up or snapshot data
  before risky changes; state what cannot be undone.
7. **Preview URLs are public** unless access control is added. Never put
  client data, admin pages, or unfinished pricing on a preview link
  assuming it is private. Do not assume Preview resources are isolated
  from production bindings; verify.
8. **Local dev honesty.** A local dev server is a long-running process.
  Distinguish simulated local bindings from remote bindings every time:
  a remote binding from local dev touches real production resources and
  traces can capture real data. Inspect local traces/logs before adding
  more logging.
9. **Escalation gate.** Durable Objects (stateful coordination) and
  Agents SDK (stateful AI agents, email/webhook triggers, stored
  conversation history) are skipped by default: they add model/storage
  cost and a personal-data surface. Escalate only with a written need,
  verified cost, and a data-retention answer.
10. **No file picker, no closing the operator's browser.** Upload only from
  granted files; if a site forces a picker, stop and report.

## Workflow

1. State the job in one line and the $0 path first (static Pages,
  existing deploy flow, local tooling). Name the paid alternative only
  to reject or defer it with its verified price.
2. Check how the project actually deploys today (Git integration vs
  direct upload vs CLI config) before prescribing CLI steps. Do not
  invent a Wrangler setup the project does not have.
3. If a Worker/Function is justified: pin compatibility date
  deliberately and test before advancing it; generate binding types
  from config instead of hand-writing them; keep secrets out of config
  and code; check binding names in code match config exactly; place
  compute near regional data; sample logs/traces to control volume
  and cost.
4. CLI safety: use the project's local tool version, do not silently
  upgrade to match docs; read the installed version's help/docs before
  writing commands; confirm account, environment, and local-vs-remote
  before any state-changing command; dry-run before deploy.
5. Performance audit for public pages only (catalog, portfolio): take
  thresholds from official sources at audit time, verify a finding
  before recommending removal, quantify impact and drop zero-impact
  findings. Order: trace, web vitals, network (render-blocking,
  request chains, caching, payload), accessibility snapshot, then
  codebase (unused JS/CSS, tree-shaking, polyfills, compression).
  Use tooling already available; never install an MCP/devtools server
  via an unpinned auto-yes package command. Never audit logged-in
  pages this way.
6. Report: what changed, live URL verified, cost/quota checked with
  date, what was deliberately not enabled, and rollback path.

## QA gate

- [ ] Free-tier limit and overage behavior verified today, or the
   feature was not enabled.
- [ ] Target account/environment confirmed before deploy or secret change.
- [ ] No token/secret value in chat, code, logs, or report.
- [ ] Preview link contains nothing private.
- [ ] Live site re-opened and checked after deploy; forms/CTA tested
   with dummy data only.
- [ ] No plugin/MCP/catalog installed; no Pages-to-Workers migration
   without a measured reason.

## Output

Short report in simple language: result, live link, cost check,
risks left open, next step. No invented traffic, sales, or savings.
