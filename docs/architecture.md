# Architecture Notes

## Overview
`drawio-agent-canvas` is a static single-page application (SPA) designed for GitHub Pages. It pairs an embedded draw.io editor (`https://embed.diagrams.net/?embed=1&proto=json`) with session version snapshots, one-click undo, and an interactive chat panel that can read the current diagram XML and apply `<mxGraphModel>` updates. Diagrams are treated as user artifacts outside the repository rather than committed repo assets.

## Key Design Decisions
- **Static Hosting + Client-Side State:** Because GitHub Pages serves static files without server-side secrets, no static API keys or credentials are stored in the repository or frontend bundle.
- **User Artifacts Outside the Repo:** Diagram XML files stay with the user or in external/session state rather than being committed into the repository.
- **Session-Scoped Credentials:** Users connect their own session key (`sessionStorage`) via the **Connect Agent / Key** action and can clear it immediately via **Disconnect**.
- **Iframe Origin Isolation:** Incoming `window.postMessage` events are filtered to `https://embed.diagrams.net`, and outbound `load` actions target `https://embed.diagrams.net` explicitly.
- **Session Version History & Undo:** Snapshots are captured on initial load, manual edits (`autosave`/`save`), and agent updates, allowing quick switching between versions or stepping back with **Undo**.
