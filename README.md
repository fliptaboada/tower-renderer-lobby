# Lobby

A calm, macOS-style page for [the tower](https://github.com/RegiByte/the-tower). Same board, same workers, same
extensions: only the page you look at changes. Inspired by Arc's window, Things' rows and Raycast's menus.

[![Lobby, a worker's changes](docs/light.png)](docs/lobby-demo.mp4)

▶ [Watch the 70-second walkthrough](docs/lobby-demo.mp4)

## What it changes

- **Waiting on you**: one inbox at the top of the sidebar, every worker that needs you or has an answer you haven't
  seen, on any floor, the longest wait first. It keeps to about four rows and scrolls the rest, and its head folds it
  to its count. Settings (the gear) has **Inbox: Open, Folded or Off**; Off gives the count back to the glance row's pill.
- **Quiet floors**: floors read as signs, workers as soft cards, and a crew as a tree with clear lines.
- **One ⋯ menu per floor** (or a right-click on its name): kept items, archive, worktrees, Tidy, the shelf
  and repos in one place. What is open is ticked; picking it again closes it.
- **A cleaner worker header**: floor · model · effort · branch on one line, with a button that copies the branch.
- **Stats in the main pane**, opened from the chart icon in the header, instead of squeezed into the sidebar.
- **Extensions' tabs** (the Artifacts gallery's) open from a grid icon beside it; with several, it opens a menu of them.
- **GitHub-style diffs** in Changes, a graphite terminal, light and dark that follow macOS, and drag-to-reorder with
  a lifted card.

![Lobby in dark mode](docs/dark.png)

## Install

Lobby needs a tower at API 2.195 or newer within 2.x (v2.113.0 and later), and works from any folder outside the
tower's checkout.

```sh
git clone https://github.com/fliptaboada/tower-renderer-lobby.git
cd tower-renderer-lobby
./sync.sh
```

`sync.sh` copies the tower's page that Lobby ships in `page/` into `out/` and adds Lobby to it. Lobby is an
extension (`extension.json`): declare the clone in `~/.tower/config.json`, with its absolute
path, and the tower serves `out/` from it in place:

```json
"extensions": { "lobby": { "path": "/path/to/tower-renderer-lobby" } }
```

`out/` is not in git: it is what `./sync.sh` builds, so the extension has no page until you run it (and after every
update, below). To set the inbox for every browser until a viewer picks in Settings, give the renderer
`"renderers": { "lobby": { "settings": { "inbox": "folded" } } }` (or `"open"`, `"off"`).

Check the config with `tower config check`, and open `http://127.0.0.1:<your tower's port>/r/lobby/`. To make it the
page `/` opens (and Tower.app shows), add `"renderer": "lobby"` too. If the extension doesn't show up, `tower
extensions` says why: on a tower older than 2.195 it asks for `tower update`.

## Update

A `tower update` leaves Lobby as it is: nothing to run. After a `git pull` here, run `./sync.sh` again and reload the
page (`tower extensions restart lobby` too, when `extension.json` changed).

Lobby runs the same page for everyone, whatever tower they updated to: the one in `page/`, the tower's own page at
the upstream release Lobby was last checked with (`UPSTREAM` names it). The tower keeps a page working on any newer
tower of the same major, and `extension.json` requires that page's API, so the tower refuses Lobby, saying why,
rather than serve it where it could break: on an older tower, or a new major. Each night a check runs Lobby on the
newest upstream tower and, when it passes, opens a pull request that moves `page/` forward; upstream's newest page
changes reach Lobby with that release.

## Lobby as a theme

Lobby also offers its look as a theme for the tower's own page, for when you want the stock page (or a screen where
you don't run Lobby's renderer) to look like Lobby. It is the palette, the system type without capitals, the window
with the main pane inset as a card, quiet floor signs, white worker cards, Raycast-style popovers, the graphite
terminal and the GitHub-style diffs. It's CSS only, so it has none of what `lobby.js` adds: no inbox, floor menus,
header line, Stats in the main pane or crew drag. For those, use the renderer at `/r/lobby/`, which stays as it is.

With Lobby installed as above, pick it for one screen in the page's Settings (Appearance → Theme → Lobby). To make it
the tower's for every screen, set it in the config:

```json
"renderers": { "page": { "theme": "lobby/lobby" } }
```

It lives in `theme/lobby.css`, and is offered through `extension.json`'s `themes`. Like the renderer, it relies on the page's classes beyond the
design tokens, which may change between tower versions.

## Which version you run

The sidebar's foot shows it: **Lobby 0.14.0** on the Extensions line, before "config". Its tip says
the commit it was built from (with a `+` when your clone has changes of its own), the day of the build and the
tower's version; press it to copy that line, for a bug report. Releases are tagged `v<version>`, after the number
in `VERSION`, and [CHANGELOG.md](CHANGELOG.md) says what each one changed (each tag's message carries its section
too).

## Uninstall

Remove the `extensions.lobby` entry (and `renderers.lobby`, and `"renderer": "lobby"`, if you set them) from your config, then delete the clone.

## How it works

Lobby is two files over a copy of the stock page, and touches nothing in the tower itself:

- `lobby.css` restyles the page with the design's own tokens, each rule in the cascade layer of what it restyles
  (the elements, the page, or a view's insides), as a tower from v2.17.0 orders its page's CSS. For an older page,
  whose CSS sits in no layer, `sync.sh` copies it without the layers' lines.
- `lobby.js` regroups the sidebar's frame before the page first draws, and adds the inbox, the floor menus and the
  header line. It reads the board and the tower's library, and keeps one thing: the viewer's choice for the inbox.
- `page/` is upstream's `renderers/page` at the commit in `UPSTREAM`, under its MIT license, unchanged but for the
  one port `UPSTREAM` names.
- `sync.sh` puts the page's modules in a folder named after their contents (`out/p-<hash>/`), so after a new page
  Tower.app loads it instead of the copy it kept, and makes the only edits to the copy, in `index.html`: a
  line that links `lobby.css`, one that loads `lobby.js`, and `page.js` pointed into that folder.

It builds on the page's element ids and classes, which are not a contract between tower versions: that is why Lobby
carries the page it was checked with, instead of copying each tower's own. To check Lobby on another page, give
`sync.sh` its checkout: `./sync.sh ~/code/the-tower`. Last checked with the tower at v2.115.0-10-gb50880c3d (API 2.197), at its commit b50880c3.

## Recording the demo

`demo/populate.sh` fills a tower sandbox with workers in every state, and `demo/record.mjs` records the walkthrough
with headless Chrome and ffmpeg. From a tower checkout:

```sh
npm run sandbox -- up                                     # prints the sandbox's URL
# add "extensions": { "lobby": { "path": "<this clone>" } } to the sandbox's config.json
npm run -s sandbox -- run sh <this clone>/demo/populate.sh
<this clone>/sync.sh
node <this clone>/demo/record.mjs <the sandbox's URL> /tmp/lobby/lobby-demo.mp4
```
