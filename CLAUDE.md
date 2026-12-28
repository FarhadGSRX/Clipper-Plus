# Clipper Plus: Claude Context

fg's public fork of KkkrisHan/Clipper-Plus, a browser clipper for Obsidian. `extension/` is the Chrome and Edge extension (TypeScript, webpack, vitest), built on the official obsidian-clipper. `setup/` is the Windows engine that transcribes video (Python). The branch model is in `+Intro.md`, and the fork rules are in `Code/CLAUDE.md` § Conventions.

Build and test the extension, inside `extension/`: `npm ci`, then `npm run typecheck`, `npm test`, `npm run build`. Upstream's own guide is `CONTRIBUTING.md`.

## Local Rules

- **Never run `uninstall.bat` or `setup/uninstall.ps1` in this clone.** They delete the whole project folder, `_ws/` included. Test them only on a copy, in a throwaway Windows environment.
- **Ask fg before running `setup/start_engine.bat`.** It installs programs, downloads models of several GB and registers the engine with Windows and the browser.
- **A pull request goes out in fg's name,** so he approves each one before it's opened. Upstream wants one focused change, a regression test with a bug fix, and the English and Chinese docs updated together.
- **The repo is public,** `_ws/` included. Read the outgoing diff before every push.

## F-Co

- Slug: obs-clipper
- Channel: ws-obs-clipper
- Lead: evo/obs-clipper-lead

## Where to find things

- **How the code is laid out:** `_ws/dev/Architecture.md`
- **Building, merging, taking official fixes, pull requests:** `_ws/dev/Build and Merge.md`
- **How it differs from the official clipper:** `_ws/notes/2026-12-28 Compared with the Official Clipper.md`
- **Decisions:** `_ws/Decisions.md` · **Tasks:** `_ws/worklist/tasks.md`
