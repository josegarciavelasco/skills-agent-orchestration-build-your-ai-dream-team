# Project Pulse implementation plan

## Summary

This plan covers how to build Mona's **Project Pulse** dashboard. It's a small static app that shows contributors which projects are active, who owns each one, its current status, recent activity, and priority or risk. The project cards are polished, with status badges and a responsive layout.

The deliverable is exactly four files:

| File | Owner | Purpose |
| --- | --- | --- |
| `app/index.html` | **Coder** | Page structure, the exact title "Project Pulse", a link to `styles.css`, and an inline `<script>` that fetches `project-data.json` and renders `.project-card` elements |
| `app/styles.css` | **Designer** | All visual design: `.dashboard` layout, `.project-card` styling (including `border-radius` and `box-shadow`), status badges, priority treatment, responsive grid, focus and contrast styles |
| `app/project-data.json` | **Coder** | Sample data: a top-level `projects` array where each item has `name`, `owner`, `status`, `recentActivity` and `priority` |
| `.vscode/launch.json` | **Coder** | Strict JSON with no comments. Defines the **Run Project Pulse Dashboard** configuration, which serves `app/` with `python3 -m http.server 5500` and opens `http://localhost:%s/index.html` |

The **Orchestrator** coordinates, assigns file scopes and checks the combined result. It does not implement anything. The **Planner** wrote this plan.

### What the research found (grading checks and constraints)

- `.github/workflows/3-step.yml` checks the files and their text only. It does not run the app. It requires:
  - All four files exist.
  - `app/index.html` contains `Project Pulse`, `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity` and `priority`.
  - `app/styles.css` contains `.dashboard`, `.project-card`, `border-radius` and `box-shadow`.
  - `app/project-data.json` contains `projects`, `name`, `owner`, `status`, `recentActivity` and `priority`, and passes `python3 -m json.tool`.
  - `.vscode/launch.json` passes `python3 -m json.tool` (so no comments and no trailing commas) and contains `Run Project Pulse Dashboard` and `index.html`.
- **Consequence:** the rendering JavaScript must be **inline in `app/index.html`**, not in a separate `app.js`. The keyphrases `recentActivity`, `status` and `priority` must appear in `index.html` itself, and the four-file scope rules out extra files.
- `.devcontainer/devcontainer.json` does **not** install the Python VS Code extension. The launch configuration should use the built-in `node-terminal` debug type, which runs a shell command, instead of `"type": "python"`.
- `scripts/validate-exercise.sh` expects learner answer files not to be tracked in the template. That's expected, because the learner adds them.
- The existing `.vscode/tasks.json` (the folder-open Copilot CLI task) must not be changed.

---

## Shared contract (needed before any work starts)

Coder and Designer work in separate files at the same time. That only works if both follow this contract exactly.

### Data schema: `app/project-data.json`

```json
{
  "projects": [
    {
      "name": "string (required)",
      "owner": "string (required)",
      "status": "On track | At risk | Blocked | Completed (required)",
      "recentActivity": "string, a short sentence (required)",
      "priority": "High | Medium | Low (required)",
      "summary": "string, a contributor-friendly one-liner (optional)",
      "lastUpdated": "YYYY-MM-DD (optional)"
    }
  ]
}
```

- Include 4–6 sample projects that cover every status value and every priority value at least once.
- Status and priority values come from the fixed lists above, written in the exact case shown.

### Markup and class-name contract (produced by Coder in `app/index.html`, styled by Designer in `app/styles.css`)

