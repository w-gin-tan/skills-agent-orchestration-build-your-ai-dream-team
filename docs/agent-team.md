# Agent team

I will use GitHub Copilot CLI in a Codespace to orchestrate the custom agent team that builds Mona's Project Pulse dashboard.

- **Orchestrator** - Uses **Claude Opus 5.5 (copilot)** to coordinate the team, translate the implementation plan into phased tasks, assign file scopes, and verify the integrated result. Its definition is at `.github/agents/orchestrator.agent.md`.
- **Planner** - Uses **Claude Opus 5.5 (copilot)** to research the repository and produce a practical implementation plan covering files, dependencies, edge cases, and validation. Its definition is at `.github/agents/planner.agent.md`.
- **Designer** - Uses **Gemini 3.7 Flash (copilot)** to design the responsive dashboard experience, accessibility, visual hierarchy, project cards, status treatment, and polished CSS. Its definition is at `.github/agents/designer.agent.md`.
- **Coder** - Uses **GPT-5.5 (copilot)** to implement the assigned application code, runnable configuration, and testable behavior while following the project's existing patterns. Its definition is at `.github/agents/coder.agent.md`.
