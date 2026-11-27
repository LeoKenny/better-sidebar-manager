# Better Sidebar Manager

A [Herdr app](https://herdr.dev) sidebar that combines
[Better Sidebar](https://github.com/munza/herdr-mods/tree/main/better-sidebar)'s spaces
list with an agent manager for Claude Code sessions that aren't running.

It is Better Sidebar's `lists` block (Spaces and Agents tabs), changed so that:

- **Spaces** shows each space as Better Sidebar does (branch, pull request, worktrees
  nested, its tabs and agents beneath it), and then that space's Claude sessions that
  aren't running:
  - **interrupted** sessions (cut off by a crash, a reboot or a closed window) as rows
    you can click to resume;
  - a **Closed** row, folded, with the sessions that ended there.

  Sessions whose space isn't open any more, or that never had one, go to an
  **Offline** group at the bottom (Interrupted, Closed, and Remote for sessions on
  claude.ai).
- **Agents** is the agent manager: agents by priority or grouped by space, pins,
  sub-agents under their parent, and the same sessions. Grouped by space, it places
  them the same way as Spaces; by priority, they all go to Offline.

Hovering a session gives **Hide** (from both tabs) and **Delete** (click twice: removes
the transcript and everything Claude Code keeps for it). A running Claude agent shows, in
either tab, **Close** (click twice: stops it and closes its terminal, keeping the session under its
space's Closed row) and **Delete** (the same, and deletes the session).

## How sessions find their space

A Claude Code hook (`offline.py track`) writes a record when a session starts in a Herdr
terminal: the terminal, folder and Herdr space. When the session ends cleanly, the
record moves to `closed/`, so the session keeps its space. A record still open while its
session isn't running means the session was cut off. Records are in
`~/.local/state/claude-restore/` (`sessions/` and `closed/`), and a closed record lasts
as long as its transcript (Claude Code deletes old ones itself).

Sessions from before the hook, or started outside Herdr, have no space and are listed
under Offline. Nothing is guessed from folders.

When the window opens, sessions that were cut off are resumed in their terminals
(`claude --resume`) if the terminal is back as an idle shell.

The list is read on this machine and on every connected Herdr machine
(`exec(..., { on })`), every 30 seconds. claude.ai sessions are read every 2 minutes by
`claude_ai.py`, which signs in with Claude Code's own login
(`~/.claude/.credentials.json`) and calls the endpoint Claude Code uses to list them. It
only reads, and never prints, logs or saves the token. That endpoint isn't documented
and may change; if it fails, Remote shows the error.

## Install

Requirements: Herdr 0.1.16 or newer, Python 3 on every machine whose sessions you want
listed, Git, and optionally the GitHub CLI (`gh`) for pull request status (see
Better Sidebar's README; set `"pull_request_status": false` without it).

```sh
git clone https://github.com/LeoKenny/better-sidebar-manager.git
cd better-sidebar-manager
./install.sh
```

That copies the mod to `~/.config/herdr-app/mods/better-sidebar` (keeping the
`settings` block of an installed `mod.json`) and sets the `SessionStart` and
`SessionEnd` hooks in `~/.claude/settings.json`, replacing any earlier
`offline.py track` hook. Run it on each machine where Claude Code runs; `--mod-only`
skips the hooks.

The mod keeps Better Sidebar's name, so it replaces an installed Better Sidebar.

Then use it in a layout you own (Herdr's shipped layouts are restored on every start;
`herdr-app do layout.clone '{"name":"main","as":"mine"}'` makes one). In the sidebar,
put the lists block where the spaces and agents blocks were, and the footer at the
bottom:

```json
{ "id": "lists", "type": "block", "content": { "mod": "better-sidebar", "props": { "view": "lists" } } },
{ "id": "sidebar-footer", "type": "block", "size": { "px": 37 }, "content": { "mod": "better-sidebar", "props": { "view": "footer" } } }
```

Better Sidebar's other blocks (`spaces`, `agents`, `panel-toggle`) still work. The agent
manager on its own is `{ "view": "idle" }`.

### Coming from the idle-agent-manager mod

This replaces it. Hidden sessions, folded groups and state times are copied from its
store the first time the lists block opens, and `install.sh` moves its hooks. The
records it wrote are the same files and keep working.

## Upstream

`upstream/better-sidebar` is the untouched upstream copy at the commit in
`upstream/COMMIT`. `./update-upstream.sh` brings in a newer one: it merges each changed
file three ways into `mods/better-sidebar` and `tests`, and lists conflicts to fix. Then:

```sh
node --test tests/*.test.cjs
python3 -m unittest discover -s tests
herdr-app check mods/better-sidebar
```

## Files

| Path | What it is |
|---|---|
| `mods/better-sidebar/` | the mod |
| `mods/better-sidebar/views/idle.js` | the agent manager |
| `mods/better-sidebar/offline.py` | lists sessions, writes the records, deletes and restores |
| `mods/better-sidebar/claude_ai.py` | lists claude.ai sessions |
| `tests/` | upstream's tests (lists changed to match) and this repo's |
| `upstream/` | the upstream copy, its LICENSE and NOTICE |

## License

Apache License 2.0. See `LICENSE` and `NOTICE`.
