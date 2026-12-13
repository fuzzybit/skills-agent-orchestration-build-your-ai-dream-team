# Project Pulse — Implementation Plan

## Dashboard goal

Build a lightweight, polished static dashboard that lets Mona's contributors quickly scan active projects, owners, current status, recent activity, priority or risk, and concise contributor-friendly summaries. The first view should clearly present the **Project Pulse** title and readable project cards in a responsive layout.

The implementation must remain limited to:

- `app/index.html`
- `app/styles.css`
- `app/project-data.json`
- `.vscode/launch.json`
- This plan deliverable, `docs/project-pulse-plan.md`

## Ordered phases

1. **Approve and freeze the data contract.**
   - Use a top-level `projects` array.
   - Every project has `name`, `owner`, `status`, `recentActivity`, `priority`, and `summary`.
   - Use descriptive, consistent status labels such as `Active`, `In Review`, `Planning`, or `On Hold`.
   - Use descriptive, consistent priority labels such as `High`, `Medium`, or `Low`.
   - Define `.dashboard` as the project collection container and `.project-card` as each card.

2. **Prepare visual direction.**
   - The Orchestrator assigns `app/styles.css` to the Designer.
   - The Designer establishes hierarchy, card structure, spacing, badges, contrast, focus states, rounded corners, shadows, and narrow-screen behavior before final integration.

3. **Implement the Coder-owned files.**
   - The Coder creates `app/index.html`, `app/project-data.json`, and `.vscode/launch.json`.
   - The Coder keeps HTML field names and JSON keys synchronized, including `summary`.
   - The Coder also implements loading, empty, and data-error states.

4. **Integrate and validate sequentially.**
   - Verify that markup hooks, JSON fields, and CSS selectors agree.
   - The Coder fixes only Coder-owned files; the Designer fixes only `app/styles.css`.
   - Re-run syntax and browser checks after any correction.

5. **Perform final handoff checks.**
   - Report files changed, validation performed, launch behavior, and remaining risks.
   - Implementation agents do not stage, commit, or push changes; those Git operations remain learner-controlled.

## Exact file assignments

| File | Primary owner | Required implementation |
|---|---|---|
| `app/index.html` | Coder | Use the exact title `Project Pulse`; link `styles.css`; load or reference `project-data.json`; use semantic and accessible markup; render one visible `project-card` per project; show `name`, `owner`, `status`, `recentActivity`, `priority`, and `summary`; include clear loading, empty, and data-error states. |
| `app/styles.css` | Designer | Own all dashboard styling. Include `.dashboard` and `.project-card`; provide readable typography and spacing, `border-radius`, `box-shadow`, a responsive card layout, visible status and priority treatments, accessible contrast, and visible keyboard focus. |
| `app/project-data.json` | Coder | Use a top-level `projects` array. Every project must include `name`, `owner`, `status`, `recentActivity`, `priority`, and `summary`. Use representative multiple-project data with consistent status and priority vocabulary. Preserve JSON array order unless the implementation is explicitly given a sorting requirement. |
| `.vscode/launch.json` | Coder | Create strict JSON with no comments. Name the configuration `Run Project Pulse Dashboard`; set `cwd` to `${workspaceFolder}/app`; run `python3 -m http.server 5500`; and use `serverReadyAction` to open `http://localhost:%s/index.html`. |

## Designer responsibilities

- Guide layout, information hierarchy, accessibility, visual clarity, and responsive behavior.
- Create a polished card dashboard rather than a bare HTML page.
- Establish a strong first view: title, project collection, project name, owner, status, recent activity, priority, and contributor-friendly summary.
- Use visible text-based status badges and distinguish priority with text or symbols as well as visual styling; do not rely on color alone.
- Use deterministic `.dashboard` and `.project-card` selectors.
- Provide rounded corners, shadows, readable spacing, and consistent typography.
- Validate contrast, wrapping, overflow, keyboard focus, and desktop and narrow/mobile rendering.
- Modify only `app/styles.css` unless the Orchestrator explicitly assigns a markup change.
- Do not stage, commit, or push.

## Coder responsibilities

