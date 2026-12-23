---
name: handoff
description: 'State that outlives a session: where it lives, who writes it and when, how to pick up a run that died, and the bounds of unattended work. Use when starting multi-session or unattended work, or when the user says continue or resume (in any language) and an earlier session may have been cut off. Ending a session is the /close command. Triggers in any language, including Russian: "продолжи прошлую сессию", "сессия оборвалась", "ночной прогон без меня".'
---

# Handoff

A fresh session needs three things git cannot give it: the next step, what is still open, and what must not be done.
Measured on 14 real continuations: those came from **Next**, **Do not** and **Waits on him**, two fifths of the file. Lists of
what was done and rows of closed threads answered nothing.

## One file, one place, out of git

`<main checkout>/.claude/state/STATE.md`, at most 4 000 characters, the same file for every worktree. `close.py save`
writes it and keeps the older ones in `.claude/state/closed/`. **Never commit it**: of 719 committed versions in three
repos, sessions loaded 129.

| Who | Writes | When |
|---|---|---|
| a single session | the note | once, in `/close` |
| a master | the note | once after it has handed out work (`save --open`: decisions in force, a row per open session), once in `/close` |
| a worker | nothing | its brief carries the state in, its report carries it out |
| a subagent | nothing | it returns to its parent |

`save` asks for the stamp of the note you read. If another session has written since, merge the two and save again.
In a long run `slices.json` stays the scope ledger of **compound-v:get-shit-done**; the note names a row id, never repeats it.

## Continuing

1. The SessionStart hook has printed the note and the sessions that ended without a close. `git log --oneline -20`, `git status --porcelain`.
2. A session that was cut off wrote nothing down, and its transcript holds everything: `python3 ~/.claude/hooks/close.py list <id>` prints each of the user's messages and what came of it, `close.py turn N <id>` one turn in full. If it names a broken workflow run, resume it with `resumeFromRunId` before anything else.
3. Work from **Дальше**. Retry nothing under **Нельзя**. Re-verify what the dead session left uncommitted: neither trust nor redo it. **Claim only the part this run can account for**: a change nobody explains may be the user's or a parallel session's.

## While working

- One completed step = one commit whose body carries its evidence line (`<command>` exit 0, "<the proving output line>"). The state file is not part of it.
- A steer from the user in the middle of a run needs no note of yours: his words are in the transcript, and `/close` reads them from there.
- **Decide and record; only a hard gate waits.** Take the reversible default, say it in the worker's brief or in the commit body with its one-line reason. A **hard gate** — irreversible or outward-facing (push, merge, deploy, a message), money, a credential or identity check, a taste call with no defensible default — goes to the user as a **proposal, not a question**: the answer you would pick and why. Keep building what does not depend on it, and send every pending gate in one message. A worker sends it to the master by `SendMessage`; a subagent returns it to its parent.
- No calendar estimates. Size by steps and by what must be verified.

## Ending

`/close`. Unfinished work is finished, not handed over; what only the user can do is named to him.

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

## What an unattended run owes you — five bounds

Work that outlives a session is work nobody is watching. Loop engineering — coined by Addy Osmani,
*"replacing yourself as the person who prompts the agent"* — bounds each run with five things.
State them in the state file before a run goes unattended; none can be recovered after the fact:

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
