# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate a four-agent team for Mona's Project Pulse dashboard:

| Agent | Model | Responsibility | Definition |
| --- | --- | --- | --- |
| **Orchestrator** | Gemini 4 Hydrogen | Coordinates the team, breaks the work into phases, assigns non-overlapping file scopes, and verifies the integrated result. | `.github/agents/orchestrator.agent.md` |
| **Planner** | Gemini 4 Hydrogen | Researches the repository and requirements, identifies risks and dependencies, and produces the implementation plan and validation expectations. | `.github/agents/planner.agent.md` |
| **Coder** | GPT-6 Luna | Implements the assigned application and support files with clear, testable code, explicit errors, and validation. | `.github/agents/coder.agent.md` |
| **Designer** | GPT-6 Luna | Defines the Project Pulse user experience, including information hierarchy, accessibility, responsive behavior, visual styling, and interaction flow. | `.github/agents/designer.agent.md` |

The Orchestrator will have the Planner establish the phases first, then coordinate the Designer and Coder while keeping overlapping file scopes separate. The Designer will shape a polished, accessible dashboard with clear project cards and status treatment; the Coder will implement the static app and any assigned launch support; and the Orchestrator will integrate and verify the result.

The learner controls staging, committing, and pushing the team's work.
