# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate the work of building Mona's Project Pulse dashboard. The custom agents below are defined in `.github/agents/`.

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 (copilot) | Breaks down requests, delegates to Planner, Coder, and Designer with explicit file scopes, runs work in parallel only when scopes don't overlap, and verifies the integrated result. Does not implement. | `.github/agents/orchestrator.agent.md` |
| Planner | Claude Opus 5.5 (copilot) | Researches the repo and docs, then returns ordered steps, file assignments, dependencies, edge cases, and validation expectations. Does not write code. | `.github/agents/planner.agent.md` |
| Coder | GPT-5.5 (copilot) | Implements logic and fixes bugs within its assigned files, plus runnable-app support such as `.vscode/launch.json` (cwd `${workspaceFolder}/app`, opens `index.html`). | `.github/agents/coder.agent.md` |
| Designer | Gemini 3.7 Flash (copilot) | Handles UI/UX, accessibility, and visual design: a polished, responsive dashboard with project cards, status badges, and `.dashboard` / `.project-card` CSS hooks. | `.github/agents/designer.agent.md` |

All agents are told not to stage, commit, or push; I control git through Copilot CLI prompts.
