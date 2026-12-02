# Design rules
This folder is a Zeros Design directory: meta/design.toml registers it and meta/canvas.json holds its pages and frames. Commit it with the code it belongs to; do not gitignore it. Create, rename or remove it with Zeros Settings or Design lifecycle tools.
Write this project's design rules here: its design system, which tokens and classes to use, layouts, tone and anything people and agents should follow. How the Zeros Design tab works is explained by the zeros-design skill.

## This folder
Orbit is a teaching demo. Each page shows one part of the Design tab, and the note beside each frame says what it shows, what to try and what an edit writes. Keep it that way when you change it.
- Page 10 (Lint showcase) breaks the authoring contract on purpose. Its warnings are expected; leave them unless the user asks you to fix one. Page 11 (Fixed issues) keeps edge cases that once tripped Zeros; leave them as they are.
- Reuse tokens.css, ui.css and pages.css. A page frame defines no classes of its own: put a page's classes in pages.css. A main component with options lives in its page folder with <template data-zd-options>, and meta/canvas.json registers it with "component". Slot components live in components/.
- The repository's README.md and docs/guide.md describe every frame. When you change what a frame shows, update its note and both files.
- tools/audit.sh, described in README.md, runs lint, screenshots and the audits the app does not show.
