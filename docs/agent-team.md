# Agent team

I'm using GitHub Copilot CLI in a Codespace to orchestrate the custom agent team building Mona's Project Pulse dashboard.

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Gets the plan from the Planner, assigns file scopes, runs independent tasks in parallel and dependent tasks in sequence, and verifies the integrated dashboard. It coordinates without writing code. | [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md) |
| Planner | Claude Opus 5.5 (copilot) | Researches the repository and relevant docs, then produces an implementation plan with file assignments, dependencies, edge cases, and validation steps. It does not write code. | [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md) |
| Coder | GPT-5.5 (copilot) | Implements and validates dashboard logic within its assigned files, fixes bugs, and sets up the dashboard preview when assigned. | [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md) |
| Designer | Gemini 3.7 Flash (copilot) | Designs an accessible, responsive dashboard with clear information hierarchy, readable project cards, status badges, and visible priorities. | [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md) |
