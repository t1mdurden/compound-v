---
description: Does compound-v:simplest-thing-that-works fire on a Russian prompt in Tim's voice, with the router off as in his settings?
tags: [dead]
runs: 2
max_turns: 4
timeout_seconds: 240
allowed_tools: [Read, Glob, Grep, Skill]
env:
  EVAL_COMPOUND_V_ROUTER: "off"
---

Хочу раскладывать обращения в поддержку по категориям. Нужен для этого агент, или хватит правила или SQL-запроса? Не хочу оверинжинирить.
