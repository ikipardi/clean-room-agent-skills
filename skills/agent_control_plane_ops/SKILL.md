---
name: agent_control_plane_ops
description: Supervise many concurrent agent sessions from one control board — visible status per task, workspace isolation, a centralized approval queue, diff review before merge, and a kill switch. Use when several agents or scheduled jobs run in parallel. Never bypasses approvals or credentials and never exposes a control server to the public internet.
---

# Agent Control Plane Ops

A control layer above existing agents, not a new agent: one board shows
every running session, approvals queue in one place, and each task works
in isolation until its result is reviewed. It governs supervision only —
not agent role design, harness tuning, or browser bridging.

## Hard rules

1. **Cost first.** Default to zero-cost using tools already available.
   Add a new control tool only when the approval queue is a proven
   bottleneck, not because it is trending; no paid relay or subscription
   before the need is demonstrated.
2. **One board, every session visible.** Each running task has a status
   line: workstream, start time, current stage, what it is waiting on,
   and the latest evidence. Silence is reported as stalled, never
   assumed to be progress.
3. **Isolation per task.** One task, one workspace, branch, or staging
   folder. Two agents never edit the same files at once; results are
   combined through review, not by overwriting each other.
4. **Centralized approval queue.** Outbound actions (publishing,
   uploading, pushing, sending messages) enter the queue with a one-line
   summary plus evidence (diff, preview, or link). The operator may
   approve from any device, but approval for one action never carries
   over to the next, and an agent never approves its own work.
5. **No bypass, ever.** The control plane never bypasses approval
   prompts, logins, or credential checks, and never accesses a secrets
   vault or stored credentials on an agent's behalf. Control extends
   only as far as the operator's own authority: it can surface, queue,
   pause, and stop work, but it cannot grant permissions the operator
   has not granted.
6. **Pairing material is a password.** Links, QR codes, or tokens that
   connect a phone or client to the work machine never enter chat,
   screenshots, or repositories. Remote access runs only over a trusted
   network (LAN or a private overlay network), never a port open to the
   public internet.
7. **Kill switch always available.** Every session can be stopped from
   the same board. Repeated errors or spam warnings mean stop and
   report, not blind retries.
8. **Audit log.** Every approval, rejection, stop, and merge is logged
   with who decided, when, and what evidence was shown, so any action
   can be reconstructed later.

## Workflow

1. **Inventory sessions.** List active workstreams and their schedules:
   what is running, queued, stalled, or finished. Refresh the board at
   every report.
2. **Split and isolate.** Break large work down per workstream; give
   each piece its own folder or branch and verifiable done-criteria.
3. **Parallelize only what is independent.** Tasks that share an account
   or files (one browser, one account) stay sequential with anti-spam
   pacing; only truly independent tasks run at the same time.
4. **Review before merging.** Read the diff or preview, pass the
   workstream's QA gate, then merge, publish, or push. A result without
   evidence is not finished.
5. **Report compactly.** One message to the operator: what finished,
   what awaits approval, and where anything is stuck — not a stream of
   notifications.

## QA gate

- [ ] Every running session has a current status line; none is silent
- [ ] No two agents share a workspace, branch, or account concurrently
- [ ] Each queued approval shows a summary plus evidence before decision
- [ ] No pairing link, token, or credential appears in chat, logs, or repos
- [ ] Remote access is private-network only; nothing faces the public internet
- [ ] Kill switch tested; repeated errors stop the session and are reported
- [ ] Audit log records approvals, rejections, stops, and merges with evidence

## Attribution

Original playbook. The general concept — a local control plane above
already-installed agents, with the same threads visible on desktop, web,
and phone and approvals possible from the phone — was inspired by public
research on pingdotgg/t3code (MIT, verified from its LICENSE file). No
upstream text or code was copied, nothing was installed, and its server
was not run.
