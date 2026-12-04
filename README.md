# Orbit Notes

A 3D map of your notes. One black hole sits in the middle, your notes orbit it as stars, and light bends around it.

- Turns a folder of Markdown notes into **one HTML file** you open in your browser.
- Every note is a star. Links between notes become lines.
- Notes are grouped by folder, tag or links, picked automatically.
- Click a star to read the note. Drag to rotate, scroll to zoom.
- Runs fully on your computer: no server, no tracking, no network requests. Your notes are only read, never changed.

Free and open source (MIT).

## Quick start

You need [Node.js](https://nodejs.org) 18 or newer. The **LTS** download is fine.

### Mac and Linux

```
git clone https://github.com/roasmax/orbit-notes.git
cd orbit-notes
npm install --omit=dev
npm run import -- ~/Documents/Notes --owner "Your Name" --open
```

Swap `~/Documents/Notes` for your own notes folder. No git? Click **Code → Download ZIP** on this page instead and unzip it.

### Windows

1. Install Node.js **LTS** from [nodejs.org](https://nodejs.org) with the default options.
2. Click **Code → Download ZIP** on this page. Right-click the ZIP → **Extract All**.
3. In the unzipped folder, double-click **`Build My Brain (Windows).bat`**. Pick your notes folder, type a name, and the map opens.

Prefer typing? Open PowerShell in the unzipped folder and run:

```
npm install --omit=dev
node scripts\import-markdown.mjs "C:\Users\You\Documents\Notes" --owner "Your Name" --open
```

If something goes wrong:
- **`'node' is not recognized`**: install Node.js, then close and reopen PowerShell.
- **`running scripts is disabled`**: type `npm.cmd` instead of `npm`.
- **Paths with spaces**: use double quotes and no backslash at the end: `"C:\My Notes"`.
- **"Windows protected your PC"**: click **More info → Run anyway**. You can open the `.bat` in Notepad first to read it.

### Let Claude set it up for you

If you have Claude Code or the Claude desktop app, paste this:

```
Install the 3D notes viewer from https://github.com/roasmax/orbit-notes and build it from my notes. First ask me my computer type (Windows, Mac or Linux) and the full path to my notes folder. Install Node.js 18 or newer if it's missing (ask me first), download the repo, run npm install, and run the importer on my folder with --open. Only read my notes: never modify, move or delete them. Explain each step in plain words. When it's done, tell me where my-brain.html is and remind me it contains the full text of my notes, so I shouldn't share it.
```

## What you get

The importer writes `my-brain.html` in the project folder. `--open` opens it; otherwise double-click it.

**That file contains the full text of your notes.** Don't upload or share it unless you want your notes public. It is git-ignored here.

What the importer understands:
- Every `.md` file in the folder and its subfolders. Hidden folders like `.obsidian` are skipped.
- `[[wiki links]]`, `[[Note|alias]]` and normal relative links. Each link becomes a line.
- Tags in front matter (`tags: [a, b]`) and `#tags` in the text.
- Groups: top-level folders if you have two or more, otherwise tags, otherwise groups of linked notes. At most six groups show: the five biggest plus "Other".
- A `title:` or `updated:` in front matter, or the first `# Heading`.
- Raw HTML in notes is shown as plain text, never run.

Options:

| Option | What it does |
| --- | --- |
| `--owner "Name"` | Name shown under the heading |
| `--open` | Open the map in your browser when done |
| `--cluster auto\|folders\|tags\|links` | How notes are grouped (default `auto`) |
| `--out file.html` | Where to save the map (default `my-brain.html`) |
| `--max 500` | Most notes to draw, keeping the most connected |
| `--json graph.json` | Also save the graph data |
| `--help` | Show all options with examples |

## Using the map

- Drag to rotate, scroll to zoom. Point at a star to see its note's name.
- Click a star to read the note.
- Click a group's name to fly to it. **← All groups** or Esc goes back.
- Click **Home** or the black hole for a dashboard: note and link counts, notes updated per day, and your most connected notes.
- Press / or click the search button to find a note by title or text. Home also has a search box.

## Obsidian plugin

The `obsidian/` folder holds a plugin that shows your vault as the map in its own tab. It isn't in Obsidian's community list yet, so install it by hand:

```
npm install
npm run build:plugin
```

Then copy `main.js`, `styles.css` and `manifest.json` into `<your vault>/.obsidian/plugins/orbit-notes/`, and turn on **Orbit Notes** under **Settings → Community plugins**. Open it from the orbit icon in the left sidebar.

## Automate it

Want a nightly refresh, or notes pulled from Notion, Apple Notes or Google Drive? [`PROMPT.md`](PROMPT.md) has a prompt you can paste into Claude to build that with you, step by step.

## For developers

- The visual lives in `src/` (`blackhole.js` plus the WebGL files `lensing.js`, `accretion.js` and `sky.js`).
- `src/graph.js` holds the grouping rules, shared by the importer and the plugin.
- `scripts/import-markdown.mjs` reads the notes; `scripts/assemble.mjs` builds the single HTML file.
- `npm run lint` checks the code. `npm run test:plugin` builds a browser test harness in `test-vaults/`.

Use the map in your own page:

```js
import { createBlackHole } from './src/blackhole.js';
const map = createBlackHole(element, graph, {
  onSelect: (node) => { /* a star was clicked */ },
});
map.update(newGraph);
map.destroy();
```

Notes: the sky is generated by shaders, not a photo. The light bending is physically inspired, not an exact simulation. Needs a browser with WebGL2.

## License

MIT. See [`LICENSE`](LICENSE).