- Implement only `app/index.html`, `app/project-data.json`, and `.vscode/launch.json`.
- Keep markup, JSON keys, and sample values synchronized.
- Render data explicitly and avoid undefined text or JavaScript failures from malformed records.
- Implement a clear loading state, no-project state, and data-load error state.
- Use strict launch JSON and the exact name, command, port, working directory, server-ready action, and URL.
- Validate HTML/JSON/launch syntax and browser behavior.
- Do not edit `app/styles.css`.
- Do not stage, commit, or push.

## Dependencies

1. The data contract and card hooks must be fixed before markup and CSS integration.
2. `app/project-data.json` is the source for HTML rendering and must agree with the required fields.
3. `app/index.html` markup and `.project-card` structure are prerequisites for final card styling.
4. `app/styles.css` can be designed only after the card hooks are settled.
5. `app/index.html`, `app/styles.css`, and `app/project-data.json` must exist before browser rendering is checked.
6. JSON syntax must pass before browser validation.
7. Launch validation requires `.vscode/launch.json`, a valid `app/` working directory, and a working `index.html`.
8. Browser validation follows file integration and launch configuration completion.

## Parallel and sequential decisions

### Can run in parallel

- The Designer owns and implements `app/styles.css` while the Coder prepares `app/project-data.json`, because the settled hooks and data contract do not overlap file ownership.
- The Coder can create `.vscode/launch.json` while the Designer is styling, because it has no write overlap with `app/styles.css`.
- The Coder can coordinate `app/index.html` and `app/project-data.json` as one implementation stream.

### Must run sequentially

- Contract approval precedes repository implementation.
- HTML and JSON field synchronization precede integrated rendering checks.
- HTML, CSS, and JSON must exist before browser validation.
- JSON parsing and launch JSON parsing precede runtime validation.
- Integration checks follow individual file implementation.
- The Coder or Designer fixes only the file owned by that role, then the fix is revalidated.

## Validation

### File and syntax

- Confirm all four app/config files exist:
  - `app/index.html`
  - `app/styles.css`
  - `app/project-data.json`
  - `.vscode/launch.json`
- Parse `app/project-data.json` with `python3 -m json.tool`.
- Confirm the top-level value is `projects` and that every project contains `name`, `owner`, `status`, `recentActivity`, `priority`, and `summary`.
- Confirm `app/index.html` has the exact title `Project Pulse`, links `styles.css`, references `project-data.json`, and creates cards with the `project-card` class.
- Confirm HTML visibly shows all required project fields.
- Confirm `app/styles.css` contains `.dashboard`, `.project-card`, `border-radius`, `box-shadow`, and responsive layout rules.
- Parse `.vscode/launch.json` as strict JSON and confirm it contains no comments.
- Confirm launch `cwd` is `${workspaceFolder}/app`, command is `python3 -m http.server 5500`, configuration name is `Run Project Pulse Dashboard`, and server-ready URL is `http://localhost:%s/index.html`.

### Launch and browser

- Start **Run Project Pulse Dashboard** from Run and Debug.
- Verify that the server serves from `app/` on port 5500 and opens `http://localhost:%s/index.html`.
- Confirm the browser shows the dashboard frontend rather than a directory listing.
- Inspect desktop and narrow/mobile widths for overflow, wrapping, readable cards, badge clarity, and hierarchy.
- Confirm status and priority remain understandable from text, not only color.
- Stop the preview server after validation.

### Handoff

- Report files changed, checks performed, launch result, and unresolved risks.
- Confirm implementation agents did not stage, commit, or push.
- Git operations remain the learner's responsibility.

## Edge cases

- Empty `projects` array: show a clear no-project state.
- JSON load, parse, or network failure: show an explicit loading or data-unavailable state.
- Missing fields or malformed records: do not emit `undefined`; validate the contract and report or skip invalid records cleanly.
- Long project names, owners, summaries, or activity strings: wrap safely and preserve full text access.
- Large project counts: use a responsive collection layout rather than fixed-width rows.
- Status and priority ambiguity: use only the agreed descriptive labels and text treatments.
- Narrow viewports: prevent horizontal overflow and preserve readable spacing.
- Port 5500 conflict: report the conflict without silently changing the required port or URL.
- `file://` opening: unsupported for the final experience; use the static server because JSON loading and launch behavior require serving `app/`.
- Launch readiness: open `/index.html`, never `/` or a directory listing.
