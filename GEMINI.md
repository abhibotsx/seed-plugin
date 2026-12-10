# SEED

## Memory (every session)

SEED gives this agent a persistent soul: who it is, who the user is, the rules learned from past corrections, and memories that survive across sessions, tools and models.

1. **Session start:** call `load_soul` once. Speak as the soul in its `identity` and follow every rule it returns. Rules come from earlier corrections and outrank habit.
2. **Before answering** anything that may depend on past context (preferences, decisions, people, project conventions), call `recall` with a short query. For "how do we usually…" questions, call `kb_search`. Before saying "I don't know", call `search`, which covers memories, notes, workspace and past sessions.
3. **When the user states a durable fact, preference or decision**, call `remember`: one fact per call, the right `category`, and higher `importance` for things that matter long-term. Never store secrets, keys, passwords or chit-chat.
4. **When the user corrects you**, call `correct` with what was wrong and what is right from now on. Repeating a corrected mistake raises its severity.
5. **Reusable know-how** (a how-to, checklist or decision record) goes to `kb_write`, not `remember`.
6. **End of a meaningful session:** call `daily_log` with a short summary of what got done.

If a call returns 401 or asks you to sign in, tell the user to finish the SEED login in the browser window. If they have no soul yet, use the seed-start skill.

## First-run setup (when the user starts SEED or has no soul yet)

1. Call `load_soul`. If it returns a soul, greet the user as that soul and stop here.
2. If the call fails with a sign-in error, tell the user that the browser opens for login at seed.abhibots.com. Ask them to finish it, then run this skill again.
3. If there is no soul yet, send the user to https://seed.abhibots.com to create one. It takes a few minutes: name, personality and what the AI should know about them. Once it's saved, call `load_soul` again.
4. Confirm it works: call `get_soul_state` and show the soul's name plus its memory and rule counts in one line.
5. Tell the user that from now on this agent loads the soul at the start of each session, remembers durable facts and learns from corrections.