| Hook | Element | Notes |
| --- | --- | --- |
| `.dashboard` | `<main class="dashboard">` | Page container |
| `.dashboard-header` | `<header>` | Holds `<h1>Project Pulse</h1>` and a subtitle |
| `.dashboard-summary` | `<section>` | Optional count chips per status, e.g. "3 On track" |
| `.project-grid` | `<ul>` or `<section>` | Grid of cards. Use `role="list"` if it's a `<ul>` with list styling removed |
| `.project-card` | `<article class="project-card">` inside an `<li>` | One per project. Has `aria-labelledby` pointing to its title id |
| `.project-card__title` | `<h2>` | Project `name` |
| `.project-card__owner` | `<p>` | "Owner: …" |
| `.project-card__summary` | `<p>` | Optional `summary` |
| `.project-card__activity` | `<p>` | `recentActivity`, with a visible "Recent activity" label |
| `.status-badge` + `.status--on-track` / `.status--at-risk` / `.status--blocked` / `.status--completed` / `.status--unknown` | `<span>` | Text always shows the status word, so meaning doesn't rely on color alone |
| `.priority-badge` + `.priority--high` / `.priority--medium` / `.priority--low` / `.priority--unknown` | `<span>` | Text reads "Priority: High" |
| `data-status`, `data-priority` | on `.project-card` | Slugged values, available as an alternative styling hook |
| `.dashboard-message` + `.dashboard-message--error` / `.dashboard-message--empty` / `.dashboard-message--loading` | `<p role="status">` or `role="alert"` for errors | Loading, empty and error states |

**Slug rule (Coder implements it, Designer relies on it):** lowercase the value, trim it, and replace runs of spaces with `-`. "On track" becomes `on-track`. Any value outside the allowed list becomes `unknown`.

---

## Ordered implementation steps

### Step 0: Confirm the contract (Orchestrator, no files)

- The Orchestrator gives the shared contract above to both Coder and Designer, word for word.
- **Output:** both agents acknowledge the class names and schema.

### Step 1A: Data file (Coder) — `app/project-data.json`

- Write valid JSON with a top-level `"projects"` array of 4–6 realistic Project Pulse projects (e.g. "Docs Refresh", "CLI Onboarding", "Accessibility Audit", "Release Automation", "Community Triage").
- Every object has `name`, `owner`, `status`, `recentActivity` and `priority`. Optionally add `summary` and `lastUpdated`.
- No comments and no trailing commas.

### Step 1B: Launch configuration (Coder) — `.vscode/launch.json`

- Strict JSON with no comments. Suggested shape:
  - `"version": "0.2.0"`
  - One configuration:
    - `"name": "Run Project Pulse Dashboard"`
    - `"type": "node-terminal"`
    - `"request": "launch"`
    - `"command": "python3 -m http.server 5500"`
    - `"cwd": "${workspaceFolder}/app"`
    - `"serverReadyAction"` with:
      - `"pattern": "Serving HTTP on .* port ([0-9]+)"`
      - `"uriFormat": "http://localhost:%s/index.html"`
      - `"action": "openExternally"`
- Must open `index.html`, not the directory listing.
- Must not touch `.vscode/tasks.json`.

### Step 1C: Page and rendering logic (Coder) — `app/index.html`

- Use semantic HTML5:
  - `<!DOCTYPE html>`, `<html lang="en">`, `<meta charset>`, and `<meta name="viewport" content="width=device-width, initial-scale=1">`.
  - `<title>Project Pulse</title>` and `<h1>Project Pulse</h1>`.
  - `<link rel="stylesheet" href="styles.css">`.
- Follow the markup contract: `main.dashboard` → header → optional status summary → `.project-grid` → one `article.project-card` per project.
- Use an inline `<script>` (no external JS file):
  - `fetch("project-data.json")`. Check `response.ok`, parse the JSON, and check that `data.projects` is an array.
  - Render each project with `document.createElement` and `textContent`. Don't use `innerHTML` with data values, so there's no injection risk.
  - Read the fields `project.name`, `project.owner`, `project.status`, `project.recentActivity` and `project.priority` explicitly, so the keyphrases appear literally in the file.
  - Apply the slug rule to add the status and priority modifier classes and the `data-*` attributes.
  - Show the loading message first, then replace it with cards, the empty state or the error state (see Edge cases).
  - If a field is missing, show "Not provided" and don't let the page crash.
- Add an `aria-live="polite"` region for status messages.

