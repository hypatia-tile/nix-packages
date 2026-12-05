# 0004. Lock-update PRs merge themselves

- Status: Proposed
- Date: 2026-12-05

## Context

ADR 0001 has the weekly `update-flake-lock` PRs reviewed with the
`lock-review` skill and merged by the owner, by rebase. dotfiles-mac
ADR 0040 decides, for emacs-flake, this repository and dotfiles-mac, that a
lock-update PR merges itself once required checks that stand in for that
review pass, and that the three updates run as one chain. Stage 3 of
hypatia-tile/dotfiles-mac#367 is this repository's part. It also settles
issue #20: the PR was opened with `GITHUB_TOKEN`, so it started no CI until
a close and reopen.

## Decision

**A lock-update PR that the workflow opens is set to auto-merge by rebase,
and merges when every required check passes.** This replaces ADR 0001's
"merged by the owner" for those PRs only.

- `update-flake-lock.yml` opens the PR with a token of the GitHub App that
  dotfiles-mac ADR 0040 describes, so the PR starts CI, and enables
  auto-merge by rebase, so the lock commit survives as its own commit.
- CI checks the PR from the branch `update_flake_lock_action` with four jobs
  named `Lock PR: …`, skipped for any other branch: the diff is `flake.lock`
  only; the check system's Emacs is in hypatia-emacs.cachix.org; `vulns`
  reports nothing blocking; and the closure diff adds or removes nothing but
  renames in which only a trailing commit hash changed
  (`bin/check-closure-diff.sh`, the owner's rule in #367). The existing gates
  run as before.
- `ci-retry.yml` re-runs jobs that never got a runner, and when the lock PR's
  CI still does not pass, comments on dotfiles-mac's `lock-chain` issue.
- `start-dotfiles-mac-update.yml` starts dotfiles-mac's update when a new
  lock lands on `main`.

Every other PR, including one that adds or removes a package, and every PR
an agent opens, is still merged by the owner. The `lock-review` skill is for
a lock PR that a check held.

## Consequences

- The checks become required only when the owner adds them to the
  `main-protection` ruleset. Until then auto-merge waits for the existing
  required checks alone.
- A version change reaches `main` with no person reading the closure diff.
  A merge here still changes no machine: a host takes it through its own
  repository, and the owner's switch there.
- The flake job builds the base's check system as well as the PR's on a lock
  PR. The store cache restored by prefix usually holds most of the base.
