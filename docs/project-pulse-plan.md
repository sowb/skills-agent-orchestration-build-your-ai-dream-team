# Project Pulse implementation plan

## Goal

Build a polished, accessible static dashboard that helps contributors understand multiple projects at a glance: their owners, status, recent activity, and priority or risk.

## Phases and file assignments

1. **Agree on contracts:** The Orchestrator coordinates the Designer and Coder on the data fields, `.dashboard` and `.project-card` CSS hooks, responsive layout, and loading, empty, and error states.
2. **Design and prepare:**
   - **Designer:** Specify the visual hierarchy, card layout, status badges, priority treatment, accessibility, and responsive behavior. Provide guidance without editing the Coder's assigned files.
   - **Coder — `app/project-data.json`:** Create representative data with a top-level `projects` array. Each project has `name`, `owner`, `status`, `recentActivity`, and `priority`; an optional summary can add context.
   - **Coder — `.vscode/launch.json`:** Create strict JSON with a configuration named `Run Project Pulse Dashboard`. Run `python3 -m http.server 5500` from `${workspaceFolder}/app` and configure `serverReadyAction` to open `http://localhost:%s/index.html`. Verify that the readiness pattern matches the server output and that the required VS Code debugger support is available.
3. **Implement:**
   - **Coder — `app/index.html`:** Use the exact title `Project Pulse`, link `styles.css`, load `project-data.json`, and render visible `project-card` elements showing each project's fields. Render data as text and provide loading, empty, and error messages.
   - **Coder — `app/styles.css`:** Implement the Designer's direction using `.dashboard` and `.project-card`, rounded corners, shadows, clear typography, readable contrast, status badges, and a responsive layout.
4. **Integrate and validate:** The Orchestrator checks the combined result and coordinates corrections with the file owners. Record actual validation and remaining limitations in the final handoff.

## Dependencies and parallel work

- Agree on the data schema and CSS hooks before implementing files that depend on them. HTML depends on the JSON field names and the CSS hooks; the preview depends on the app being available.
- After the contract is agreed, Designer guidance and the Coder's data and launch configuration can proceed in parallel because their file scopes do not overlap.
- Dashboard implementation follows the design contract. Work on the same file must be sequential, and integrated validation follows completion of all four files.

## Validation expectations

- Parse both JSON files; check the project array and required fields, launch configuration name, working directory, command, and browser URL.
- Run the launch configuration in VS Code and confirm the server opens `index.html`, loads multiple data-driven cards, and stops cleanly. Check Codespaces port forwarding and behavior if port 5500 is occupied. Serve over HTTP rather than opening the page directly from the filesystem.
- Check wide and narrow layouts, keyboard use, semantic markup, contrast, readable long text, and status cues that do not rely on color alone.
- Exercise failed fetches, invalid data, an empty project list, missing optional summaries, and unknown statuses. Confirm the UI reports errors or provides sensible fallbacks.
- Record what was actually tested; the exercise's automated file and phrase checks alone do not prove the preview or interface works.

## Confirmed assumptions

- Representative project names and summaries are acceptable.
- The target Codespace has the debugger support needed for the launch configuration and server-ready output detection; verify the launch behavior during implementation.
