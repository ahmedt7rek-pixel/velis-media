# Ad-library media mirror

Images and videos from Meta's public ad library, published here only so a browser page can load them
through a CDN. Every file is material that Meta serves publicly for these ads; nothing private is stored here.

Layout:
- `creatives/` — one file per ad library id, jpg or mp4
- `*.parts.json` — index files: which creative path lives in which part archive
- `*.zip` — the part archives themselves
- `parts_current.json` — which index is current
- `creatives_index.json` — ad library id to file type

Files are content-addressed by the index files; do not edit or delete them by hand.
