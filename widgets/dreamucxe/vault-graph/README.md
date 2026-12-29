# Vault Graph

A 3×3 Omalauncher home-screen widget that turns your Obsidian vault into a spinning 3D neural sphere. Notes are dots, `[[wikilinks]]` are threads, and the note at the front gets a ring with its name and link count. Drag to turn the sphere with momentum, tap a dot to bring it to the front, and tap empty space to open the companion app if one is installed.

- **Store category:** productivity
- **Needs:** Omalauncher with OWL 23+, Python 3 on the Linux side
- **Reads:** `~/.local/share/dream-graph/graph.json` only
- **Network:** none. Nothing is uploaded or sent anywhere
- **Privacy:** the builder reads Markdown notes read-only and writes only `graph.json` locally (note names, paths, links, link counts, positions, and short first-paragraph summaries)

## Install with an AI agent

An AI coding agent with shell access to Omalauncher's Linux side can install everything automatically. Use this prompt:

```text
Install the Vault Graph Omalauncher widget for my Obsidian vault.

1. Find my Obsidian vault directory (it contains a .obsidian folder). If there is
   more than one and it is unclear, ask me which path to use.
2. Create ~/.local/share/dream-graph/build_graph.py using the Python source in
   the "Graph builder" section below.
3. Run: python3 ~/.local/share/dream-graph/build_graph.py "<VAULT_PATH>"
4. Install widget.owl as ~/.config/omalauncher/widgets/vault-graph.owl.
   (If installing from the widget store, install "Vault Graph" from the store
   instead of copying the file.)
5. Run: owl-check ~/.config/omalauncher/widgets/vault-graph.owl
   Fix any error it reports; then add the Vault Graph tile to a home page.
6. Do not read, copy, print, or upload note contents; only run build_graph.py.
```

If the widget is installed from the store, the store places it in the widgets folder for you; steps 2–3 and 5–6 are still needed to create the graph data.

## Manual install

1. On the phone's Linux side, save the Python source below as `~/.local/share/dream-graph/build_graph.py`.
2. Run it with your vault path:

   ```sh
   mkdir -p ~/.local/share/dream-graph
   python3 ~/.local/share/dream-graph/build_graph.py "/path/to/your/obsidian-vault"
   ```

   It prints the number of notes and links written to `~/.local/share/dream-graph/graph.json`.
3. Add the widget:
   - from the store: install **Vault Graph**; or
   - manually: copy `widget.owl` to `~/.config/omalauncher/widgets/vault-graph.owl` and check it with `owl-check ~/.config/omalauncher/widgets/vault-graph.owl`.
4. Rerun `build_graph.py` after adding or linking notes so the graph stays current. The widget reads `graph.json` reactively.

## Controls

- **Spins by itself** when untouched.
- **Drag** to rotate; release with speed to fling it and let it settle.
- **Tap a dot** to turn that note to the front.
- **Tap the front dot again** (or empty space) to open a companion OWL app named "Vault Graph" or "Dream Vault" if one is installed; otherwise nothing happens.

## What it reads and privacy

The widget itself reads only `~/.local/share/dream-graph/graph.json` and the launcher's standard theme/mode values. It makes no network requests and runs no commands. The builder script reads `.md` files inside the chosen vault (skipping `.obsidian`, hidden files/folders, and optional skipped names), never modifies or deletes them, and writes a single local JSON file. `graph.json` intentionally contains note titles, relative paths, link edges, and short first-paragraph summaries; keep that in mind if your vault contains sensitive note titles or summaries.

## Graph builder

Save this source as `~/.local/share/dream-graph/build_graph.py`:

