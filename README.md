# drawio-agent-canvas

A static single-page application (SPA) for collaborative architecture diagramming with an embedded **draw.io** canvas (`embed.diagrams.net`), session version snapshots, **Undo**, and an LLM chat panel (`openrouter/free`). Diagrams remain user artifacts outside the repository and are not committed here.

## Features
- **Embedded draw.io Canvas:** Integrates `https://embed.diagrams.net/?embed=1&proto=json` over `window.postMessage` with origin verification.
- **Session Version History & Undo:** Tracks diagram snapshots during the active session so you can step backward with **Undo** or jump to any prior snapshot.
- **User-Connected Session Auth:** Keeps the SPA static and secret-free; users supply a session OpenRouter key stored in `sessionStorage` for the current browser tab and can clear it at any time.
- **Artifact Separation:** Starts from an inline blank/starter canvas in `index.html` and leaves user diagram files outside the repository.

## Repository Structure
- `index.html` — Self-contained SPA with embedded draw.io frame, version list, Undo control, and chat client.
- `docs/architecture.md` — Notes on message synchronization, session storage tradeoffs, and browser security boundaries.

## Acknowledgements & AI Collaboration
This portfolio project was co-designed and prototyped with **Gemini** (covering the SPA wrapper, session version/undo state model, `postMessage` synchronization flow, and security/architecture documentation), shaped by solution-architecture and functional requirements.
