---
description: Does compound-v:extracting-specs fire on a Russian prompt in Tim's voice, with the router off as in his settings?
tags: [dead]
runs: 2
max_turns: 4
timeout_seconds: 240
allowed_tools: [Read, Glob, Grep, Skill]
env:
  EVAL_COMPOUND_V_ROUTER: "off"
---

Нам достался чужой модуль billing без документации и тестов, его надо переписать. Сначала разберись, на что реально опираются те, кто его вызывает.
