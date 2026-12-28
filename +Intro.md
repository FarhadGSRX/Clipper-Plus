---
Type: Code-Project
Workspace: Node
Upstream: https://github.com/KkkrisHan/Clipper-Plus.git
Date Created: 2026-12-28 02:10
Last Updated: 2026-12-28 02:10
Tags: [code, fork, browser-extension, obsidian, typescript, python]
Status: 🚧
---
# Clipper Plus

> fg's fork of [KkkrisHan/Clipper-Plus](https://github.com/KkkrisHan/Clipper-Plus) (MIT), a Chrome and Edge extension that saves web pages to Obsidian and turns video speech into Markdown with a local Windows engine. The fork is `FarhadGSRX/Clipper-Plus`, and it is public.

Clipper Plus is built on the official [obsidianmd/obsidian-clipper](https://github.com/obsidianmd/obsidian-clipper), whose code was copied into `extension/`. The two repos share no git history, so a pull request from this fork can go to Clipper Plus only. A change meant for the official clipper needs a separate fork of that repo.

## Branch model

| Branch | What it is | Rule |
|---|---|---|
| `main` | A mirror of `upstream/main` | Fast-forward only. Never commit here |
| `fg-main` | fg's version, and the GitHub default branch | Upstream is merged into it. Never rebased or force-pushed. Our commits go here |
| A pull request branch | One change for upstream | Cut from `main`, never from `fg-main` |

`_ws/`, `+Intro.md`, `CLAUDE.md` and `.gitattributes` are committed on `fg-main` only, so they can't reach a pull request.

| Remote | Repo | Push |
|---|---|---|
| `origin` | `FarhadGSRX/Clipper-Plus` | Yes |
| `upstream` | `KkkrisHan/Clipper-Plus` | Disabled |
| `official` | `obsidianmd/obsidian-clipper`, for comparing only | Disabled |
