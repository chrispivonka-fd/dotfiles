---
name: pr-summary
description: Draft a pull request title and body or a reviewer handoff from the actual diff and verification evidence. Use for PR write-ups after a change.
argument-hint: "[PR, base branch, or commit]"
model: anthropic.claude-haiku-5-5[1m]
---

Draft a review handoff for $ARGUMENTS from the current change and any applicable
issue, spec, or user context.

1. For an existing PR, use its recorded base and head. For a local branch,
   use the supplied comparison or the repository's documented target. State
   the comparison used and mention working-tree changes only when in scope.
2. Check the diff for user-visible behavior and configuration, migration, or
   rollout effects. Summarize the motivation and outcome together. Mention
   only the changes and risks relevant to reviewing the current diff.
3. Include verification from observed local results or checks for the same
   PR head. List skipped or unverified checks when they matter. A test file
   in the diff is evidence of coverage intent alone.

Return a proposed title and a paste-ready Markdown body with **Summary** and
**Verification**. Add **Rollout** only when the diff warrants it. Produce the
draft in the conversation. PR publication and edits require a separate request.
