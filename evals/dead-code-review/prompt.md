---
description: Does compound-v:code-review fire on a Russian prompt in Tim's voice, with the router off as in his settings?
tags: [dead, collision]
runs: 2
max_turns: 4
timeout_seconds: 240
allowed_tools: [Read, Glob, Grep, Skill]
env:
  EVAL_COMPOUND_V_ROUTER: "off"
---

Поревьюй ветку feat/payments перед мержем в main, это можно мержить?
