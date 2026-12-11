# Architecture Notes

## Overview
`drawio-agent-canvas` is a static single-page application (SPA) designed for GitHub Pages. It pairs an embedded draw.io editor (`https://embed.diagrams.net/?embed=1&proto=json`) with saved version checkpoints, cached undo history, and a custom chat panel that can inspect working diagram XML, strip hidden `<mxGraphModel>` payloads from visible replies, and apply diagram updates. Diagrams remain external user artifacts outside the repository rather than committed repository files.

## Key Design Decisions
- **Static Hosting + Client-Side State:** Because GitHub Pages serves static files without server-side secrets, no static API keys or credentials are stored in the repository or frontend bundle.
- **User Artifacts Outside the Repo:** The canvas initializes from a blank diagram in `index.html`, and diagram files or edits remain outside the repository as user artifacts.
- **Active Page-State Credentials & User-Scoped Models:** API keys are held in active in-memory page state during the current session (never persisted across reloads so stale or unusable credential states are never shown after a refresh) and used to query `GET /api/v1/models/user` so the model selector presents only models accessible to that key.
- **Iframe Origin Isolation:** Incoming `window.postMessage` events are filtered to `https://embed.diagrams.net`, and outbound `load` actions target `https://embed.diagrams.net` explicitly.
- **Saved Checkpoints, Cached Undo & Pre/Post Agent Boundaries:** Routine canvas edits accumulate in an in-memory undo cache while explicit checkpoints are recorded on initial load, manual save actions, and on both sides (`Before Agent` and `Agent`) of an applied diagram update. A dropdown reflects the actively loaded saved version.
- **Custom Chat UI, Ephemeral Progress Banner & Safe Markdown Rendering:** The chat interface is implemented directly in `index.html` with role and timestamp metadata, `Enter`-to-send (`Shift+Enter` for newlines), an out-of-band ephemeral status banner (`#ephemeralStatus`) for in-flight and transient notices without polluting message history, `<mxGraphModel>` XML extraction so diagram XML updates the canvas without showing raw XML in chat, and a safe Markdown renderer (`renderMarkdownHtml`) that escapes HTML before formatting fenced code blocks, lists, inline code, bold, and italics in assistant replies.
