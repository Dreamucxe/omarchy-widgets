# File Spider

A transparent, theme-matched neon spider that shows real local coding-CLI activity in two
persisted views, switched by tapping **Globe** / **Tiles** at the top right:

- **Globe** (default): the current folder's files and folders on a 3D sphere with type icons,
  labels and linking lines, filtered to skip dependency/build folders and secret files. Active
  files glow and are worked on by the spider's legs; commands, sites, processes and off-map files
  orbit as labelled action nodes. The spider stays near the centre; when a target is at the edge
  or behind, one leg turns the globe to bring it over, then works on it there.
- **Tiles**: scrolling outlined tiles with concrete real activity names (`$ <command>`, file
  action + file name, `visit`/`search` + domain, process). The spider winds up, strikes, anchors,
  hauls and lands on tiles; tiles fade out when no CLI is active.

Permission waits hang the spider from a silk thread and wave a leg; failures flash red and recoil.
Idle sessions swing and slowly spin the globe. The footer lists active CLIs/sessions and live TPS.

## Data source

The widget reads `~/.local/share/owl-spider/state.json` (session states, recent concrete action
events, and the current folder map) written by a local `owl-spider` reporter attached to your CLI
hooks. It runs no shell commands, uses no network and requests no Android permissions; if the
file is missing or no session is active it shows an idle spider with `idle · no active CLI`.

The reporter keeps only CLI/session names, relative file paths, coarse action names, safe
details (file basename / executable basename / domain), time and TPS — never file contents,
prompts, raw commands, full URLs or secrets.
