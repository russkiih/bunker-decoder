# bunker-decoder

## Owner shorthand: "swarm super N"
When the owner says **"swarm super N"** (e.g. "swarm super 80"): run a swarm of worker agents in parallel, then a fresh
independent supervisor agent ("super") scores the assembled result out of 100. N is the pass mark in percent. Below N:
apply the supervisor's named fixes, then re-score with a NEW supervisor that has not seen the work. Ship only at N or more.
Do not ask what it means. Full method: russkiih/ops `learnings/agents.md`.
