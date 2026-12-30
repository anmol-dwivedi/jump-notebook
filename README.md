# Jump notebook

A OneNote-style notebook where every section, page and heading is one click away.

## Run it

Download or clone the repo and open `index.html` in your browser. There is nothing to install or build, and it works with no internet.

If you prefer a local server:

```
python3 -m http.server 8000
```

Then open http://localhost:8000. Pick one way of opening it and stick with it. The browser keeps separate notes for the file and for the server address.

## Where notes are kept

Notes are saved in the browser you use (localStorage, usually about 5 MB). They are not in this repo, and they do not sync with other browsers or with the version in Claude.

Clearing the browser's site data or formatting the computer deletes them, so back up first:

- **Back up:** open Backup, then "Save a copy to this device". Put the file in a folder that Google Drive for desktop syncs to keep a copy in Drive.
- **Restore:** open Backup, then "Restore from a file". This replaces what is in the notebook.

To bring notes over from the Claude version, save a copy there and restore that file here.

## Shortcuts

| Keys | Action |
| --- | --- |
| Cmd/Ctrl + K | Jump to any section, page, heading or text |
| Alt/Option + 1 to 9 | Go to that section |
| Cmd/Ctrl + Alt + Left / Right | Previous or next section |
| Cmd/Ctrl + Alt + Up / Down | Previous or next heading |
| `#` or `##` then space | Heading or subheading |
| `-`, `1.`, `[]`, `>` then space | Bullets, numbers, checklist, quote |

## Files

- `index.html` is the whole app: markup, styles and script
- `vendor/` holds DOMPurify 3.5.0 (cleans pasted and restored HTML) and the Instrument Sans font, with their licenses

The code that calls `claude.use(...)` only runs when the page is hosted in Claude. Everywhere else it falls back to browser storage and file backups.