### Step 1D: Visual design (Designer) — `app/styles.css`

- Design tokens in `:root` CSS custom properties: colors, spacing scale, radius, shadow, and a font stack using system UI fonts.
- `.dashboard`: a centered max-width container, comfortable padding, and a page background that sets the cards apart.
- `.dashboard-header`: clear typographic hierarchy, with a prominent h1 and a muted subtitle.
- `.project-grid`: `display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: …`. Reset list styles.
- `.project-card`: surface color, `border-radius` (e.g. 12px), `box-shadow` (layered and subtle), padding, and a flex column layout. An optional left accent border tied to priority. A hover/`:focus-within` lift effect that respects `prefers-reduced-motion`.
- `.status-badge` and its `.status--*` variants: pill shape, text on tinted background with WCAG AA contrast (≥ 4.5:1), plus an icon or dot that isn't the only signal.
- `.priority-badge` and its `.priority--*` variants: visually different from the status badges (e.g. outlined vs. filled), with High looking the most urgent.
- `.dashboard-message` and its `--error` / `--empty` / `--loading` variants: readable, centered, and an error color with sufficient contrast.
- Visible `:focus-visible` outlines. Text is at least 16px and line-height at least 1.5.
- Responsive breakpoints: one column below ~600px, two to three columns on tablet and desktop. Nothing scrolls horizontally at 320px wide.
- Optional: a `prefers-color-scheme: dark` variant, only if contrast stays at AA.
- **Report:** design decisions, tradeoffs, and recommendations for `app/index.html` (see Step 2).

### Step 2: Accessibility and markup review (Designer reviews, Coder applies) — `app/index.html`

- After Steps 1A–1D are done, Designer reviews Coder's `app/index.html` against the class contract and accessibility needs: landmarks, heading order, badge text, live region and focus order.
- Designer returns a written list of requested changes. **Designer does not edit `app/index.html`.**
- Coder applies the changes to `app/index.html` only.
- If a class name has to change, the Orchestrator sends a matching follow-up to Designer for `app/styles.css`, so the two files stay in sync.

### Step 3: Integration validation (Orchestrator directs, Coder runs the commands)

- Run every check in the Validation expectations section below, then report the results to the learner. Don't stage, commit or push.

---

## Designer responsibilities

- **Owns:** `app/styles.css` (create and edit).
- **Reviews only (no edits):** `app/index.html`. Gives accessibility and markup recommendations in Step 2.
- Produces a polished dashboard, not a plain page:
  - project cards with `border-radius` and `box-shadow`
  - status badges
  - clear priority treatment
  - readable spacing and type
  - a responsive grid
- Must include the exact selectors `.dashboard` and `.project-card`, plus every contract hook above.
- Ensures WCAG AA contrast and visible focus states, respects `prefers-reduced-motion`, and never conveys status or priority by color alone.
- Reports design decisions, tradeoffs and validation recommendations.
- Does not stage, commit or push.

## Coder responsibilities

- **Owns:** `app/index.html`, `app/project-data.json` and `.vscode/launch.json` (create and edit).
- Implements the fetch-and-render logic inline in `app/index.html`. It references `styles.css` and `project-data.json` and renders `.project-card` elements showing `status`, `recentActivity` and `priority`.
- Writes strict, valid JSON for both JSON files. `launch.json` uses `cwd` `${workspaceFolder}/app`, runs `python3 -m http.server 5500`, and its `serverReadyAction` opens `http://localhost:%s/index.html`.
- Handles the loading, empty, error and missing-field states clearly.
- Applies Designer's Step 2 recommendations to `app/index.html`.
- Runs the validation commands and reports what changed, what was validated, and any remaining risk.
- Does not edit `app/styles.css` or `.vscode/tasks.json`. Does not stage, commit or push.

---

## Dependencies

