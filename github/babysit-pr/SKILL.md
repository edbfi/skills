---
name: babysit-pr
description: Monitor a pull request through review and CI, fix findings and answer inline bot comments with a VALID / INVALID / OUT OF SCOPE verdict, reaction and thread resolution. Use when the user asks to monitor, watch, babysit, shepherd or land a PR, or handle review-bot comments.
license: AGPL-3.0-or-later
metadata:
  author: edbfi
  version: "2.4.0"
  vendor: github
  upstream: "t3dotgg/tstack babysit-pr at b4260d8 (MIT, see LICENSE.upstream)"
---

# Babysit PR

Read the [review protocol](references/review-protocol.md) before the first
round. Use `bash <skill-dir>/scripts/pr-ops.sh <command>` for review reads and
writes. Start with `status` and keep the original cursor until the round is done.

## Waiting

Never write your own polling or `sleep` loop (the protocol's one-off Codex
timers are fine). Use one watcher per PR:

- **In T3 Code:** Link the PR with `link_pull_request`. Handle current checks
  and comments, then run `status --since <cursor>` and handle new activity.
  If still waiting, call `watch_pull_request` and end your turn. The watch
  persists across wakes. Refresh `status --since <cursor>` on each wake.
  Call `unwatch_pull_request` before handing off, blocking, or asking the
  user a question.
- **Outside T3 Code:** Run `wait --since <cursor> [--timeout 1800]`. After an
  event (0) or timeout (124), refresh `status --since <cursor>`, handle the
  round and restart the wait if needed. Stop after two hours without a change.

Only the owning thread watches. Delegated children handle one round without
waiting or merging and end with `PR <url>, head <head_sha>, checks and reviews <state>`.

If a wake needs no action, end your turn silently or keep waiting in the
foreground (never post "still waiting").
If watching fails on GitHub rate limits, check
`gh api rate_limit --jq .resources.graphql` and use REST endpoints
(`gh api repos/<owner>/<repo>/pulls/<n>` and `.../commits/<sha>/check-runs`)
when GraphQL is low. Pass `--repo owner/name --pr N` for REST writes.
Wait for GraphQL to reset before using `status`, `wait` or `resolve` again.
After reset, run `status --since <cursor>`, handle new activity and restart
a stopped watch if monitoring is still needed.

## Reviews and CI

- Count only checks on the latest head. Recheck unanswered comments against
  that head even if they predate the push. Verify every bot finding against
  the code before changing anything, and separate real breaks from CI flakes.
- Verify that Pullfrog reviewed the latest head when active, and that no Codex
  review is still running. Codex has no check and may skip a push: accept that
  and don't request a review for it. Follow the merge gate below.
- Push fixes before replying. For each inline bot finding, reply in thread
  with a verdict and evidence, react to the bot comment, then resolve.
  Dismiss false positives or low-value asks with a written reason. Answer
  review-body and top-level findings once per source with `comment --ack`.
  Reply to humans in plain prose and leave their threads for them to resolve.
- Keep the PR small: prove each fix, keep a permanent test only if it clears
  the repo's testing bar, and prefer deleting or narrowing code. If review
  fixes start growing the PR meaningfully, stop immediately and check with the
  user.

## Base branch and merge

- Run `git fetch` and check the base branch and the
  [merge gate](references/review-protocol.md#merge-gate) on the latest head
  before calling the PR ready or merging. Rebase if `BEHIND`, `DIRTY`, or if
  new base commits touch this PR's files. Push and wait for green again.
- If another PR makes this one obsolete, unwatch, report it, and ask before
  closing unless closure was authorized.
- Merge only if explicitly requested; otherwise unwatch and report that the PR
  is ready. Use a method the repo allows with `--match-head-commit <head_sha>`.
  Never use `--admin`.
- If the request includes more work, note the result and follow-ups in one
  line and continue. Otherwise report the outcome and verdicts.
