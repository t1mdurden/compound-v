---
description: Does compound-v:systematic-debugging fire on a Russian prompt in Tim's voice, with the router off as in his settings?
tags: [control]
runs: 2
max_turns: 4
timeout_seconds: 240
allowed_tools: [Read, Glob, Grep, Skill]
env:
  EVAL_COMPOUND_V_ROUTER: "off"
---

После деплоя сегментатор падает с KeyError на части файлов, на остальных работает. Почини.
