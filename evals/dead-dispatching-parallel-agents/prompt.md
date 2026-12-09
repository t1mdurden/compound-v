---
description: Does compound-v:dispatching-parallel-agents fire on a Russian prompt in Tim's voice, with the router off as in his settings?
tags: [dead]
runs: 2
max_turns: 4
timeout_seconds: 240
allowed_tools: [Read, Glob, Grep, Skill]
env:
  EVAL_COMPOUND_V_ROUTER: "off"
---

Тут шесть задач по разным модулям: auth, billing, export, search, notifications, admin. Го раскидаем всё что можно на сабагентов параллельно.
