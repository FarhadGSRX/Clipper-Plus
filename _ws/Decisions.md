---
Type: data
Date Created: 2026-12-28
Last Updated: 2026-12-28
---
# Decisions — Clipper Plus

> Append-only, reverse-chron. Each entry: date · decision · rationale · alternatives rejected.

## 2026-12-28 · Video screenshots are written straight into the vault folder

**Decision.** fg gives the extension write access to his vault folder once. When a note is saved, the extension adds each screenshot to `_img/` beside it, under a unique name. It only ever adds new image files. A click puts the image under the transcript line being spoken, and Shift+click puts it at the cursor. fg agreed to both.

**Rationale.** The `obsidian://` link that creates a note can't carry files, and this way needs no plugin or engine. The comparison is in [[Code/Clipper-Plus/_ws/notes/2026-12-28 Video Screenshots|Video Screenshots]].

**Alternatives rejected.** The Downloads folder, the Windows engine, an Obsidian plugin that accepts files, and images inside the note's text.

**Consequences.** It depends on Chrome remembering the folder permission for an extension, which isn't tested yet. If it doesn't, look at this again.

## 2026-12-28 · The official starting point is `6d56d61`

**Decision.** Comparisons and merges with the official clipper use its commit `6d56d61` (2026-09-22) as the shared starting point.

**Rationale.** Upstream's `VIDEOMIND_UPSTREAM.md` names it, and the files agree: the first Clipper Plus commit has 208 of its 284 files identical to it, more than to any release tried. The numbers are in [[Code/Clipper-Plus/_ws/notes/2026-12-28 Compared with the Official Clipper|Compared with the Official Clipper]].

**Alternatives rejected.** The 1.7.1 release (168 files): the commit is 14 commits after it. 1.8.0 to 1.8.2: they tie with `6d56d61` on today's files, but not on the first commit's.

**Consequences.** When a whole official release is merged, its commit becomes the new starting point. Record it here.

## 2026-12-28 · This is a fork of Clipper Plus, not of the official clipper

**Decision.** fg asked for a fork of KkkrisHan/Clipper-Plus. The official clipper is a remote for comparing only (`official`, push disabled).

**Rationale.** fg wants to build on Clipper Plus and send pull requests to it. The two repos share no history, so a pull request from here can't go to the official clipper.

**Consequences.** A feature that belongs in the official clipper needs a separate fork. Say so before building it.
