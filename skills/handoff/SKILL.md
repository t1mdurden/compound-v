---
name: handoff
description: 'Open, continue, or close the state file for work that will outlive one session. Use when starting multi-session or unattended work, before ending a session with work unfinished, or when the user says continue or resume (in any language) and a run may already be in progress. Triggers in any language, including Russian: "дай промпт на продолжение", "передай следующей сессии", "запиши где мы остановились", "сохрани состояние".'
---

# Handoff

State that outlives a session lives in `<repo>/.claude/`, **one writer per file**, and each file is
rewritten whole, never appended to. The log is `git log`: commit bodies carry the evidence lines and
the user's words. A file two sessions both write becomes a splice of their entries that only grows.

## Files and their one writer

| File | Holds | Written by | Budget |
|---|---|---|---|
| `.claude/STATE.md` ([template](STATE.md)) | the run's index: goal, gates, decisions, a row per open thread | the master named in its header; with no master, the one session in the repo | ≤ 4 000 characters |
| `.claude/threads/<slug>.md` ([template](THREAD.md)) | one thread's detail | its `owner:` only | ≤ 2 500 characters |
| `.claude/state/live.md` | where the process physically stopped | the `state-live` hook; you read it, never write it or hand it over | — |
| `.claude/slices.json` | **compound-v:get-shit-done**'s scope rows and their status | that run | — |

`slices.json` is JSON because its status is what a long run quietly rewrites in its own favour; a
row holds only the fields that let an outsider check it, never the run's story, and **Next** names
a row id. A thread file and its STATE.md row split the same way: the row is a status line, the file
the detail. Two files that can disagree go stale in one of them; two that cannot overlap do not.

## Your role picks your file

Read the header line of `.claude/STATE.md` first.

- **Worker**: your first message was another session's brief, or the header names a master that is
  not you. Write only your thread file. A fact worth keeping goes to the master as a `в память: …`
  line in your report: you write neither STATE.md nor auto-memory, whose directory every worktree
  shares and where the last writer wins. Your worktree's STATE.md is a snapshot from when you
  branched; read `git show main:.claude/STATE.md`.
- **Master**: the header names you. You alone write STATE.md, rewriting it whole after each of your
  steps. Read a worker's thread with `git show <branch>:.claude/threads/<slug>.md`, never edit it,
  and take its row's status from the worker's report. A thread you run yourself gets a file with
  `owner: master`.
- **Taking over**: a top-level session that continues the run rewrites the header with its own
  session id (the `local_…` id other sessions message it by), and the master named there stops
  writing. A session opened beside a master that is still working runs as a thread instead.
- **Solo**: no master, one session. You write STATE.md by the same rules, header without a master.

A subagent or parallel batch (**compound-v:batched-implementation**) writes neither file: the
orchestrator records what each returns, in the order verdicts land. Disjoint in the code, they
would still collide on the one path they all write.

## Which repo

`git -C <the files you are changing> rev-parse --show-toplevel`, not the working directory, which
may merely *contain* repos: a state file outside a git work tree describes no single project and
loads into every session opened there. A run across two repos keeps state in each, naming the other
in one line — never a shared one above them.

## If the state already exists

1. `git log --oneline -20` and `git status --porcelain`.
2. Read STATE.md, and the thread file whose `branch:` is yours.
3. Continue from **Next**. Re-plan nothing it settled; retry nothing under **Do not**. What a
   commit backs needs no re-verification. A dirty tree, or commits newer than the file's rewrite
   time, are work a killed session never recorded: re-verify that tail, neither trust nor redo it.
   **Claim only the part this run can account for**: a change neither the file nor the plan explains
   may be the user's or a parallel session's — leave it, never revert or build on it, and record it
   under **Decisions**.
4. If the goal is open and the work unattended, quote the **Goal** line back to the user. It is
   what arms their harness's goal or watchdog mechanism, if it has one; a skill cannot arm it.

## If it does not exist

1. Copy this skill's template and fill it in: `STATE.md` to `<repo>/.claude/STATE.md` as master or
   solo, `THREAD.md` to `<repo>/.claude/threads/<slug>.md` as a worker or for a master's own
   thread. `<slug>` is the branch name after its last `/` (`claude/fix-auth-29fefc` →
   `fix-auth-29fefc`); a thread with no branch takes a dated slug. Never a number: numbers handed
   out in parallel collide.
2. If the work is risky or spans days, branch first: `git switch -c run/<slug>`.
3. Commit it alone: `chore: open run state`.
4. Say in one line: the branch, and the **Goal** text the run is aimed at.

## While working

