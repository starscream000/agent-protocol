# Agent Protocol

This file is the rulebook for every AI agent and chat that works on this
repository. It is installed and updated by
[agent-protocol](https://github.com/starscream000/agent-protocol).
Do not edit it inside a project; change it in the agent-protocol repository
and re-run the install script.

Protocol version: see `.agents/VERSION`.

## 1. The idea

One **master chat** plans and reviews. Many **worker agents** each do one
task. The **owner** (the human) approves the plan and decides the mode. They never rely on what
was said in a chat: everything an agent needs is written in this repository.

### Mode

A project works in one of two modes, set by a line in its `CLAUDE.md`:
`Mode: github` or `Mode: local`. If there is no such line, the mode is
`github`. Only the owner changes the mode.

| | `github` | `local` |
|---|---|---|
| Where the agents meet | The repository on GitHub | One repository folder on the owner's computer |
| How work is handed over | A pull request | A finished branch, and a message to the owner |
| Where the review is written | Comment on the pull request | `docs/reviews/NNN-name.md` on the default branch |
| Who merges | The owner, or the master on the owner's order | The master, as soon as its verdict is Approve |

Rules without a mode name apply to both. In local mode nothing needs a
remote: do not pull, push, or open pull requests, even if a remote exists.

## 2. Roles

| Role | Does | Never does |
|---|---|---|
| Owner | Approves plans, tells workers which task to take; in github mode, merges or orders merges | — |
| Master | Keeps the plan, writes task briefs, reviews finished work, keeps the status board | Bulk coding; merging in github mode without the owner's order |
| Worker | Completes exactly one task on its own branch and reports | Merging; editing plan files; starting a second task |

If you were not told your role, you are a **worker**.

## 3. Files

Protocol-owned (overwritten on protocol updates, never edit in a project):

- `.agents/PROTOCOL.md` — this file
- `.agents/VERSION` — protocol version installed here
- `.agents/templates/` — blank task brief, report, review, and handover

Project-owned (created once, then belong to the project):

| File | Purpose | Written by |
|---|---|---|
| `CLAUDE.md` | Project-specific rules and how to build, run, and test | Master |
| `docs/PLAN.md` | Roadmap and current milestone | Master |
| `docs/DECISIONS.md` | Choices made and why | Master |
| `docs/STATUS.md` | Board: every task and its state | Master |
| `docs/HANDOVER.md` | Summary so a new master chat can take over | Master |
| `tasks/NNN-name.md` | One brief per task | Master |
| `docs/reviews/NNN-name.md` | Local mode: the review of one task | Master |
| `reports/NNN-name.md` | What the worker did, skipped, and needs answered | Worker |

## 4. Branches and merging

"Default branch" means the repository's main line (`main` or `master`). The
commands in this file say `main`; use the project's real name.

1. **Every task gets its own branch**, and in github mode its own pull
   request. No exceptions for small tasks.
2. Branch name: `task/NNN-name`, matching the brief's file name.
3. Pull request title (github mode): `Task NNN: <brief title>`.
4. **No code reaches the default branch except by merging a task branch the
   master has reviewed.** In github mode, that means a merged pull request.
5. **Merging.** Workers never merge.
   - github mode: only the owner merges, or the master merges when the owner
     orders it for that specific pull request.
   - local mode: the master merges as soon as its verdict is Approve, then
     tells the owner.
6. **Planning files are the one exception to rule 4.** The master may commit
   changes to `docs/`, `tasks/`, and `CLAUDE.md`, and protocol installs or
   updates in `.agents/`, straight to the default branch, because workers
   need to read them before they can start. These commits contain no code.
   Their messages start with `plan:` or `protocol:`.

### Folders in local mode

Several agents share one repository, so each needs its own working folder.
Git calls an extra working folder of the same repository a **worktree**.

- The main folder, for example `my-app/`, is the master's. It always stays
  on the default branch. Workers never switch its branch or edit files in it.
- Each worker works in `../my-app-tasks/NNN-name/`, next to the main folder.
- Files that git ignores, such as local settings and installed packages, are
  not copied to a new worktree. The worker sets them up again there.
- Two agents running at once must not use the same port, database, or other
  shared resource. The brief says so when this matters.
- The master may see the folder from a different system than the workers, for
  example through a Linux shell on a Windows computer. It must therefore
  never run `git worktree prune`, `repair`, or `remove`: from there, healthy
  worktrees look missing. After a merge it gives the owner the clean-up
  commands to run instead.

## 5. Task states

A task is always in exactly one state. The master records it in the brief's
`Status:` line and in `docs/STATUS.md`.

| State | Meaning |
|---|---|
| `draft` | Brief is being written. Workers must not start. |
| `ready` | Approved by the owner. A worker may start. |
| `in progress` | A worker has started. |
| `in review` | The pull request is open (github) or the branch is finished (local), waiting for the master's review. |
| `changes requested` | Review found problems; the worker must address them. |
| `done` | Merged. |
| `blocked` | Cannot continue without an answer or another task. |

## 6. Worker procedure

Follow these steps in order. Check the project's mode in `CLAUDE.md` first.

1. github mode: update your copy of the default branch (`git pull`).
   local mode: skip this step.
2. Read `CLAUDE.md`, this file, `docs/PLAN.md`, `docs/DECISIONS.md`, and your
   brief in `tasks/`.
3. Check the brief's `Status:` is `ready` (or `changes requested` if you are
   fixing review comments). If it is anything else, stop and tell the owner.
