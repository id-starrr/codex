# CLAUDE.md

## Project Overview

**AI伴侣能力地图 · 攻略索引** (AI Companion Capability Map / Guide Index) — a self-contained, single-file HTML application for organizing guides and resources related to building an AI companion system. Written in Chinese (Simplified). No server, no build step, no dependencies — opens directly in any modern browser.

The app lets users manage "capability nodes" (能力节点) organized into architectural layers and attach "guides" (攻略) with metadata, file attachments, and search/filter capabilities. Data persists in the browser via localStorage and IndexedDB, and can be exported as JSON or as a standalone HTML file with embedded data.

## Repository Structure

```
codex.html    ← The entire application (single file, ~8 MB)
CLAUDE.md     ← This file
```

There are no subdirectories, no package.json, no configuration files. The large file size comes from base64-encoded file attachments embedded directly in the HTML (line 546).

## File Layout Within codex.html

| Lines       | Content                                                                 |
|-------------|-------------------------------------------------------------------------|
| 1–5         | DOCTYPE, `<html>`, `<head>`, meta tags, `<title>`                      |
| 6–542       | `<style>` block — all CSS (custom properties, layout, responsive)       |
| 544–545     | `</head>`, `<body>`                                                     |
| 546         | Embedded data: `window.__AI_COMPANION_EMBEDDED_DATA__` (~6 MB base64)   |
| 548–1349    | HTML body: header, toolbar, sidebar, workspace, `<dialog>` modals, toast|
| 1352–1972   | `<script>` block — all application JavaScript                          |

## Technology

- **Language**: Vanilla HTML + CSS + JavaScript (no TypeScript, no framework)
- **UI**: Two-column master-detail layout using CSS Grid; native `<dialog>` elements for modals
- **Styling**: CSS custom properties for theming; warm cream/teal palette; single `@media (max-width: 940px)` breakpoint for responsive
- **Rendering**: Imperative `innerHTML`-based rendering — `render()` is the central re-render function called on every state change
- **No external dependencies**: zero npm packages, zero CDN scripts, zero libraries

## Data Model

Two entity arrays in a global `state` object:

**Node** (`state.nodes[]`):
- `id`, `name`, `module` (one of 9 layer categories), `canConnect` (integration description), `notes`

**Guide** (`state.guides[]`):
- `id`, `nodeId` (foreign key → node), `title`, `type`, `url`, `keywords`, `status`, `notes`, `attachments[]`

**Attachment** (nested in guide):
- `id`, `name`, `type`, `size`, `dataUrl` (base64-encoded file content, max 5 MB per file)

### Nine Module Layers (modules)

入口层 (Entry), 感知层 (Perception), 记忆层 (Memory), 行动层 (Action), 陪伴层 (Companionship), 身体化层 (Embodiment), 云端层 (Cloud), 治理层 (Governance), 社交层 (Social)

## State Management & Persistence

1. **In-memory**: Global mutable `state` variable; all mutations are in-place followed by `render()`
2. **localStorage**: Key `"ai_companion_guide_map_v2_large"` — primary persistence for smaller datasets
3. **IndexedDB**: Database `"ai_companion_guide_map_db"`, store `"state"`, key `"latest_v2_large"` — fallback for datasets that exceed localStorage quota
4. **Embedded data**: `window.__AI_COMPANION_EMBEDDED_DATA__` — baked into the HTML on standalone export, used as initial state on load
5. **Save debounce**: 180ms timer writes to both localStorage and IndexedDB

Load priority: embedded data → localStorage → IndexedDB → demo data.

## Key Functions Reference

| Function                 | Line  | Purpose                                              |
|--------------------------|-------|------------------------------------------------------|
| `uid()`                  | 1409  | Generate unique IDs (`id_` + random + timestamp)     |
| `loadState()`            | 1417  | Load state from embedded data, localStorage, or demo |
| `initStoredState()`      | 1480  | Async init: prefer IndexedDB data if available       |
| `saveState()`            | 1490  | Debounced save to localStorage + IndexedDB           |
| `render()`               | 1512  | Main render: filter nodes, render lists, re-draw UI  |
| `renderSelected()`       | 1554  | Render selected node detail panel                    |
| `renderGuides()`         | 1587  | Render guide cards for the selected node             |
| `openNodeModal()`        | 1623  | Open create/edit modal for a node                    |
| `saveNode()`             | 1635  | Create or update a node                              |
| `deleteNode()`           | 1658  | Delete a node and its associated guides              |
| `handleGuideFiles()`     | 1672  | Handle file attachment input (FileReader → base64)   |
| `openGuideModal()`       | 1763  | Open create/edit modal for a guide                   |
| `saveGuide()`            | 1782  | Create or update a guide                             |
| `copyGuideToNodes()`     | 1838  | Copy a guide to multiple other nodes                 |
| `deleteGuide()`          | 1880  | Delete a guide                                       |
| `exportJSON()`           | 1894  | Export state as downloadable JSON file                |
| `exportStandaloneHTML()` | 1904  | Export full app + data as standalone HTML             |
| `importJSON()`           | 1921  | Import state from a JSON file                        |
| `resetDemo()`            | 1942  | Reset state to built-in demo data                    |
| `escapeHtml()`           | 1957  | XSS prevention: escape HTML entities                 |
| `escapeAttr()`           | 1966  | XSS prevention: escape for attribute contexts        |

## Development Workflow

There is no build system, linter, test suite, or CI/CD pipeline.

- **Run**: Open `codex.html` directly in a browser (double-click or `file://` URL)
- **Edit**: Modify `codex.html` in any text editor
- **Test**: Manual testing in the browser — no automated tests exist
- **Deploy**: The file is self-contained; share it directly or host it on any static file server

## Conventions for AI Assistants

- **Single-file architecture**: All changes go into `codex.html`. Do not split the file into separate CSS/JS files without explicit user request.
- **No frameworks**: The app is intentionally dependency-free. Do not introduce React, Vue, or any framework.
- **Chinese UI**: All user-facing text is in Simplified Chinese. Maintain this convention for new UI strings.
- **XSS safety**: Always use `escapeHtml()` / `escapeAttr()` when interpolating user data into HTML strings.
- **innerHTML rendering**: The app uses string-template rendering via `innerHTML`. New UI should follow this pattern.
- **State mutations**: Mutate `state` in place, then call `render()`. The save is handled automatically by the debounced `saveState()` inside `render()`.
- **ID generation**: Use `uid()` for new entity IDs.
- **File size awareness**: Line 546 contains ~6 MB of base64 data. Avoid reading/modifying that line unless specifically working on embedded data.
- **CSS custom properties**: Use the existing `:root` variables (`--bg`, `--panel`, `--accent`, etc.) for styling. Do not hardcode colors.
- **Responsive**: The app collapses to single-column at 940px. Maintain responsive behavior for new UI elements.
- **Max attachment size**: 5 MB per file (`MAX_ATTACHMENT_BYTES`).

## Git Info

- **Remote**: `origin` → `https://github.com/id-starrr/codex`
- **Default branch**: `main`
- **No `.gitignore`** — consider adding one if build artifacts or editor files appear
- **No git hooks** configured
