# New Repository Build Prompt

This repository contains the required rebuild documentation, optional mockups, and demo fixture. Do not inspect or recreate presentation assets from an earlier repository, including a README banner, existing application screenshots, or existing application artwork.

Application artwork under `webapp/images/` is intentionally not supplied; recreate the required original assets from the requirements and art direction in `DESIGN.md`. The specifications are the source of truth; this prompt is only a convenience for starting implementation.

The `docs/screenshots/` directory is intentionally empty apart from `.gitkeep`. Populate it with screenshots only after the application build is complete.

```text
Build the Quiz Studio application in this repository.

First read AGENTS.md, README.md, and all project specifications in docs/. Treat each document as authoritative for its assigned concern; follow its conflict rules and report unresolved gaps instead of guessing. Inspect the repository and actual OData metadata before implementing.

Follow the mockup rules in AGENTS.md.

Implement only documented behavior supported by the specified backend, except for explicitly documented demo-mode behavior. Follow the documented architecture, design, text, and setup guidance; reuse available files and dependencies. Add focused tests and run the applicable checks and build documented in README.md.

Keep changes limited to the application. Do not duplicate or rewrite the specifications. In your completion report, summarize changes, validation results, and any remaining gaps or setup required.
```
