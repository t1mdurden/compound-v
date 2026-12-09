# STATE — <repo> · master `local_<id>` · rewritten <YYYY-MM-DD HH:MM>
Only the master named above writes this file, rewriting it whole (≤ 4 000 characters). The log is git; a thread's detail is `.claude/threads/<slug>.md`, written by its owner. A new master takes over by rewriting this header. Solo, with no master: drop the `· master …` part.

## Goal
<one sentence: what "done" looks like, as observable behavior. This is the stop condition for the whole run.>
- <YYYY-MM-DD> user: "<a mid-run steer, in their exact words>" — <"adds", or the part it replaces; a replacement also rewrites the sentence above>

## Do not
- <approach already tried and rejected, and why. This is the part git history cannot recover.>

## Waits on the human
- <a hard gate as a proposal: what, which kind (irreversible, outward-facing, money, credential or identity, taste with no default), the answer you'd pick, what it unblocks — all sent in one message — or "none">

## Next
- <the master's single next action, concrete enough to start without re-deriving anything: file, function, command; the skill to invoke first if not obvious>

## Decisions
- <YYYY-MM-DD> <the decision in force, in the user's words where they gave one> — <"intake", or "default: <one-line reason>">. ≤ 10; drop what no longer binds, git keeps it. Read before asking: a question this settles is never asked again.

## Threads
| thread | owner | branch | status | waiting on |
|---|---|---|---|---|
| <slug> | <master or `local_<id>`> | <branch, or "—"> | <one line> | <what unblocks it> |

Verify with: `<the exact command that proves the whole thing works end to end>`