- One completed step = one commit whose body carries its evidence line (`<command>` exit 0, "<the
  proving output line>"), and that commit rewrites your state file. Under
  **compound-v:batched-implementation** the step is the *batch*: the implementer's per-task commits
  are not yet rechecked and leave the state file alone; the batch's trailered commit moves it.
  Outside that exemption, never commit code without rewriting your state file.
- Add to **Do not** whenever an approach fails. It stops a fresh session repeating a dead end, and
  it is the part git history cannot recover.
- **Write a user's mid-run steer into the state file, in their words, before you act on it** — a new constraint, a
  redirect, a reversal of something **Next** or **Do not** assumed — dated, with its object when the
  words alone do not carry it ("not that" is nothing without what it refers to). It goes under
  **Goal** when it changes the goal (rewrite that part, stop the work that served only it), else
  under **Decisions**. Its only other home is the transcript, which a fresh session never reads, and
  a paraphrase hands over your reading instead of the instruction. A correction spent once this step
  lands stays out.
- **Decide and record; only a hard gate waits.** The entry skill's intake round wrote **Decisions** once. A later judgment — a retry cap, a library, a scope reading — reads it first; if it is not there, take the reversible default and add it with its one-line reason. A **hard gate** — irreversible or outward-facing (push, merge, deploy, a message), money, a credential or identity check, a taste call with no defensible default — goes under **Waits on the human** as a **proposal, not a question**: the answer you'd pick and the reason, so a *no* comes back naming the constraint you were missing. A thing only a person can hand over (a credential, access) has nothing to propose: name it and what it unblocks. Keep building what does not depend on it, and send every pending gate in one message. A worker sends it to the master by `SendMessage`, never to the user; a subagent returns it to its parent.
- No calendar estimates. Size by steps and by what must be verified.

## Before a session ends with work unfinished

Rewrite your file whole. **Next** becomes one concrete action for a reader with zero context — the
file, the function, the command — naming the skill to invoke first when that is not obvious.
Commit. Then say in one line how to resume.

You are the one reader who cannot test that sentence, because you hold everything it leaves out.
When the session can dispatch and the work will resume unattended or in a session you won't be in,
hand a fresh read-only agent your state file and the repo — nothing else — and ask three
things: where the work stands, what it would do next, what it must not do. Compare its answers with
yours. Where one is wrong, fix the file, not the reader, and commit again; a session killed
mid-step resumes from this file and the repo, nothing from this session.

## Harness friction goes in a log, not in your head

**When the agent hits friction in the environment — a wrong flag set, a stale documented path, a
cwd trap, a missing helper — it appends one line and keeps working**, instead of silently routing
around it so the information evaporates. One tracked file at the repo root, one entry per hit:
timestamp, model, and one sentence saying what you were doing, the exact action, the exact failure,
and the change that would have avoided it. Give the file `merge=union` in `.gitattributes` so
parallel worktrees do not conflict on it.

This is **not** the always-loaded instruction file, which bans transient failures; its reader is
whoever repairs the environment, in batches, never per turn. **A log with no resolution path is a
graveyard.** It earns its place only if something periodically reads it and changes the
environment, and an entry closes when that change lands, not when someone reads it. One team gave
its own agent a channel to report tooling friction, and *"approximately 20% of messages warranted a
mergeable PR"* — self-reported and uncontrolled. Two conditions travel with it: the agent reports
only where it is genuinely blocked — *"too pushy and we'd get a flood of 'I had to think for a
moment' non-issues; too cautious and the agent silently ground through the same broken tool ten
times before giving up"* — and an entry is a lead, never a verdict on the run. The repair has to be
made by the team using the kit rather than handed down, or people use it where it works and quietly
abandon it where it does not.

## When a thread or the run is done

The commit that closes a thread deletes its file and carries the thread's conclusion in its body —
the owner's last commit, or the master's merge; the master drops its row in the next rewrite. A
conclusion that must outlive the commit goes to `docs/`. STATE.md is deleted only when the whole
run is finished *and* the human has confirmed it, with `slices.json` if the run opened one. A
session ending is not a run ending.

Sweep before you delete. Sort each **Do not** entry and evidence line: a dead end that only makes
sense against this goal dies with the file, but the command that finally reproduced the bug, the
env quirk that cost an hour, and the approach that will look attractive again are facts about the
repo. Their home is `CLAUDE.md`/`AGENTS.md`, the file every session already reads
(**compound-v:context-engineering** owns what qualifies). Promote in the same commit that deletes;
a fact you meant to move afterwards is a fact you lost.

## What an unattended run owes you — five bounds

Work that outlives a session is work nobody is watching. Loop engineering — coined by Addy Osmani,
*"replacing yourself as the person who prompts the agent"* — bounds each run with five things.
State them in `.claude/STATE.md` before a run goes unattended; none can be recovered after the fact:

1. **A machine-checkable stop condition.** Not "when it's done" — a predicate something can evaluate.
   `get-shit-done`'s ledger rows are this kit's version.
2. **A cost ceiling.** Inference spend, wall clock, or both.
3. **A permission boundary** — what the run may change without asking. One-way doors (schema, public
   API, spend, irreversible writes) sit outside it by default.
4. **An escalation policy** — the named condition on which it stops and asks, decided in advance.
5. **Independence between the verifier and the implementer.** Whatever checks the work must not be
   the thing that produced it; that is why `recheck` is read-only.

**Bounds 2–4 are intake questions; 3 and 4 end in the hard-gate batch — name where it goes.** Nobody
reads an unattended transcript, so a gate that resolves to a message in the log is a run that has
quietly stopped. Write one out-of-band channel into **Decisions** before the run starts; for a
worker it is `SendMessage` to the master. **A channel used for progress stops being read**, so fire
it only on a gate batch and on terminal state, never per step or per landed batch.

## Budget

Characters, not lines — a line cap is dodged by long lines: STATE.md ≤ 4 000, a thread file
≤ 2 500, **Decisions** ≤ 10 entries (a dropped one lives in git). Count with
`LC_ALL=en_US.UTF-8 wc -m <file>`; a plain `wc` can count bytes, and Cyrillic is two each. Past
budget, rewrite shorter: a start-of-session hook that re-injects the file truncates it, and a
handoff nobody reads to the end is one whose tail silently stops existing. Section order is the
fallback — the thread table sits late so a cut takes rows, not **Do not**.

These files are **run scaffolding, not documents**: they do not count against the
one-new-document-per-change cap in `using-compound-v`.
