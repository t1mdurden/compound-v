---
thread: <slug>
owner: <master, or the owning session's local_<id>>
branch: <the thread's working branch, or — for a master's thread with no branch>
opened: <YYYY-MM-DD>
---
Only the owner writes this file, rewriting it whole (≤ 2 500 characters). The commit that closes the thread deletes it and carries its conclusion in the body.

**Goal:** <one sentence: what this thread delivers, as observable behavior>

**Where it stands:** <what is built and verified, with the commit; what is not>

**Next step:** <one concrete action for a reader with zero context: file, function, command>

**Proof:** `<one read-only command>` → <the output that means it works>

**Do not (this thread only):**
- <approach tried and rejected here, and why>

**Decisions (this thread only):**
- <YYYY-MM-DD> <decision, in the user's or master's words> — <source or one-line reason>
