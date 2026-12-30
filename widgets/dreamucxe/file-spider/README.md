# File Spider

A transparent, theme-matched neon spider over a 3D folder globe, with a Tiles view for installed
coding agents. Tap **Globe** (default) or **Tiles** at the top right.

- **Globe**: type a folder path in the field below the switch (for example `~/Projects/app`) and
  press Enter, or tap ↻ to rebuild. An embedded Python builder scans that folder read-only and
  prints a compact map of its files and folders. They sit on a spinning sphere with type icons,
  labels and linking lines. Installed coding agents orbit it as quiet neutral icon nodes.
- **Tiles**: installed coding agents appear as quiet scrolling outlined tiles with their names and
  binaries.
- **Active session**: `android.agents` lists installed agents, not live session state. A small
  embedded process probe samples CPU and read/write counters of processes belonging to those
  installed binaries. When a session is actually doing work, the spider wakes and hunts that
  agent's orbit node or tile, which lights up in its colour; other agents stay quiet. When work
  stops, a short hold returns the spider to idle.
- **Idle**: with no active CLI work the spider hangs from its silk thread at top-centre and swings
  gently. One hand reaches out to spin the globe in Globe view (and flicks/pushes the scrolling
  tiles in Tiles view); nodes, agents and tiles are not highlighted or targeted.

While there is no data, the widget shows a short message instead of an empty scene: enter a
folder, no files in that folder, folder not found, or no agents installed. The footer lists the
installed agents and marks the active one.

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
  paths, CPU ticks and read/write byte counters only to match installed agent binaries and detect
  work; it never prints arguments, prompts, commands, output or file contents. It writes nothing
  and sends only active binary names to the widget.
- No network access, no Android permissions and no external reporter or state file are needed.
  The chosen view and folder are kept in the launcher's persisted widget state.
