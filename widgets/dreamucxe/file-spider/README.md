# File Spider

A transparent, theme-matched neon spider over a 3D folder globe, with a Tiles view for installed
coding agents. Tap **Globe** (default) or **Tiles** at the top right.

- **Globe**: type a folder path in the field below the switch (for example `~/Projects/app`) and
  press Enter, or tap ↻ to rebuild. An embedded Python builder scans that folder read-only and
  prints a compact map of its files and folders. They sit on a spinning sphere with type icons,
  labels and linking lines, and installed coding agents orbit it as icon nodes. The spider stays
  near the centre; if a target is at the edge or behind, a leg grips the rim and turns the globe
  to bring it over.
- **Tiles**: installed coding agents become scrolling outlined tiles with their names and
  binaries. The spider winds up, strikes, anchors and lands on tiles.

While there is no data, the widget shows a short message instead of an empty scene: enter a
folder, no files in that folder, folder not found, or no agents installed. The footer lists the
installed agents.

## Data and privacy

- `android.agents` supplies the installed coding agents (`name`, `bin`, `description`, `key` and
  `icon`). The widget does not read live sessions, prompts, commands or output.
- The folder map builder runs inside the widget as `python3 -I -c ...`
  (`requires { pacman: ["python"] }`). It reads only names, types, sizes and modification times
  (no file contents), writes nothing to disk, and prints only the compact JSON the globe draws.
  It skips hidden entries, secret-like files (`.env*`, keys, credentials, `auth_info*`) and
  dependency/build folders (`node_modules`, `.git`, `dist`, `build`, etc.), and caps the map at
  40 files.
- No network access, no Android permissions and no external reporter or state file are needed.
  The chosen view and folder are kept in the launcher's persisted widget state.
