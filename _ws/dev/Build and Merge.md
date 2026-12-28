---
Type: info
Date Created: 2026-12-28
Last Updated: 2026-12-28
---
# Build and Merge

## Build and check the extension

Node 24, as upstream's `CONTRIBUTING.md` recommends. Run inside `extension/`:

```bash
npm ci
npm run typecheck
npm test
npm run build
```

Baseline on unchanged 0.1.4 (`8270288`), Windows, 2026-12-28:

- **Typecheck and build pass,** and the build leaves `git status` clean. The build takes about 30 s.
- **Tests: 518 of 519 pass,** in about 22 s. One fails every time: `popup.test.ts`, "uses source cue intervals and keeps progress visible during original-subtitle diarization". It expects no `original_transcript` in the request, and the code sends one. We haven't worked out which of the two is wrong. A second failure is ours.
- **`npm audit`: 8 warnings,** 5 of them in packages the extension itself uses. The critical one is vite's development server, which these commands don't start. Nothing changed for them.

- The build goes to `extension/dist_chromium/`, which git ignores. To try it, open `chrome://extensions` or `edge://extensions`, turn on Developer mode, choose Load unpacked and pick that folder.
- The Python tests need the environment that `setup/start_engine.bat` creates, so they wait for fg's OK to run it.
- Never run `uninstall.bat` or `setup/uninstall.ps1` here. They delete the project folder.

## Merge an upstream release

```bash
git fetch upstream --tags
git switch main && git merge --ff-only upstream/main && git push origin main
git switch fg-main && git merge main
```

1. If `--ff-only` fails, upstream rewrote its history. Stop and find out what changed before going on.
2. Resolve conflicts by hand. If `package-lock.json` conflicts, take upstream's and run `npm install`.
3. Run the whole check above.
4. If `setup/` changed, the installed engine needs Setup run again. Ask fg first.
5. Read the outgoing diff, then push `fg-main`.

## Take a fix from the official clipper

The two repos share no history, so git needs to be told the starting point. It's **`6d56d61`** until we take in a whole official release. Record the new one in Decisions when we do.

Get the official releases, kept apart from upstream's own tags:

```bash
git fetch official 'refs/tags/*:refs/official-tags/*'
```

See what a whole release would conflict with, without touching any file:

```bash
git merge-tree --write-tree --name-only --merge-base='6d56d61^{tree}' 'fg-main:extension' 'refs/official-tags/1.8.6^{tree}'
```

Take one fix. Tried in a dry run on both missing fixes: the command works, and each leaves conflicts to resolve by hand (`652c7c5` in `content.ts`; `e5c6a3e` in `settings.ts` and `interpreter-settings.ts`).

```bash
git show <commit> -- src | git apply -3 --directory=extension
```

If the fix should go upstream, do this on a branch cut from `main`.

## Send a pull request

1. Cut the branch from `main`, never from `fg-main`: `git switch -c <name> main`.
2. One focused change, with a regression test for a bug. Update the English and Chinese docs together if users will notice it.
3. Run the whole check, then `git diff main --stat`. If `_ws/`, `+Intro.md`, `CLAUDE.md` or `.gitattributes` shows up, the branch was cut wrong.
4. **fg approves it before it's opened.**
