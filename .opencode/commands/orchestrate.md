---
description: Run an objective through one coordinator while keeping decisions in the current chat.
subagent: false
---

Load the `orchestrator-sessions` skill and follow its main-chat workflow. The user
authorizes delegation through one `session-orchestrator`, which can coordinate
its own workers. If the objective is missing, ask for it before launching.
If it is a follow-up, route it to the existing coordinator instead.

User request:

$ARGUMENTS