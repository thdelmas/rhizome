# Rhizome

Local knowledge-base graph explorer for markdown vaults (Obsidian-compatible).

Parses a vault's wikilinks and markdown links, then serves a split view:
an interactive 3D force-graph on the left, a reading panel on the right.
Click a node to isolate its sub-graph (depth 1–4) and read the note beside it.

Fully self-owned: the JS library is vendored, the server binds localhost only,
nothing ever leaves your machine.

## Features

- **Live parse** — the graph is rebuilt from the vault on every refresh, no export step.
- **Sub-graph (ego) views** — click a node, adjust depth, exit back to the full graph.
- **Type legend as filter** — node type = parent folder; the top 24 types get a
  shape × color encoding (8 CVD-validated hues × 8 node shapes), the rest fold
  into "Other"; chips toggle visibility.
- **Orphans chip** — isolate unlinked notes for cleanup.
- **Reader panel** — self-contained markdown rendering (incl. GFM tables);
  wikilinks inside a note navigate the graph; a "Linked from" backlinks list
  under each note; "Open in Obsidian" jumps to the file.
- **Search** — instant name matches plus full-text hits from the vault —
  and `?open=path/to/note.md` deep links.
- **Back button** in the reader; the address always opens the note being read.
- Frontmatter `aliases:` resolve in both graph edges and the reader.
- **Typed edges from Notion database CSVs** — relation columns become labeled
  edges (hover shows the kind; top kinds colored), read-only, no vault changes.
- Notion-export friendly: trailing 32-hex IDs are stripped from display names.

## Run

```
python3 server.py --vault /path/to/vault        # default port 8321
```

Open http://localhost:8321

No dependencies beyond Python 3.9+ stdlib.

To survive reboots, install it as a systemd user service —
`~/.config/systemd/user/rhizome.service`:

```ini
[Unit]
Description=Rhizome KB graph explorer

[Service]
ExecStart=/usr/bin/python3 /path/to/rhizome/server.py --vault /path/to/vault
WorkingDirectory=/path/to/rhizome
Restart=on-failure
RestartSec=3

[Install]
WantedBy=default.target
```

```
systemctl --user daemon-reload && systemctl --user enable --now rhizome
loginctl enable-linger        # start at boot, not first login
```

## Embed it in your own board

`?embed=1` turns the page into a reader-first panel: search on top, the note below,
the graph around the note behind a **Graph** button. Put it in a frame of any page
served from the same machine:

```html
<iframe src="http://localhost:8321/?embed=1&open=folder/note.md"></iframe>
```

- `GET /notes.json` returns `{"vault": "...", "notes": ["folder/note.md", ...]}` (paths
  only, no parsing), so the host page knows which of its references can be opened.
- The frame posts `{rhizome: "ready"}` to its parent once the vault is loaded. From then
  on the host can change note without reloading the frame:
  `frame.contentWindow.postMessage({rhizome: "open", path: "folder/note.md"}, "*")`.
- Only pages on this machine may frame the explorer (`Content-Security-Policy:
  frame-ancestors`); `--frame-ancestors` changes the list.

## Tests

```
python3 -m unittest discover -s tests
node --test tests/
```

## How it reads the vault

- Node = every `.md` file (`.git`, `.obsidian` excluded).
- Node type = immediate parent folder.
- Edge = resolved `[[wikilink]]` (by filename stem) or relative markdown link.

## Roadmap

- Typed relations from frontmatter keys (`client:`, `project:`, …), joining the
  CSV-derived kinds; filterable edge kinds.
- 2D mode for reading-oriented sessions.

## License

MIT
