---
name: orchestrator-sessions
description: Route a multi-step OpenCode task through one coordinator session, keep worker activity out of the main chat, and resume the right session after a human decision.
---

# Orchestrator sessions

The main chat owns the conversation. One `session-orchestrator` child owns the work for each objective. The orchestrator can launch `explore` and `general` workers. Workers report to it; it reports to the main chat.

Use this for work with independent tracks, a verification pass, or a likely human decision. Handle a simple question or a small direct change in the main chat. Load this skill when the user asks for this workflow; `/orchestrate` is an explicit opt-in to delegation.

## Main chat

1. **Start one coordinator.** Pass the objective, scope and non-goals, relevant paths or prior decisions, expected deliverable, and what counts as verified. Pass project rules that matter to the task. Give the coordinator permission to delegate independent tracks within that scope. Do not launch its workers yourself.
2. **Remember the routing.** Keep the objective and coordinator's session ID together. For a follow-up, send the user's answer or revised instructions to that same session ID. Do not start a replacement for a normal follow-up. If more than one live objective matches a short answer, ask which one. If the original session is unavailable, reconstruct the brief from the last handoff and identify what you could not recover before starting over.
3. **Filter what reaches the user.** When the coordinator goes idle, relay only a new decision, a blocker needing intervention, or the final outcome. Treat an idle notification as a status signal, not proof of completion. Keep work-in-progress details available on request. Do not repeat a pending question when another result arrives. Keep the question attached to its objective until the user answers or the coordinator withdraws it.
4. **Resume deliberately.** Forward the answer to the same coordinator, including which decision it answers and any changed constraints. Retain the original objective. Tell the user when the result is ready and how it was verified. Mention any material limitation.

If `session-orchestrator` is unavailable or delegation is disabled, say so and offer to handle the task directly; do not silently flatten the tree into direct workers.

## Handoffs

Use plain text or Markdown. The labels below are a convention for the agents, not an OpenCode API.

- **DECISION** — objective, the single question (or a short set of genuinely independent choices), recommendation and trade-off, what is waiting, and what independent work remains active. Add a stable label, e.g. `D1: compatibility target`, so later reports and replies can refer to it.
- **BLOCKED** — what failed, what was already tried, and the smallest action needed to unblock it. If other work can proceed, continue it within scope.
- **DONE** — outcome, where to find it, verification actually performed, and any remaining caveats.
- **IN_PROGRESS** — internal only; if a progress report arrives while the main chat is active, do not mirror it unless the user asks.

Escalate choices only when the answer materially changes the work, permission is needed, or the user must act. Keep native permission prompts intact. Use the user's approved scope for any edits, network actions, or external effects.