# Debug Recorder integration

[Dxcufgb's Debug Recorder](https://github.com/dxcufgb/FoundryVTT-debug-recorder) is a GM tool that records debug data into one file you can attach to a bug report. This page lists what this module adds to that file.

This integration is optional and has no dependency; without the recorder nothing changes. Only counts, flags and the module's own options are recorded: no token, actor, user or scene names (not even the leader name stored in the follow flag), and no ids.

**Snapshot**

- Whether you are a GM, and whether you are the active GM
- **Follow key:** F, Ctrl+F, unbound or custom
- Whether the movement API is available
- **Follows:** total, on the viewed scene, moved by this client; leader missing, leader on another scene; without direction, without actor, started by an inactive user; longest chain. A GM counts every follower in the world, a player only their own.
- The number of distinct leaders, positions tracked, and pending move-hook marks
- **Counters since load:** leader moves (hook and fallback), follower moves, move errors, teleports, teleport errors, pulls sent and received, socket messages ignored
- The last error (area and type)

**Breadcrumbs:** `key.check`, `key.press`, `dialog.open`, `dialog.close`, `follow.start` (result), `follow.stop`, `leader.move`, `follower.move` (result and where the follower was placed), `teleport.done`, `socket.pull.send`, `socket.pull.receive` (result), `error.caught`
