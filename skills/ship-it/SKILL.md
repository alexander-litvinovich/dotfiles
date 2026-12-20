---
name: ship-it
description: Prepare current changes for manual merge through a branch, commit, push, PR, and optional ponytail review. Merge only with explicit full or f. Use asis, as is, or a to skip the subagent review.
---

# Ship it

Run only on explicit invocation of `shipit`, `ship it`, `$ship-it`, or `/ship-it`.
An explanation or mention of this workflow is not an invocation.

| Invocation | Completion |
| --- | --- |
| `shipit` | Prepare and review the PR, then leave it open for manual merge. |
| `shipit full` or `shipit f` | Do the same preparation, then merge if all repository requirements pass. |
| `shipit asis` | Prepare the PR without a review subagent and leave it open. |
| `shipit full asis` | Prepare and merge if all repository requirements pass, without a review subagent. |

Accept these options with every invocation spelling, including quoted
arguments and either option order. Only an explicit standalone `full` or `f` option
authorizes merge. Treat `asis`, `as is`, and standalone `a` as equivalent:
they skip the Review and fix section, not validation or host-required reviews.
Legacy `prep` and `p` still mean prepare only. If either is supplied with
`full` or `f`, leave the PR open and report the conflict.

When the scope is clear, the invocation authorizes commits, pushes, PR creation
review fixes, and attaching task evidence to that PR for its existing audience.
It does not authorize a release or a separate deployment, or
override repository protections, approvals, or the host's permissions.

## Prepare the branch

Read the repository's agent instructions and inspect status, the current branch,
and the diff, including untracked files. Determine the PR base from repository
instructions or the remote's default branch.

Discover the remote hosting service and use its available connector or CLI.
Here, PR also means a merge request on hosts that use that term. Follow each
repository's authentication, validation, and merge rules; derive commands and
account selection from that repository rather than assuming a particular stack,
branch name, hosting service, or user account. If the host has no PR workflow or
the required access is unavailable, report the blocker before publishing.

Keep an existing dedicated task branch. If on the default branch, another
protected integration branch, or a detached HEAD, create a descriptive task
branch at the current HEAD while preserving all changes. When the current
branch's purpose is unclear, inspect its commits and existing PR before deciding.

Review the intended shipping changes, run `git diff --check` and the checks
appropriate to them, then stage explicit paths and commit with a descriptive
message. Preserve unrelated work. If the intended changes are already committed,
continue with those commits; do not create an empty commit. If there is no diff
to ship against the base, report that and stop.

Push the dedicated branch to its corresponding remote branch, establishing
upstream tracking when needed. Follow repository authentication instructions
for every hosting-service command.

## Open the PR

Create a PR against the selected base, or reuse the open PR already associated
with this branch. Write its title and description around the final behavior,
the problem solved, and relevant validation. Follow the repository's PR template
when present. With `gh`, put multiline descriptions in a temporary file and use
`--body-file`.

Follow the host's PR-linking protocol immediately after PR creation and each
push to an existing PR. Keep the full PR URL for the final response.

## Review and fix

If a review-bypass option was passed, skip this section and continue to Finish.
Do not launch a review subagent or replace it with another review pass.

Run one subagent to apply the installed `ponytail-review` skill to the full PR
diff against its base. Give it the repository path, base and head, the originating
request or spec, and the PR URL. Ask for findings only, with file locations and
specific simplifications. The reviewer shares the checkout with other work and
must leave files unchanged.

Use the host's supported subagent mechanism and wait for its findings. If
`ponytail-review` or subagent execution is unavailable, report the blocker and
leave the PR open rather than claiming this step passed.

Apply the suggested simplifications that preserve the requested behavior.
Investigate any recommendation that conflicts with the spec or would break
correctness, and explain why it was not applied. Preserve concurrent edits.
Run checks appropriate to the fixes and `git diff --check`, then commit and push
the fixes to the same branch and PR. If there were no applicable findings, skip
the empty fix commit. Update the PR description when the final change or
validation differs from what it currently describes.

## Finish

For observable changes, follow the `evidence` skill's delivery steps after any review fixes and before reporting readiness or merging. Find the latest relevant demo from this task, including captures made before this invocation. Attach its screenshots and playable video to the PR when available, even if they already appeared in chat. If there is no usable demo, capture what can be verified; if publishing is blocked, report exactly what is missing or still local. For internal changes without observable behavior, report tests instead.

By default, leave the PR open. Check its current mergeability and report the PR
link, validation results, and any pending CI, review, or other merge requirement.
Call it ready for manual merge only once the host confirms all requirements are
met. Do not merge, queue the PR for merge, or enable auto-merge in this mode.

With explicit `full` or `f`, merge the prepared PR using the repository's accepted
method once all intended changes are pushed and required checks and reviews pass.
When waiting for CI or reviews, use the host's PR monitoring mechanism if
available. If blocked without a supported way to continue, return the PR link
and the specific blocker. Report it as merged only after the host confirms it.

Keep the final reply brief: PR link, merged or prepared status, relevant checks,
the evidence comment link or specific evidence blocker, and any unresolved review findings.
