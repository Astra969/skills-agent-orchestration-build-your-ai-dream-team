# Project Pulse dashboard: implementation plan

Build a small static dashboard that lets contributors see which of Mona's team projects are active, who owns them, their current status and priority, and what happened recently. Use readable cards, status badges, and short contributor-friendly summaries.

## File assignments

| File | Owner | Responsibility |
| --- | --- | --- |
| `app/index.html` | Coder | Create the page with the exact title and visible heading `Project Pulse`. Link `styles.css`, fetch `project-data.json`, and render one `.project-card` per project with its name, owner, status, recent activity, priority, and summary when present. Keep the rendering script inline. |
| `app/styles.css` | Designer | Own visual design, layout, information hierarchy, and accessibility. Style `.dashboard`, a responsive card grid, and `.project-card` with `border-radius` and `box-shadow`. Make status and priority badges readable and distinguishable without relying on color alone. |
| `app/project-data.json` | Coder | Provide strict JSON with a top-level `projects` array. Include multiple sample projects spanning different statuses and priorities. Each entry must include `name`, `owner`, `status`, `recentActivity`, and `priority`; include a short `summary` in the sample data. |
| `.vscode/launch.json` | Coder | Create a strict JSON configuration named **Run Project Pulse Dashboard**. Use a `node-terminal` launch with `python3 -m http.server 5500`, `cwd` set to `${workspaceFolder}/app`, and a `serverReadyAction` that matches the Python startup line and opens `http://localhost:%s/index.html`. Leave `.vscode/tasks.json` unchanged. |

## Dependencies and parallel work decisions

1. **Agree on the markup and data contract first.** The Orchestrator gives both agents the same CSS hooks: `.dashboard`, `.project-grid`, `.project-card`, `.status-badge`, `.priority-badge`, and `.dashboard-message`. Use visible badge text and lowercase, hyphenated variants such as `.status-badge--at-risk` and `.priority-badge--high`. Coder uses the data fields in the table; Designer styles the agreed hooks without depending on actual sample data.
2. **Build in parallel once the contract is set.** Designer edits only `app/styles.css` while Coder owns the other three files. Coder can write the HTML against the agreed schema while preparing the sample data; rendering checks need both files. The launch configuration can be written independently, but verifying the preview requires the complete `app/` directory.
3. **Integrate after both agents finish.** The Orchestrator checks that the rendered markup matches the stylesheet hooks and that all four files work together. Designer reviews the actual layout and accessibility and fixes CSS in its own file. If the review calls for markup changes, the Orchestrator routes them to Coder instead of letting both agents edit the HTML.

## Validation expectations

- **Data and rendering:** Parse both JSON files with `python3 -m json.tool`. Verify that `projects` is a nonempty array and every entry has the five required fields. Confirm the dashboard renders one card per entry and shows the data, including recent activity and priority. Insert data as text, not HTML. Check that an empty array shows an empty state and that a failed fetch, malformed JSON, or invalid data shape shows a readable error.
- **Visual and accessibility checks:** Test the layout at desktop and narrow widths (about 375 px); cards and long text should wrap without horizontal overflow. Check heading order, badge labels and contrast, and visible keyboard focus on any interactive elements.
- **Codespace preview:** In VS Code's **Run and Debug** panel, start **Run Project Pulse Dashboard**. Confirm the server runs from `app/` on port 5500 and the browser opens `/index.html` automatically, showing the styled cards rather than a directory listing. Confirm the stylesheet and JSON load successfully, then stop the preview server.

References: [Project Pulse brief](../.github/project-pulse-brief.md) and [Step 3 build requirements](../.github/steps/3-step.md).
