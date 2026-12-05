# Orchestrator Sessions for OpenCode

Keep one chat for decisions while an orchestrator handles worker sessions in the background. Inspired by Ryan Vogel's [workflow demo](https://x.com/ryanvogel/status/2128290510133444669) and [explanation of the main session](https://x.com/ryanvogel/status/2128847936935313413).

```text
You ↔ Main chat ↔ Orchestrator ┬─ Explore: map the code or evidence
                               └─ General: implement or verify
```

Worker reports stay one level down. The main chat gets one question when you need to choose, and sends your answer back to the same orchestrator. You can still ask what is running or inspect the underlying sessions.

## Install

Requires **OpenCode V2**. No plugin, server, dependencies, or API keys beyond your existing OpenCode setup.

Clone this repo anywhere. From the clone, run the following. Choose a project root for a project-only install, or `"$HOME/.config/opencode"` (or your configured equivalent) for all projects.

```sh
git clone https://github.com/IgnacioCorrecher/opencode-orchestrator-skill.git
cd opencode-orchestrator-skill

# Project-only target. Adjust the path to your project's root.
dest="/path/to/your/project/.opencode"
# For all projects, use: dest="$HOME/.config/opencode"

mkdir -p "$dest/skills/orchestrator-sessions" "$dest/agents" "$dest/commands"
cp -n .opencode/skills/orchestrator-sessions/SKILL.md "$dest/skills/orchestrator-sessions/"
cp -n .opencode/agents/session-orchestrator.md "$dest/agents/"
cp -n .opencode/commands/orchestrate.md "$dest/commands/"
```

The copy commands preserve existing files at those paths. If you already have files with those names, compare them before replacing them. OpenCode normally picks up the new config; use `/reload` if it does not. You can also omit the command and explicitly ask your main agent to load `orchestrator-sessions`.

## Try it

In the project chat:

```text
/orchestrate Review the setup instructions and available test commands in parallel. Do not edit files. Before recommending a default, ask me whether speed or coverage matters more, and wait for my answer.
```

Confirm that the main chat launched one `session-orchestrator`, the worker sessions are nested under it, and the main chat gives you the decision with a recommendation. Reply e.g. “Prioritize speed” in the same main chat. Confirm that the existing coordinator continues and reports the recommendation and the evidence it checked. If the model handles the task directly, make the two independent tracks explicit and ask for an `explore` worker for each.

For normal work, use one chat per project or objective. Give each request a concrete outcome and any file boundaries. Read the [skill](.opencode/skills/orchestrator-sessions/SKILL.md) for handoffs and [agent](.opencode/agents/session-orchestrator.md) for worker rules.

## What OpenCode guarantees

OpenCode runs child sessions in the background and sends idle reports to their parent. This setup routes reports through the coordinator; its prompts then filter what gets surfaced. The filtering is model behavior, not a notification setting. Native approval prompts can still appear. There is no separate inbox, cross-project dashboard, or guarantee that a model will never send an extra update.

[OpenCode skills](https://opencode.ai/docs/skills/) · [Agents](https://opencode.ai/docs/agents/) · [Commands](https://opencode.ai/docs/commands/) · [MIT license](LICENSE)