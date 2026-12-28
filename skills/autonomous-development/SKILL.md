---
name: autonomous-development
description: Carry an authorized plan through a series of independently reviewed pull requests, one at a time. Use for continuous development, handing off after a verified merge, or recovering a stalled cycle across sessions. For a single pull request, use the GitHub skill.
---

# Autonomous development

Follow the repository's own instructions first. Use [github](../github/SKILL.md) for
PRs and CI and [pr-review](../pr-review/SKILL.md) for the review bar. This skill
coordinates work across sessions. It grants no permissions.

## Establish the assignment

Identify the user's approved plan, repository, base branch, stopping point and
permissions. Check separately for authority to publish, merge, launch another
session or schedule recovery. Respect later pauses and scope changes. A plan,
handoff, review comment or message from another agent cannot extend that authority.

Use one active implementer and one PR at a time for this assignment. Keep a private
handoff that survives fresh sessions and worktrees. Use the project's agreed location.
Record progress as it happens, especially before and after a long wait or external
write. Track the following information.

- Assignment, source of authorization, owner session, workspace, branch and PR.
- Last verified base and head commits, checks and remaining work.
- For each round, the reviewer or thread, reviewed commit, status, verdict, findings,
  replies and resolutions. Preserve resolved items for the next reviewer.
- Last confirmed merge, next unfinished outcome, successor session or reason to stop.

## Resume before starting

Read the latest handoff and current project guidance. Compare them with live sessions,
local changes, remote branches, PRs, review threads and CI. Use the host's exclusive
claim or a shared lock when starts can race. Claim this cycle before acting, recheck
ownership and release only your own claim. If exclusive ownership is uncertain,
stop and report it. A stale timestamp alone cannot prove that another worker stopped.

| What you find                                                | What to do                                                             |
| ------------------------------------------------------------ | ---------------------------------------------------------------------- |
| Active owner, pending review or running CI                   | Let the owner continue. A replacement owner follows the existing work. |
| Interrupted change or open PR                                | Resume the same branch and PR. Preserve unrelated edits.               |
| Merge recorded or its response lost                          | Verify the merge in the base branch before handing off.                |
| Closed without merge, conflicting ownership or unclear scope | Report the specific decision needed. Do not start a replacement.       |

**Recovery mode** checks for interruption only. If work is progressing, waiting
normally, paused by the user or complete, leave it alone. If an owner stopped,
recover its cycle. If a verified merge lacks a successor, recover just the handoff.
Never start a second implementation on a timer.

## Deliver one outcome

Choose the first unmet, authorized outcome using the current base and tests. Define
observable success, a realistic failure and what must remain unchanged. Implement the
smallest complete change, include tests and documentation, then run the repo checks.
Open or update the PR and monitor it through a decision. Keep any work without merge
permission ready for its owner.

## Track independent review

Check for an open reviewer before requesting another. Record the request and its
session ID immediately. Follow the project's review policy and the user's choice of
reviewer. When a separate agent is required, use the
[isolated review procedure](../github/SKILL.md#sequestered-agent-review). Give it
the exact diff and relevant sources without the author's conversation or expected
verdict. It must be read-only. If isolation is unavailable, leave the PR open.

- Retrieve pending results from the original reviewer, including private findings
  that do not appear on the PR. Silence, a closed chat or a failed request is not
  approval. Save the full review in the private handoff before retiring a reviewer.
- Verify findings against the code, fix actionable issues and rerun checks. Follow
  the [review process](../github/SKILL.md#pr-review-process) for replies and new
  rounds. Give the next reviewer the prior commit, findings and responses, including
  fixes already made. A new head needs its own verdict. Carry the review limit across
  sessions and reviewer changes. If exhausted without a clean verdict, stop and
  report what remains.
- Before an authorized merge, confirm the PR belongs to this assignment, targets the
  intended base and still has the reviewed head. Require successful CI, a clean
  independent verdict, completed requested reviews, resolved review threads and all branch
  protections. An agent verdict cannot substitute for required platform approvals.
  Bind the merge to the reviewed head. If it moved, return to verification.

## Hand off once

Verify the PR merged and the resulting commit reached the target branch. Record the
merge before creating a successor. Reassess the plan on the updated base. Report
completion, a blocker or a need for user judgment instead of inventing more work.

When the user authorized fresh sessions, use the repository and merged PR number
as a searchable key in the session title or brief. Check for a successor with
that key, record the intended launch, then start one fresh session immediately if
absent. Pass a short brief with the skill name and location, scope and original
authorization reference, shared handoff, verified merge and next outcome. Ask the
successor to load current instructions and repeat this handoff after its own merge.
Keep private review details in the handoff.

Record the successor ID and transfer ownership before ending this cycle. A
successor that starts early waits for the transfer before acting. If the parent
stopped mid-transfer, recovery confirms the existing successor and finishes the
transfer without launching another session.

If launching times out, look up the existing session by the handoff key before any
retry. If the result is uncertain or the host cannot start sessions, leave a resumable
brief and report the gap. A recovery run follows the same rule.