```python
#!/usr/bin/env python3
"""Build an Obsidian vault link graph: read-only Markdown notes -> graph.json
with a deterministic 3D Fibonacci-sphere layout, degrees and short summaries.
No network, and never writes inside the vault.

Usage:
  python3 build_graph.py /path/to/obsidian-vault
  OBSIDIAN_VAULT=/path/to/vault python3 build_graph.py

Optional environment variables:
  OBSIDIAN_GRAPH_OUT   output file (default ~/.local/share/dream-graph/graph.json)
  OBSIDIAN_GRAPH_SKIP  comma-separated note basenames to skip (default CLAUDE,AGENTS)
"""
import os, re, json, math, random, sys

VAULT = os.path.expanduser(
    (sys.argv[1] if len(sys.argv) > 1 else "") or os.environ.get("OBSIDIAN_VAULT", "")
)
if not VAULT or not os.path.isdir(VAULT):
    sys.exit("usage: build_graph.py /path/to/obsidian-vault  (or set OBSIDIAN_VAULT)")
OUT = os.path.expanduser(
    (sys.argv[2] if len(sys.argv) > 2 else "")
    or os.environ.get("OBSIDIAN_GRAPH_OUT", "~/.local/share/dream-graph/graph.json")
)
SKIP = {s.strip() for s in os.environ.get("OBSIDIAN_GRAPH_SKIP", "CLAUDE,AGENTS").split(",") if s.strip()}

def clean_md(s: str) -> str:
    s = re.sub(r"!\[\[[^\]]*\]\]", "", s)
    s = re.sub(r"\[\[([^\]|#]+)(?:#[^\]|]*)?(?:\|([^\]]+))?\]\]", lambda m: (m.group(2) or m.group(1)).strip(), s)
    s = re.sub(r"!\[[^\]]*\]\([^)]*\)", "", s)
    s = re.sub(r"\[([^\]]+)\]\([^)]*\)", r"\1", s)
    s = re.sub(r"`([^`]*)`", r"\1", s)
    s = re.sub(r"\*\*|__|~~|\*", "", s)
    s = re.sub(r"^\s{0,3}([-*+]|\d+\.)\s+", "", s, flags=re.M)
    s = re.sub(r"\s+", " ", s).strip()
    return s

def summary_of(text: str) -> str:
    m = re.search(r"(?ims)^##\s+Summary\s*$\n(.*?)(?=^##\s|\Z)", text)
    body = m.group(1) if m else ""
    body = re.sub(r"(?im)^#\s+.*$", "", body)
    # first paragraph with real content
    paras = [p.strip() for p in re.split(r"\n\s*\n", body) if p.strip()]
    out = ""
    for p in paras:
        c = clean_md(p)
        if c:
            out = c
            break
    if not out:
        # fallback: first non-heading paragraph of the note
        t = re.sub(r"(?m)^#.*$", "", text)
        for p in re.split(r"\n\s*\n", t):
            c = clean_md(p)
            if c:
                out = c
                break
    if not out:
        out = "No summary in this note."
    if out.endswith(":"):
        src_text = m.group(1) if m else text
        bullets = re.findall(r"(?m)^\s*[-*+]\s+\[\[([^\]]+)\]\]", src_text)
        if bullets:
            shown = ", ".join(bullets[:8]) + ("…" if len(bullets) > 8 else "")
            out = out + " " + shown
    if len(out) > 300:
        out = out[:297].rstrip() + "…"
    return out

# --- collect notes (skip .obsidian and excluded names) ---
notes = []          # {name, path, text}
by_name = {}
for root, dirs, files in os.walk(VAULT):
    dirs[:] = sorted(d for d in dirs if d != ".obsidian" and not d.startswith("."))
    for fn in sorted(files):
        if not fn.endswith(".md") or fn.startswith("."):
            continue
        name = fn[:-3]
        if name in SKIP:
            continue
        p = os.path.join(root, fn)
        try:
            text = open(p, encoding="utf-8", errors="replace").read()
        except OSError:
            continue
        rel = os.path.relpath(p, VAULT)
        idx = len(notes)
        rec = {"i": idx, "name": name, "path": rel, "text": text}
        notes.append(rec)
        # prefer root note (Projects.md / Ideas.md / Security-Checklist.md) over same basename elsewhere, then shortest path
        if name not in by_name or (rel.count("/") < by_name[name]["path"].count("/")):
            by_name[name] = rec

# --- edges from [[wikilinks]]; undirected unique pairs ---
edge_set = set()
link_re = re.compile(r"\[\[([^\]\n]+?)\]\]")
for n in notes:
    for raw in link_re.findall(n["text"]):
        target = raw.split("|", 1)[0].split("#", 1)[0].strip()
        if not target:
            continue
        m = by_name.get(target)
        if not m:
            # allow path-ish link with or without .md
            t = target[:-3] if target.endswith(".md") else target
            m = by_name.get(os.path.basename(t))
        if not m or m["i"] == n["i"]:
            continue
        a, b = sorted((n["i"], m["i"]))
        edge_set.add((a, b))

edges = sorted(edge_set)
deg = [0] * len(notes)
adj = [set() for _ in notes]
for a, b in edges:
    deg[a] += 1
    deg[b] += 1
    adj[a].add(b)
    adj[b].add(a)

# --- deterministic force-directed layout (Fruchterman-Reingold) ---
rng = random.Random(20261229)
N = len(notes)
pos = [(rng.uniform(-1, 1), rng.uniform(-1, 1)) for _ in range(N)]
area = 4.0
k = math.sqrt(area / max(1, N))
# mild seed ring for disconnected notes, plus random jitter
for i in range(N):
    ang = i * 2.399963229728653
    rad = 0.25 + 0.65 * ((i * 37) % 100) / 100.0
    pos[i] = (rad * math.cos(ang) + pos[i][0] * 0.05, rad * math.sin(ang) + pos[i][1] * 0.05)

def fr_step(temp):
    disp = [[0.0, 0.0] for _ in range(N)]
    # repulsion
    for i in range(N):
        xi, yi = pos[i]
        for j in range(i + 1, N):
            xj, yj = pos[j]
            dx = xi - xj
            dy = yi - yj
            d2 = dx * dx + dy * dy
            if d2 < 1e-6:
                dx, dy, d2 = 0.0001, 0.0001, 2e-8
            d = math.sqrt(d2)
            f = (k * k) / d
            ux, uy = dx / d, dy / d
            disp[i][0] += ux * f
            disp[i][1] += uy * f
            disp[j][0] -= ux * f
            disp[j][1] -= uy * f
    # attraction
    for a, b in edges:
        dx = pos[a][0] - pos[b][0]
        dy = pos[a][1] - pos[b][1]
        d = math.sqrt(dx * dx + dy * dy) or 0.0001
        f = (d * d) / k * 0.9
        ux, uy = dx / d, dy / d
        disp[a][0] -= ux * f
        disp[a][1] -= uy * f
        disp[b][0] += ux * f
        disp[b][1] += uy * f
    # gentle gravity to keep components together
    for i in range(N):
        x, y = pos[i]
        disp[i][0] -= x * 0.06 * k
        disp[i][1] -= y * 0.06 * k
    for i in range(N):
        dx, dy = disp[i]
        d = math.sqrt(dx * dx + dy * dy) or 0.0001
        step = min(d, temp)
        pos[i] = (
            max(-1.0, min(1.0, pos[i][0] + dx / d * step)),
            max(-1.0, min(1.0, pos[i][1] + dy / d * step)),
        )

it = 360
for s in range(it):
    temp = 0.35 * (1.0 - s / it) + 0.015
    fr_step(temp)

# normalize preserving aspect into [-0.94, 0.94]
xs = [p[0] for p in pos]
ys = [p[1] for p in pos]
cx = (min(xs) + max(xs)) / 2
cy = (min(ys) + max(ys)) / 2
span = max(max(xs) - min(xs), max(ys) - min(ys), 1e-6)
span = span * 1.08
pos = [((x - cx) / span * 1.88, (y - cy) / span * 1.88) for x, y in pos]

# --- hubs: top by degree (label only hubs) ---
order = sorted(range(N), key=lambda i: (-deg[i], notes[i]["name"].lower()))
hubs = set(order[:9])

# --- circular wheel layout for the spinning home widget ---
# Every note sits on one ring, ordered by path so related notes stay near each other.
ring_order = sorted(range(N), key=lambda i: (notes[i]["path"].lower(), notes[i]["name"].lower()))
ring_pos = {}
for k, i in enumerate(ring_order):
    ang = -math.pi / 2 + 2 * math.pi * k / max(1, N)
    ring_pos[i] = (round(0.93 * math.cos(ang), 4), round(0.93 * math.sin(ang), 4))

# --- Fibonacci sphere for the spinning home widget ---
# Notes are spread over the whole 3D sphere, path order so related notes sit near each other.
sphere_order = sorted(range(N), key=lambda i: (notes[i]["path"].lower(), notes[i]["name"].lower()))
sphere_pos = {}
for k, i in enumerate(sphere_order):
    sy = 1 - 2 * (k + 0.5) / max(1, N)
    sr = math.sqrt(max(0.0, 1 - sy * sy))
    st = k * 2.399963229728653
    sphere_pos[i] = (round(math.cos(st) * sr, 4), round(sy, 4), round(math.sin(st) * sr, 4))

# round positions for compact JSON
out_nodes = []
for n in notes:
    i = n["i"]
    x, y = pos[i]
    rx, ry = ring_pos[i]
    sx, sy, sz = sphere_pos[i]
    label = n["name"] if len(n["name"]) <= 20 else n["name"][:19].rstrip() + "…"
    out_nodes.append({
        "i": i,
        "name": n["name"],
        "label": label,
        "short": n["name"] if len(n["name"]) <= 15 else n["name"][:14].rstrip() + "…",
        "path": n["path"],
        "x": round(x, 4),
        "y": round(y, 4),
        "rx": rx,
        "ry": ry,
        "sx": sx,
        "sy": sy,
        "sz": sz,
        "deg": deg[i],
        "r": round(1.9 + 1.08 * math.sqrt(deg[i]), 2),
        "hub": i in hubs,
        "adj": sorted(adj[i]),
        "summary": summary_of(n["text"]),
    })
out_edges = []
for idx, (a, b) in enumerate(edges):
    out_edges.append({
        "i": idx,
        "a": a,
        "b": b,
        "ph": round((idx * 0.61803398875) % 1.0, 3),
        "sp": round(0.055 + 0.04 * ((idx * 17) % 7) / 6.0, 4),
    })
data = {
    "stats": {"notes": N, "links": len(edges), "hubs": len(hubs)},
    "nodes": out_nodes,
    "edges": out_edges,
}
os.makedirs(os.path.dirname(OUT), exist_ok=True)
tmp = OUT + ".tmp"
with open(tmp, "w", encoding="utf-8") as f:
    json.dump(data, f, ensure_ascii=False, separators=(",", ":"))
os.replace(tmp, OUT)
print("graph: %d notes, %d links, %d hubs -> %s" % (N, len(edges), len(hubs), OUT))
```
