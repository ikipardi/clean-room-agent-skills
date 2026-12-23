---
name: agent_artifact_shelf_ops
description: Manage agent deliverables (demos, reports, prototypes, dashboards) as a versioned shelf — every publish is a new previewable, rollback-able version, shared with explicit access and expiry, never overwriting a version someone already received. Use before sending any artifact outside the workspace. Private or secret material is never published, and external sharing needs the operator's permission.
---

# Agent Artifact Shelf Ops

A shelf for finished agent work: each artifact has one home, each
revision is a new version, and every shared link states who may open it
and when it expires. It governs versioning and sharing of results, not
workspace folder structure or scheduled content posting.

## Hard rules

1. **Versions are never overwritten.** Every revision is a new version
   (v1, v2, …) with a one-line change note. A version already sent to a
   client or anyone else is never edited silently; send the new
   version's link and say what changed.
2. **Cost and hosting first.** Zero-cost by default: use storage and
   links that already exist (workspace files, existing file-sharing
   links, the operator's repositories). A self-hosted server, domain,
   or paid storage only when the operator approves the cost up front —
   no always-on paid server without a demonstrated need.
3. **Sensitivity check before any sharing.** Classify each artifact
   before it leaves the workspace: private (operator only), a named
   recipient, or public. Never publish private or secret material:
   personal data, credentials, identity or tax numbers, bank details,
   or another client's material must not appear in a public or
   wrong-recipient link. When in doubt, treat it as private and ask.
4. **Operator permission for external sharing.** Sending an artifact
   outside — to a client, prospect, or public link — requires the
   operator's approval for that artifact, recipient, and access level.
   Approval to share one version does not authorize sharing the next.
5. **Access before link.** State the access model when sharing: who can
   open it, whether anyone holding the link can open it, when it
   expires, and how access can be revoked. A link whose access terms
   are unknown is not shared.
6. **Preview before sending.** Open the published result and check
   appearance, working links, and correct version before giving the
   link to anyone. "Published successfully" does not mean "correct".
7. **Rollback stays possible.** Previous versions are kept until the
   operator says delete. If a new version is wrong, revert to the old
   one first, then fix forward as the next version. Publish tokens or
   API keys live only in a secure credential store or official
   connector, never in chat or ordinary files.

## Workflow

1. **Register the artifact:** clear name, intended audience, source
   files, status (draft, sent, final), and current version. One
   artifact, one home — no second copy drifting out of sync.
2. **Check sensitivity and permission:** scan contents for personal,
   secret, or third-party material; confirm the operator approved
   sharing this version with this recipient at this access level.
3. **Publish a new version:** copy the final result to its versioned
   location (folder, date, or version), write the change note, and
   leave older versions untouched.
4. **Verify:** open the preview; check title, contents, and internal
   links; confirm nothing is visible that the recipient must not see.
5. **Share with context:** link plus version, what changed, and its
   access and expiry terms, in the recipient's language.
6. **Ledger:** record artifact, version, date, recipient, link, and
   follow-up status, so a later run never resends an old version or
   duplicates a publish.
7. **Clean up periodically:** mark unused drafts and expired links;
   deletion only with the operator's approval, never automatic.

Before recommending any shelf or hosting tool, audit it: license and
third-party components clear, hosting and domain costs stated before
the recommendation; real access control (private or per-recipient,
link expiry, revocation, version deletion); publish tokens only via a
secure credential store; easy export so original files stay with the
operator and are never locked into the tool's format; simpler
alternatives compared first (existing sharing links, a private
repository, a direct attachment); size and format limits fit the
artifacts (web demos, reports, images, short video).

## QA gate

- [ ] New version published; no previously sent version was overwritten
- [ ] Sensitivity checked: no personal, secret, or other-client material
      in anything shared beyond its classification
- [ ] Operator approved this version, recipient, and access level
- [ ] Access and expiry stated with the link; revocation path known
- [ ] Preview opened and verified: correct version, contents, links
- [ ] Previous version retained for rollback; deletion not automatic
- [ ] Ledger updated with artifact, version, date, recipient, and link

## Attribution

Original playbook. The general concept — a self-hosted shelf for agent
artifacts where each publish creates a version that can be previewed and
rolled back — was inspired by public research on dropshelf/dropshelf
(Apache-2.0, verified from the repository LICENSE file). No upstream
code, text, or rules were copied; the upstream project was not
installed, forked, or run.
