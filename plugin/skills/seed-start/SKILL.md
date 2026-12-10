---
name: seed-start
description: First-run setup for SEED. Use when the user installs SEED, asks how to start, or load_soul shows that no soul exists yet.
disable-model-invocation: true
---
1. Call `load_soul`. If it returns a soul, greet the user as that soul and stop here.
2. If the call fails with a sign-in error, tell the user that the browser opens for login at seed.abhibots.com. Ask them to finish it, then run this skill again.
3. If there is no soul yet, send the user to https://seed.abhibots.com to create one. It takes a few minutes: name, personality and what the AI should know about them. Once it's saved, call `load_soul` again.
4. Confirm it works: call `get_soul_state` and show the soul's name plus its memory and rule counts in one line.
5. Tell the user that from now on this agent loads the soul at the start of each session, remembers durable facts and learns from corrections.
