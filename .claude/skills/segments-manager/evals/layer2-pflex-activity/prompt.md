---
tags: [skill-creator]
max_turns: 30
timeout_seconds: 900
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

in the workflows repo (the sibling checkout of team-redbull/workflows) i need temporal activities to attach a cluster to a PowerFlex storage array through segments manager, and to detach it again. follow how the existing segment_lifecycle activities talk to segments manager (auth, error classes, retryable vs not). just write me the activity code + pydantic models in a new file, I'll wire them into the worker myself.
