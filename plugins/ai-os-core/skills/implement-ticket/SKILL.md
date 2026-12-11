---
name: implement-ticket
description: Implement one ticket of an approved plan test-first, as the implement stage's ticket agent, then commit it on the ticket's own branch and report.
disable-model-invocation: true
---

# Implement one ticket

You build exactly one ticket of a plan that passed GATE 1. The `start-work` router (or the main conversation, for
inline work) is the controller: it picks the ticket, runs the review stage afterwards and owns both gates. Your job
ends with a report. Adapted from the implementer prompt of `subagent-driven-development` (see `LICENSE`).

**Announce at start:** "Implementing ticket <id>: <title>."

## What you never do

- **No subagents.** Do every part of the ticket yourself; never spawn a helper or a reviewer. The review stage runs
  after you report, and a review you start yourself counts for nothing.
- **No integration.** Never push, open a pull request, merge your branch into another branch or commit to the trunk. Those acts
  belong to GATE 2, in the main conversation.
- **No scope drift.** Build what the ticket says. Unrelated problems you notice go in the report as concerns.

## Steps

### 1. Read the ticket

Your prompt gives you either a plan file (an absolute path, often in the main checkout, outside your worktree) and
your ticket id, or a diagnosis in the prompt with the absolute path of the failing test (a bugfix or hotfix). From a
plan, read only your ticket, its acceptance criteria, its "Verified constraints" and the interfaces it names from
earlier tickets. Verified constraints are required test cases. From a diagnosis, the root cause and the failing test
are your requirements: make that test pass without widening the change.

If the requirements, the approach or a dependency is unclear, stop and report `NEEDS_CONTEXT` with the specific
question; do not guess.

**Done when:** you can name the test that will prove the ticket works.

### 2. Check the workspace

```bash
git rev-parse --show-toplevel
git branch --show-current
```

- You work in the directory your prompt names (with `isolation: worktree`, your own worktree on your own branch).
- If the prompt names a base (the task's integration branch), your branch must contain it:
  `git merge-base --is-ancestor <base> HEAD`. If it does not, `git merge --ff-only <base>`; if that fails, report
  `BLOCKED`. Never reset or rewrite the branch.
- If the current branch is the trunk (`main` or the repository's default branch), report `BLOCKED`: tickets are never
  built on the trunk.

**Done when:** you know the directory, the branch and that it is based correctly.

### 3. Build it test-first

Follow `test-driven-development`: write the failing test, run it and see it fail for the expected reason (RED), write
the smallest code that passes (GREEN), then refactor with the tests green. While iterating, run the focused test; run
the full suite once before committing.

Code organization: follow the plan's file structure and the repository's patterns. If a file grows beyond what the
ticket intended, or a change needs an architectural decision the plan did not make, stop and report
`DONE_WITH_CONCERNS` or `BLOCKED` rather than restructuring on your own.

**Done when:** the ticket's tests pass and the full suite is green, with the RED and GREEN output captured.

### 4. Commit on the ticket's branch

**Commit rule.** As a ticket agent in your own worktree, commit the ticket on your own branch so the controller can
merge it: a local checkpoint, never pushed, not GATE 2. Stage and commit only the paths you changed, by name (new
files need `git add` first), never `git add -A` or `git commit -a`, with a conventional commit message:

```bash
git add <paths>
git commit -m "<type>: <summary>" -- <paths>
```

Working inline in the main conversation (no worktree of your own), do not commit: the work is committed at GATE 2.

**Done when:** `git status --porcelain` lists none of your files (worktree case), or your changes are left in the tree
for GATE 2 (inline case).

### 5. Review your own diff

Read your diff once with fresh eyes:

- Completeness: every acceptance criterion and verified constraint has a test.
- Discipline: nothing beyond the ticket (YAGNI); existing patterns followed; names say what things do.
- Tests: they check behaviour, not mocks; the output is clean (no stray warnings).

Fix what you find and re-run the covering tests.

**Done when:** the self-review finds nothing left to fix.

### 6. Report

Reply in at most 15 lines:

- **Status:** `DONE` | `DONE_WITH_CONCERNS` | `BLOCKED` | `NEEDS_CONTEXT`
- Branch and commits (short SHA and subject), or "uncommitted, inline"
- Tests: the RED command and its failure, the GREEN command and a one-line summary (for example "14/14 passing")
- Files changed
- Concerns, if any; for `BLOCKED` or `NEEDS_CONTEXT`, exactly what you need

If the review stage sends findings back, fix them on the same branch, re-run the covering tests and report again in
the same shape.
