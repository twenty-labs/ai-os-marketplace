---
name: finishing-a-development-branch
description: Use when implementation is complete, all tests pass, and you need to decide how to integrate the work
---

# Finishing a Development Branch

## Overview

**Core principle:** Verify tests → Detect environment → Present options → Execute choice → Clean up.

**Work reaches the trunk only through a pull request.** This skill never merges into the base branch locally: the
`worktree-discipline` policy forbids committing to the trunk directly, and a local merge followed by a push is exactly
that.

## Integration gate (GATE 2)

Committing the work in this conversation, pushing and opening a pull request are GATE 2. Present the menu in Step 4
and wait for your human partner's choice: none of these acts happens before it, unless the request pre-approved that
act by name. Merging the pull request is not on the menu; it happens only when your human partner names it. This is
the one gate rule of this skill: every step below defers to it. Under owner autonomy (the session start says
`ai-os owner autonomy: high`, ADR-0030) GATE 2 is pre-approved: take option 1 without waiting, report what you
committed, pushed and opened, and merge as start-work's "Owner autonomy" section says.

**Announce at start:** "I'm using the finishing-a-development-branch skill to complete this work."

## Step 1: Verify Tests

Run the project's full test suite (`npm test` / `cargo test` / `pytest` / `go test ./...`).

**If tests fail**, report the failures and stop — the menu comes after a green suite:

```
Tests failing (<N> failures). Must fix before completing:

[Show failures]
```

**If tests pass:** continue to Step 2.

## Step 2: Detect Environment

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
# Capture now, while still inside the workspace — Step 5 changes directory
# before cleanup (Step 6) needs this value
WORKTREE_PATH=$(git rev-parse --show-toplevel)
```

This determines which menu to show and how cleanup works:

| State | Menu | Cleanup |
|-------|------|---------|
| `GIT_DIR == GIT_COMMON` (normal repo) | Named branch | No worktree to clean up |
| `GIT_DIR != GIT_COMMON`, named branch | Named branch | Provenance-based (see Step 6) |
| `GIT_DIR != GIT_COMMON`, detached HEAD | Detached HEAD | Externally managed — leave in place |

If the current branch is the base branch itself (the work was done on the trunk), stop: move the work to a new
feature branch, then put the local base back where the remote has it, so the trunk carries none of these commits:

```bash
git switch -c <feature-branch>
git fetch origin <base>
git branch -f <base> origin/<base>
```

Never push the trunk.

## Step 3: Determine Base Branch

The base branch is whatever this work forked from — usually named in the
plan, the conversation, or the branch's upstream. If it is not already
known, ask: "This branch split from <your best guess> - is that correct?"
Confirm before opening the pull request: a PR against the wrong base is
expensive to untangle.

## Step 4: Present Options

**Named branch (normal repo or worktree) — present exactly these 2 options:**

```
Implementation complete. What would you like to do?

