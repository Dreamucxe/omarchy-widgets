# File Spider

A transparent, theme-matched neon spider over a 3D folder globe, with a Tiles view for the
folder's files/folders and commands observed while a coding CLI works. Tap **Globe** (default) or
**Tiles** at the top right.

- **Folder input** (shown in both views): type a folder path (for example `~/Projects/app`) and
  press Enter, or tap ↻ to rebuild. An embedded Python builder scans that folder read-only and
  prints a compact map of its files and folders. The choice is persisted.
- **Globe**: the folder map sits on a spinning sphere with type icons, labels and linking lines.
  Installed coding agents orbit it as quiet neutral icon nodes.
- **Tiles**: the folder's files and folders appear as quiet scrolling outlined tiles (root folder
  omitted). While an active CLI is working, recently started child executable names appear as
  bright highlighted `$ command` tiles and the spider wakes to hunt them.
- **Active session**: `android.agents` lists installed agents, not live session state. A small
  embedded process probe samples CPU and read/write counters of processes belonging to those
  installed binaries. When a session is actually doing work, the spider wakes and hunts the
  active agent's orbit node or its recent command tiles, which light up in their colour; other
  agents and folder tiles stay quiet. When work stops, a short hold returns the spider to idle.
- **Idle**: with no active CLI work the spider hangs from its silk thread at top-centre and swings
  gently. One hand reaches out to spin the globe in Globe view or flicks the scrolling tiles in
  Tiles view; nodes, agents and tiles are not highlighted or targeted.

While there is no data, the widget shows a short message instead of an empty scene: enter a
folder, no files in that folder, or folder not found. The footer lists installed agents and marks
the active one, or says no coding agents are installed.

## Data and privacy

- `android.agents` supplies the installed coding agents (`name`, `bin`, `description`, `key` and
  `icon`).
- The folder map builder runs inside the widget as `python3 -I -c ...`
  (`requires { pacman: ["python"] }`). It reads only names, types, sizes and modification times
  (no file contents), writes nothing to disk, and prints only the compact JSON the globe draws.
  It skips hidden entries, secret-like files (`.env*`, keys, credentials, `auth_info*`) and
  dependency/build folders (`node_modules`, `.git`, `dist`, `build`, etc.), and caps the map at
  40 files.
- The activity probe is a small `python3 -I -u -c ...` stream. It reads `/proc` process names,
  paths, CPU ticks, read/write byte counters and process start ids only to match installed agent
  binaries, detect work and list recent child executable names (`comm`) for command tiles. It
  never prints arguments, prompts, full commands, output or file contents. It writes nothing and
  sends only active binary names and sanitized executable names to the widget.
- No network access, no Android permissions and no external reporter or state file are needed.
  The chosen view and folder are kept in the launcher's persisted widget state.
