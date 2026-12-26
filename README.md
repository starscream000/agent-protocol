# agent-protocol

A small set of rules and files for running a software project with several
AI agents: one **master chat** that plans and reviews, and **worker agents**
that each do one task. They coordinate through the project's git
repository, never through chat history. The repository can be on GitHub, or
only in a folder on your computer.

- Every task gets its own branch.
- Code reaches the main branch only after the master's review.
- Workers never merge.
- Everything an agent needs to know is written in the repository.

The full rules are in [`.agents/PROTOCOL.md`](.agents/PROTOCOL.md).

## Choose a mode

Each project sets its mode with one line in its `CLAUDE.md`. Without that
line, the mode is `github`.

| | `Mode: github` | `Mode: local` |
|---|---|---|
| Needs GitHub | Yes | No |
| Work is handed over as | A pull request | A finished branch |
| The master reads the work from | GitHub | The folder on your computer |
| Merging | You, or the master on your order | The master, once it approves |

In local mode, each worker gets its own folder next to the project
(`my-app-tasks/001-name/`), so several can work at the same time. There is no
copy of your work outside your computer unless you make one.

## Install in a project

Run the command for your system from the top folder of the project's git
repository. It works for new and existing projects, and both commands
produce the same files.

**Windows (PowerShell):**

```powershell
irm https://raw.githubusercontent.com/starscream000/agent-protocol/main/install.ps1 | iex
```

**macOS, Linux, WSL, or Git Bash:**

```bash
curl -fsSL https://raw.githubusercontent.com/starscream000/agent-protocol/main/install.sh | bash
```

Then review and commit:

```
git status
git add -A
git commit -m "protocol: install v1.1.0"
```

The Windows command needs only `git` and the PowerShell that ships with
Windows. The other needs `bash`, `git`, `curl`, and `tar`.

From a copy of this repository on your computer, run its `install.ps1` or
`install.sh` from the top folder of your project instead. That uses the local
copy and downloads nothing.

Then set the mode in `CLAUDE.md`.

## Update a project to the newest protocol

Run the same command again. `.agents/VERSION` shows which version a project
is on. Your `CLAUDE.md` is not changed, so the project keeps its mode.

## What gets installed

| Files | Owner | On update |
|---|---|---|
| `.agents/PROTOCOL.md`, `.agents/VERSION`, `.agents/templates/` | Protocol | Replaced |
| `CLAUDE.md`, `docs/PLAN.md`, `docs/DECISIONS.md`, `docs/STATUS.md`, `tasks/`, `reports/` | Project | Created if missing, otherwise left alone |

If the project already has a `CLAUDE.md`, the script adds a short block at
the end that points to the protocol and leaves the rest as it is.

## How a project runs

1. **Plan.** In the master chat, agree on the goal and milestones. The
   master writes `docs/PLAN.md` and records choices in `docs/DECISIONS.md`.
2. **Brief.** The master writes one file per task in `tasks/`, and marks it
   `ready` once you approve it.
3. **Work.** You start a worker agent in the repository and point it at a
   task. It works on its own branch, writes a report in `reports/`, and
   opens a pull request. In local mode it tells you it is finished instead,
   and you tell the master.
4. **Review.** The master checks the work against the brief's
   "Done when" list and either approves or asks for changes.
5. **Merge.** You merge, or tell the master chat to merge. In local mode the
   master merges once it approves.
6. **Record.** The master updates `docs/STATUS.md` and the plan.

## What to say to the agents

Starting a master chat on a project:

> You are the master for this project. Read CLAUDE.md, .agents/PROTOCOL.md,
> docs/PLAN.md, docs/DECISIONS.md and docs/STATUS.md, then tell me where
> things stand.

Starting a worker:

> You are a worker. Pull the latest main branch, then do task 003 as
> described in tasks/ following .agents/PROTOCOL.md.

Starting a worker in local mode:

> You are a worker. Do task 003 as described in tasks/ following
> .agents/PROTOCOL.md. This project uses local mode.

Telling the master a task is finished, in local mode:

> Task 003 is ready. Review it.

Sending a worker back after review:

> Address the review of task 003.

Handing over to a new master chat:

> Write the handover.

## Changing the protocol

Edit the files in this repository, raise the number in `.agents/VERSION`,
and re-run the install script in each project. Do not edit
`.agents/PROTOCOL.md` inside a project; the next update would overwrite it.

Version numbers follow `major.minor.patch`: raise the first number when a
rule changes in a way agents must act on differently, the second when
something is added, the third for wording fixes.

## Layout of this repository

```
.agents/        The protocol itself, copied into every project
scaffold/       Starter versions of the project-owned files
install.ps1     Installs or updates the protocol in a project (Windows)
install.sh      Installs or updates the protocol in a project (macOS, Linux)
```