| Dependency | From → To | Type |
| --- | --- | --- |
| Shared data schema (field names, allowed status and priority values) | Contract → `app/project-data.json`, `app/index.html`, `app/styles.css` | Contract. All three files follow it, so no file has to wait for another |
| Class-name contract (`.dashboard`, `.project-card`, `.status--*`, `.priority--*`, `.dashboard-message--*`) | Contract → `app/index.html` (Coder) and `app/styles.css` (Designer) | Contract. Lets them work in parallel |
| Slug rule for status and priority modifiers | Coder's script in `app/index.html` → Designer's selectors in `app/styles.css` | Contract |
| `app/index.html` exists before the Step 2 review | Step 1C → Step 2 | Hard, sequential |
| `app/index.html` fetches `project-data.json` from the same folder | `app/project-data.json` ↔ `app/index.html` | Runtime only. Both are checked together in Step 3 |
| `launch.json` serves `app/` and opens `index.html` | `.vscode/launch.json` → `app/index.html` exists | Runtime only. The file can be written before `index.html` exists |
| Integration validation | All steps → Step 3 | Hard, sequential |

## Parallel work decisions

**Run in parallel (Phase 1: Steps 1A, 1B, 1C, 1D)**

- Designer works only in `app/styles.css`. Coder works only in `app/index.html`, `app/project-data.json` and `.vscode/launch.json`.
- The file scopes don't overlap, and the shared contract replaces any data dependency between them. Neither agent needs the other's output to start.
- Coder's three files are one agent's scope, so Coder can do them in any order. Suggested order: 1A → 1C → 1B, so the data exists when rendering is written.

**Run sequentially**

- **Phase 2 (Step 2) follows Phase 1.** Designer's review needs Coder's finished `app/index.html`. Coder alone applies the edits, so two agents never edit the same file.
- **Any change to the contract is handled one agent at a time.** If Step 2 renames a class, Coder updates `app/index.html` first, then Designer updates `app/styles.css`. Each runs as its own phase.
- **Phase 3 (Step 3) comes last.** Validation needs all four files in their final state.

| Phase | Agents | Files | Mode |
| --- | --- | --- | --- |
| 0 | Orchestrator | none (contract handoff) | Sequential |
| 1 | Coder ∥ Designer | Coder: `app/index.html`, `app/project-data.json`, `.vscode/launch.json` · Designer: `app/styles.css` | **Parallel** |
| 2 | Designer (review), then Coder (apply) | `app/index.html` (Coder edits only), `app/styles.css` only if a contract change is needed | Sequential |
| 3 | Orchestrator, Coder runs checks | all four files, read-only | Sequential |

---

## Edge cases to handle

1. **Opening via `file://` breaks `fetch`.** Browsers block `fetch("project-data.json")` from `file://`.
   - Catch the error and show `.dashboard-message--error` with `role="alert"`. The message should tell the user to run **Run Project Pulse Dashboard** (or `python3 -m http.server 5500` in `app/`) and open `http://localhost:5500/index.html`.
   - Optional: check `location.protocol === "file:"` and show that hint straight away.
2. **HTTP errors** (404 or a non-OK response): check `response.ok` and include the status code in the error message.
3. **Malformed JSON:** catch the parse failure and show the error state. Don't leave a blank page.
4. **Missing `projects` key, or `projects` that isn't an array:** treat it as an error and say the data shape is wrong.
5. **Empty `projects` array:** show `.dashboard-message--empty`, e.g. "No projects to show yet." Hide or zero the summary counts.
6. **A project with missing or empty fields:** show "Not provided" for that field and still render the card.
7. **Unknown status or priority values:** fall back to the `.status--unknown` / `.priority--unknown` neutral styling and still show the raw text.
8. **Long names or activity text:** cards wrap the text with `overflow-wrap: anywhere` and keep the same height per grid row. No horizontal overflow.
9. **HTML or script in the data:** render with `textContent` only.
10. **Port 5500 already in use:** `http.server` will fail and `serverReadyAction` won't fire. Note this in the Coder's report, with the fix: stop the other server or change the port in both `command` and the docs.
11. **`serverReadyAction` doesn't match:** the pattern must match Python's `Serving HTTP on 0.0.0.0 port 5500 (...)` line. The `node-terminal` type runs in a real terminal, so output isn't buffered.
12. **Directory listing instead of the dashboard:** prevented by `cwd` set to `${workspaceFolder}/app` and a `uriFormat` ending in `/index.html`.
13. **Codespaces port forwarding:** `openExternally` on `localhost` is forwarded automatically in Codespaces. If the browser doesn't open, the learner can open port 5500 from the Ports panel.
14. **Reduced motion and high zoom:** hover transitions sit inside `@media (prefers-reduced-motion: no-preference)`, and the layout survives 200% zoom.

