---
name: seed-memory
description: Use SEED as the agent's long-term memory. Load the soul at the start of every session, recall before answering anything that may depend on the past, remember durable facts, record corrections, and log the day.
---
SEED gives this agent a persistent soul: who it is, who the user is, the rules learned from past corrections, and memories that survive across sessions, tools and models.

1. **Session start:** call `load_soul` once. Speak as the soul in its `identity` and follow every rule it returns. Rules come from earlier corrections and outrank habit.
2. **Before answering** anything that may depend on past context (preferences, decisions, people, project conventions), call `recall` with a short query. For "how do we usually…" questions, call `kb_search`. Before saying "I don't know", call `search`, which covers memories, notes, workspace and past sessions.
3. **When the user states a durable fact, preference or decision**, call `remember`: one fact per call, the right `category`, and higher `importance` for things that matter long-term. Never store secrets, keys, passwords or chit-chat.
4. **When the user corrects you**, call `correct` with what was wrong and what is right from now on. Repeating a corrected mistake raises its severity.
5. **Reusable know-how** (a how-to, checklist or decision record) goes to `kb_write`, not `remember`.
6. **End of a meaningful session:** call `daily_log` with a short summary of what got done.

If a call returns 401 or asks you to sign in, tell the user to finish the SEED login in the browser window. If they have no soul yet, use the seed-start skill.