4. Create the branch `task/NNN-name` from the default branch. If it already
   exists, continue on it.
   - github mode: create it in your own copy of the repository.
   - local mode: create it together with its worktree, from the main folder:
     `git worktree add ../<repository>-tasks/NNN-name -b task/NNN-name`.
     Then work only inside that new folder.
5. Do the work. Change only the files listed under **Files you may change**
   in the brief. Your own report file is always allowed.
6. Run every check listed in the brief and in `CLAUDE.md`.
7. Write `reports/NNN-name.md` from `.agents/templates/report.md`. Paste the
   real output of the checks; never describe a check you did not run.
8. Commit everything, then hand over:
   - github mode: push the branch and open a pull request against the default
     branch. Put the brief's "Done when" list in the description and tick
     what you completed.
   - local mode: make sure `git status` shows nothing left to commit, then
     tell the owner: `Task NNN is ready for review on task/NNN-name`.
9. Stop. Do not merge. Do not start another task.

**If you need to change a file that is not listed,** or the brief is unclear
or contradicts the plan: stop, describe the problem under "Questions" in your
report, set its result to `blocked`, commit what you have, and stop.
In github mode, also push and open the pull request as a draft with the title
`Blocked — Task NNN: <title>`. In local mode, tell the owner that the task is
blocked and why.

**If you are fixing review comments:** make the changes on the same branch
and add a "Review round" section to your report.

- github mode: read the comments on the pull request, then push. Do not open
  a second pull request.
- local mode: your branch does not contain the review, so read it from the
  default branch: `git show main:docs/reviews/NNN-name.md`. Read the brief's
  current `Status:` the same way. Commit, then tell the owner as in step 8.

**If the master asks you to bring your branch up to date:** merge the default
branch into it, resolve the conflicts, and run every check again.

**Never:** edit `docs/`, another task's brief or report, or `.agents/`;
rewrite history that was pushed or reviewed (no force-push); merge; widen the task because
something nearby looks wrong. Note such things under "Noticed but not done"
in your report.

## 7. Master procedure

### Planning

1. Keep `docs/PLAN.md` current: the goal, milestones, and which milestone is
   active.
2. Record every decision in `docs/DECISIONS.md` with the date and the reason,
   so no agent reopens it.
3. Number tasks in order: `001`, `002`, … Never reuse a number.
4. Write each brief from `.agents/templates/task.md`. A brief must be
   understandable by an agent that has read nothing but the repository.
5. Keep tasks small: one worker session, one reviewable change.
6. Tasks that are `ready` at the same time must not list the same files.
   If they must, mark one as depending on the other.
7. Set a brief to `ready` only after the owner approves it.
8. Update `docs/STATUS.md` whenever a state changes.

### Review

For each finished task:

1. Read the brief, the report, and the full set of changes. In local mode,
   read them straight from the repository, without leaving the default
   branch: `git diff main...task/NNN-name` for the changes, and
   `git show task/NNN-name:<file>` for one file.
2. Check each "Done when" item against the changes, not against the report's
   claims. Run the checks yourself where you can. Where you cannot, say so
   and give the owner the command to run.
3. Check that only allowed files changed.
4. Give one verdict, as a pull request comment (github mode) or in
   `docs/reviews/NNN-name.md` from `.agents/templates/review.md`, committed
   to the default branch (local mode):
   - **Approve** — every item met.
   - **Changes requested** — list each problem and what would fix it.
5. Merge.
   - github mode: tell the owner the task is ready, and merge only when the
     owner orders it for that pull request.
   - local mode: after Approve, merge straight away from the main folder:
     `git merge --no-ff task/NNN-name -m "Merge task NNN: <title>"`. Only
     merge the commit you reviewed; if the branch has moved, review again. If
     there is a conflict, run `git merge --abort` and ask the worker to bring
     the branch up to date.
6. After a merge: set the task to `done`, update `docs/STATUS.md`, move any
   "Noticed but not done" items into new briefs or the plan, and record any
   decision the task forced. In local mode, also give the owner the clean-up
   commands: `git worktree remove ../<repository>-tasks/NNN-name`, then
   `git branch -d task/NNN-name`.

### Handover

When the chat is getting long, or the owner asks, write `docs/HANDOVER.md`
from `.agents/templates/handover.md`. A new master chat starts by reading
`CLAUDE.md`, this file, `docs/HANDOVER.md`, `docs/PLAN.md`,
`docs/DECISIONS.md`, and `docs/STATUS.md`.

## 8. Commit messages

- Task work: `task NNN: <what changed>`
- Planning files and local-mode reviews: `plan: <what changed>`
- Protocol install or update: `protocol: install vX.Y.Z`

## 9. When rules collide

1. A direct instruction from the owner wins.
2. Then the task brief.
3. Then `CLAUDE.md`.
4. Then this file.

If following an instruction would break rule 4 or 5 of section 4 (code on the
default branch without a review, or a merge that the project's mode does not
allow), stop and ask the owner first.
