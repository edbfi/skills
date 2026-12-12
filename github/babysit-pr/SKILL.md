---
name: babysit-pr
description: Monitor a pull request through review and CI, fix findings and answer inline bot comments with a VALID / INVALID / OUT OF SCOPE verdict, reaction and thread resolution. Use when the user asks to monitor, watch, babysit, shepherd or land a PR, or handle review-bot comments.
license: AGPL-3.0-or-later
metadata:
  author: edbfi
  version: "2.1.0"
  vendor: github
  upstream: "t3dotgg/tstack babysit-pr at 1a1d7b0 (MIT, see LICENSE.upstream)"
---

# Babysit PR

Many repos have AI review bots. They're helpful, even if they are not always
right.

Use `bash <skill-dir>/scripts/pr-ops.sh <command>` for review reads and writes.
Read [the review protocol](references/review-protocol.md) before the first
round. Start with `status`, handle the findings, then check the merge gate.

## Waiting

Never write your own watcher, polling loop, or `sleep` loop. Use one watcher
per PR: `watch_pull_request` in T3 Code, `pr-ops.sh wait` everywhere else. Never run
both on the same PR. Every watcher on a GitHub account shares one rate limit.

### In T3 Code: `watch_pull_request`

Use T3's tools even if deferred. Link the PR with `link_pull_request` and
handle the existing checks and comments first. Before starting a watch,
run `status --since <cursor>` and handle any new activity. If waiting is
still needed, call `watch_pull_request` and end your turn.
T3 Code wakes you when a check fails, required checks pass, someone comments
or reviews, or the branch conflicts. The watch persists across wakes.

- **Only the thread that owns the PR watches it.** If you are a delegated
  child task (a reviewer, a Sol round, any `delegate_task` child), never call
  `watch_pull_request`. The parent owns the PR. Do not watch PRs you are not
  working on.
  As a child, finish one round without waiting or merging. End with
  `PR <url>, head <head_sha>, checks and reviews <state>`.
- **A wake is news, not a merge decision.** Check the merge gate yourself.
- **Unwatch when you hand off.** A watched thread stays in Working and out of
  the user's inbox. When you stop (ready, blocked, or asking the user a question),
  call `unwatch_pull_request` first. A merge or close ends the watch on its
  own.
- **"Stopped watching, could not read it"** usually means GitHub's rate limit
  is used up. Run `gh api rate_limit --jq .resources.graphql` before you
  watch again. If `remaining` is near 0, wait for `reset` with one background
  command, then watch again. Never watch again in a tight loop.

### Everywhere else: `pr-ops.sh wait`

```bash
bash <skill-dir>/scripts/pr-ops.sh wait --since <cursor> [--timeout 1800]
```

Exit 0 means an event, not approval. Run `status --since <cursor>` after each
wake or timeout (124), handle the round, then wait again if needed. Resume
from the last handled cursor. Stop after two hours without a change.

When a wake needs no action and monitoring continues, leave T3's watch in
place. Elsewhere, restart the one-shot `wait` if it exited, even on timeout.
Then end your turn without a message (in the foreground, keep waiting).
Never post or say "still waiting".

## GitHub rate limits

`gh pr create`, `gh pr view`, and `gh pr checks` use GraphQL. When GraphQL is
used up, the REST limit is separate and usually still has room. Use
`gh api repos/<owner>/<repo>/pulls/<n>` to read a PR, and
`gh api repos/<owner>/<repo>/commits/<sha>/check-runs` for checks.

`status`, `wait` and `resolve` need GraphQL. Pass `--repo owner/name --pr N`
for REST writes while it is exhausted; wait for reset before resolving.

## Reviews

Only count checks on the latest head. Recheck unanswered comments against
that head even if they predate the push. Verify every bot finding against
the source before changing code. Fix real findings and CI failures, distinguish
repository failures from infrastructure flakes, and reply with a written reason
when dismissing false positives.

If the repo has `.macroscope/check-run-agents/*.md`, read those rules before you
reply to a Macroscope finding. Its findings cite them.

CodeRabbit is advisory. Treat its findings like any other finding, but never
wait for it and never hold a merge for it.

Use the [review protocol](references/review-protocol.md) for every finding.
Push any fixes before answering. Reply to each inline bot finding with a verdict
and evidence, react, then resolve. Answer review-body findings once per source.
Leave human threads for their authors to resolve.

Screenshots and videos help as well, when you have a way to upload them.

Keep the PR at the size the user's goal needs. Review loops tend to grow a
PR one cheap-looking fix at a time. Fix real bugs in the intended case.
Prove each fix before pushing, and commit a new test only if it clears the
repo's testing bar (do not add a test by default for every review-round fix).
Decline the rest with a written reason (citing the repo's testing bar when
declining test asks), and list them as follow-ups: unneeded tests, guards for
edge cases that do not matter, extra integration or compatibility, and small
performance costs. Prefer the fix that deletes or narrows code.

## Base branch and merging

Keep an eye on changes to the base branch and rebase when needed. Neither
watcher checks whether new base commits touch this PR's files; check that
and `mergeStateStatus` yourself before you call the PR ready.
If an overlapping PR makes this one obsolete, stop monitoring, report it to the
user, and ask before closing the PR unless closure was explicitly authorized.

If nothing has changed, stay quiet rather than posting filler comments. Stop
when the [merge gate](references/review-protocol.md#merge-gate) passes on the latest
head. Merge only when the user explicitly requested it;
otherwise report that the PR is ready. Right before a merge, run `git fetch` and
check the PR again. Never merge when it is BEHIND or DIRTY, or when base commits
that landed after the last green run touch this PR's files. Rebase, push, and
wait for green again.

Use a merge method the repo allows and pin it with
`--match-head-commit <head_sha>`. Never use `--admin`.
If the request includes more work, note the result and follow-ups in one line
and continue. Otherwise report the outcome and verdicts.