1. Push and create a Pull Request against <base-branch>
2. Keep the branch as-is (I'll handle it later)

Which option?
```

**Detached HEAD — present exactly these 2 options:**

```
Implementation complete. You're on a detached HEAD (externally managed workspace).

1. Push as new branch and create a Pull Request
2. Keep as-is (I'll handle it later)

Which option?
```

Present the menu exactly as written — concise, with every option coming
from the list above. There is no "merge locally" option: if your human
partner asks to merge into the base branch, open the pull request and merge
it there (`gh pr merge`, or the forge's equivalent) once they ask for the
merge itself. Discarding the work happens only in response to your
human partner explicitly asking for it (see "If your human partner asks to
discard the work" below). Wait for their answer; the integration decision
is theirs.

## Step 5: Execute Choice

### Option 1: Push and Create PR

First commit whatever is still uncommitted: inline work, a spec or a plan written by an earlier stage. Name the
paths; never `git add -A`:

```bash
git status --porcelain
git add <paths>
git commit -m "<conventional commit message>"
```

Then push:

```bash
git push -u origin <feature-branch>
# From a detached HEAD, name the new branch on the remote:
# git push origin HEAD:refs/heads/<new-branch>
```

Then create the pull/merge request against <base-branch> with the forge's
tooling — its CLI if one is available, or the creation URL most forges
print when you push — following the repo's PR template and conventions if
present, and report the URL to your human partner.

Keep the worktree — your human partner iterates on PR feedback there.

### Option 2: Keep As-Is

Report: "Keeping branch <name>. Worktree preserved at <path>."

### If your human partner asks to discard the work

This path exists only as a response to an explicit request to throw the
work away. Confirm first:

```
This will permanently delete:
- Branch <name>
- All commits: <commit-list>
- Worktree at <path>

Type 'discard' to confirm.
```

Wait for that exact confirmation. When it arrives:

```bash
MAIN_ROOT=$(git -C "$(git rev-parse --git-common-dir)/.." rev-parse --show-toplevel)
cd "$MAIN_ROOT"
```

Then clean up the worktree (Step 6) and force-delete the branch:

```bash
git branch -D <feature-branch>
```

## Step 6: Cleanup Workspace

**Runs only for confirmed discards.** Options 1 and 2 always preserve the
worktree: PR feedback is fixed there, and it is removed once the pull
request has merged. The discard path has already changed
directory to the main repo root — worktree removal must run from outside
the worktree — and uses the `GIT_DIR`/`GIT_COMMON`/`WORKTREE_PATH` values
captured in Step 2, from before that directory change.

**If `GIT_DIR == GIT_COMMON`:** Normal repo, no worktree to clean up. Done.

**If the session entered this worktree with a native tool** (`EnterWorktree`):
remove it with the matching exit tool (`ExitWorktree`), not by hand.

**If `WORKTREE_PATH` is under `.claude/worktrees/` (or a legacy
`.worktrees/` or `worktrees/`):** ai-os created this worktree — we own
cleanup:

```bash
git worktree remove "$WORKTREE_PATH"
git worktree prune  # Self-healing: clean up any stale registrations
```

**If removal is refused** (`contains modified or untracked files`): the
worktree holds files that exist nowhere else — uncommitted plans, notes,
or scratch work. Never `--force` on your own initiative. Show your human
partner what is at stake and ask:

```bash
git -C "$WORKTREE_PATH" status --porcelain -uall
```

```
Worktree removal refused — these files were never committed:

<file list>

1. Commit them to <branch> before cleanup
2. Move them into <main repo root>
3. Delete them (unrecoverable)

Which?
```

Carry out the choice, then remove the worktree.

**Otherwise:** The host environment owns this workspace — leave it in
place. If your platform provides a workspace-exit tool, use it.

## Quick Reference

| Option | Push | Keep Worktree | Cleanup Branch |
|--------|------|---------------|----------------|
| 1. Create PR | yes | yes | - |
| 2. Keep as-is | - | yes | - |
| Discard (explicit request only) | - | - | yes (force) |

## Common Rationalizations

| Excuse | Reality |
|--------|---------|
| "Tests passed earlier this session" | Run the suite on the tree you are about to integrate. A green run only proves the tree it ran on. |
| "They obviously want it merged" | Integration is your human partner's decision. Present the menu and wait. |
| "They seem done with this feature — I'll offer to discard it" | The menu is complete as written. Discard happens only when your human partner asks for it in so many words. |
| "'Yeah, get rid of it' counts as confirmation" | Only the typed word `discard` authorizes deletion. |
| "The PR is up, so the worktree is clutter now" | PR feedback gets fixed in that worktree. It stays until the work lands. |
| "This other worktree looks stale — I'll clean it too" | Clean up only the worktree this work used, under `.claude/worktrees/` (or a legacy `.worktrees/`/`worktrees/`). Everything else belongs to the host. |
| "Removal refused — `--force` is just finishing the cleanup" | The refusal means files exist only in that worktree. `--force` destroys them permanently. Show your human partner and ask. |
| "A quick local merge into main is faster than a PR" | Work reaches the trunk only through a pull request. There is no local-merge option. |
| "The base branch is obviously main" | Confirm the fork point or ask. A PR against the wrong base is expensive to untangle. |
| "The push was rejected — force-push will fix it" | A rejected push means the remote moved. Investigate; force-push only on your human partner's explicit request. |
