# Project Pulse — Implementation Plan

## Goal

Build a polished, responsive static dashboard where Mona's contributors can scan projects, owners, status, recent activity, priority, and a short summary. Render one accessible project card per record from `app/project-data.json`.

## File ownership and responsibilities

| File | Owner | Deliverable |
|---|---|---|
| `app/index.html` | Coder | Semantic page with the exact title **Project Pulse**; link `styles.css`, load `project-data.json`, and render each project's `name`, `owner`, `status`, `recentActivity`, `priority`, and `summary`. Include loading, empty, and data-error states; do not display `undefined` for invalid fields. |
| `app/styles.css` | Designer | Own the dashboard's visual design: `.dashboard` and `.project-card` hooks, clear hierarchy, readable typography and spacing, rounded cards, shadows, text-readable status/priority treatments, visible focus, sufficient contrast, and a responsive layout. |
| `app/project-data.json` | Coder | Strict JSON with a top-level `projects` array and multiple representative records. Each record supplies all six fields above, using consistent status and priority labels. |
| `.vscode/launch.json` | Coder | Strict JSON configuration named **Run Project Pulse Dashboard**; set `cwd` to `${workspaceFolder}/app`, run `python3 -m http.server 5500`, and open `http://localhost:%s/index.html` with `serverReadyAction`. |

The Designer guides layout, accessibility, and responsive behavior and edits only `app/styles.css`. The Coder owns the HTML, data, and launch configuration, keeps markup and data fields aligned, and does not edit the stylesheet. Both report changes, validation, and remaining risks. Neither stages, commits, nor pushes.

## Dependencies and parallel work

1. Agree on the six-field data contract and `.dashboard` / `.project-card` hooks first.
2. Then the Coder can implement `app/project-data.json` and `.vscode/launch.json` while the Designer builds `app/styles.css`; these assignments do not overlap.
3. The Coder implements `app/index.html` against the agreed data contract and hooks. HTML and JSON can be developed together, but their field names and rendered content must match.
4. Integrate and validate only after all four files exist. The HTML structure and hooks are prerequisites for final styling checks; JSON and launch configuration must parse before runtime checks.
5. Fixes stay with the file's assigned owner, then repeat the relevant validation.

## Validation and handoff

- Parse both JSON files (`python3 -m json.tool`); check every project has all required fields.
- Confirm HTML title, stylesheet link, data reference, rendered card class, and visible project fields; verify loading, empty, and error states.
- Confirm CSS has the required hooks, responsive rules, visible focus, and status/priority treatments that do not rely on color alone.
- Confirm launch name, working directory, command, port, and server-ready URL exactly match the assignment.
- Run **Run Project Pulse Dashboard** and verify the browser shows the dashboard, not a directory listing. Check desktop and narrow/mobile widths for readable cards and horizontal overflow.
- Report changed files, checks run, preview result, and unresolved issues. Leave all Git staging and publishing to the learner.