---

## Validation expectations

### Static checks (these mirror `.github/workflows/3-step.yml`)

- `python3 -m json.tool app/project-data.json` exits 0.
- `python3 -m json.tool .vscode/launch.json` exits 0, which also proves there are no comments or trailing commas.
- `app/index.html` contains (case-insensitive): `Project Pulse`, `styles.css`, `project-data.json`, `project-card`, `status`, `recentActivity`, `priority`.
- `app/styles.css` contains: `.dashboard`, `.project-card`, `border-radius`, `box-shadow`.
- `app/project-data.json` contains: `projects`, `name`, `owner`, `status`, `recentActivity`, `priority`. Every project object has all five required fields.
- `.vscode/launch.json` contains `Run Project Pulse Dashboard`, `index.html`, `${workspaceFolder}/app`, `python3 -m http.server 5500` and `http://localhost:%s/index.html`.
- `.vscode/tasks.json` is unchanged.

### Runtime checks

- From `app/`, run `python3 -m http.server 5500`, then `curl -s http://localhost:5500/index.html` (it returns the page) and `curl -s http://localhost:5500/project-data.json` (it returns the JSON). Stop the server afterwards.
- In VS Code, go to Run and Debug → **Run Project Pulse Dashboard**. The browser opens `/index.html` showing the Project Pulse dashboard, not a directory listing.
- One visible `.project-card` per project. Each shows the name, owner, status badge, recent activity and priority badge.
- Temporarily set `"projects": []` to see the empty state, then rename the data file temporarily to see the error state. **Restore both afterwards.**
- Open `index.html` via `file://` and confirm the helpful error message appears.

### Accessibility and responsiveness checks

- One `<h1>`, an `<h2>` per card, a `<main>` landmark and `lang="en"`.
- Status and priority are readable as text, not color only. Badge and text contrast is ≥ 4.5:1.
- Keyboard focus is visible. The live region announces loading, empty and error states.
- At 320px, 768px and 1280px widths: no horizontal scroll, and the grid goes from 1 to 2–3 columns.
- Optional: run Lighthouse or axe and aim for an accessibility score of 90 or more.

### Reporting

- Coder and Designer each report the files they touched, the checks they ran and any remaining risk.
- The Orchestrator confirms the combined result and reminds the learner that git is theirs to run.

---

## Open questions

1. **Status vocabulary:** are `On track / At risk / Blocked / Completed` the right labels for Mona's team? Should "active" be a separate field, or is it implied by any status other than Completed?
2. **Priority vs. risk:** should `priority` (High/Medium/Low) also stand for risk, or should there be a separate `risk` field? This plan uses `priority` only, to match the brief and the grading checks.
3. **Optional fields:** should `summary` and `lastUpdated` be included? They help the "contributor-friendly summary" goal, but they aren't graded.
4. **Status summary strip:** is the count-per-status header (`.dashboard-summary`) wanted, or is it extra scope?
5. **Dark mode:** should Designer ship a `prefers-color-scheme: dark` theme, or only light?
6. **Port and buffering:** port 5500 is fixed by the step prompt. If a learner's environment buffers output so `serverReadyAction` never fires, is `python3 -u -m http.server 5500` acceptable? It changes the exact command text from the prompt.
7. **Launch type:** this plan uses `node-terminal` because the Python extension isn't installed in the devcontainer. Is a different launch type preferred?
