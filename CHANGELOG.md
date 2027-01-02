# Changelog

What changed in each release of Lobby, newest first. Versions follow `VERSION` and are tagged `v<version>`; each
tag's message carries its section below. Before 1.0, a minor version adds something you can see or set, and a patch
fixes or polishes what is there.

## [Unreleased]

## [0.14.0] - 2027-01-02

### Changed
- Lobby now runs the tower's page as of v2.131.0 (commit 7a5c7bdd), so it needs a tower at API 2.205 or newer within
  2.x (v2.124.0 and later). On an older tower the tower refuses it and `tower extensions` says why; Lobby 0.13.0 still
  runs there.
- A worker is headed by its title, on its card and in its header, with its callsign small under it: the title an
  extension or you set, else the first line of its first prompt.
- The inbox follows the tower's own list of what you dismissed and saw, so it is the same on every device. A finished
  worker leaves it once you open that worker, anywhere.
- **Snooze**, beside a worker's status, keeps its answers out of the inbox for an hour, for three, until tomorrow
  morning or until it needs you. Pressing it again wakes the worker.
- The new worker's form is a prompt box with a button for each choice under it: floor, worktree, model, callsign.
- A working worker's ⋯ menu can stop its turn, and the buttons in a worker's header are icons.
- A worker's Brief is a stream of messages, as Messages draws them, in place of Lobby's bubbles: who wrote, when, and
  the words under it. **Everything** or **Messages**, at its top, picks whether it shows the tool calls too.
- On fliptaboada/the-tower, a web link clicked in a worker's terminal still opens as the worker's web page, but its tab
  in the worker's row is now the tower's to draw, not Lobby's.
- A new shell offers the open worker's directory first, and the dock says which key opens one there.
- The command palette lists what the open worker showed.
- A right-click on a kept item, or on a collection, opens its menu. A document has one too, from the ⋯ beside its name,
  and so does each message in Messages, with Copy as Markdown.
- In a narrow window, a dialog that fills the screen keeps its foot above the on-screen keyboard.
- Settings → Layout picks the tab a worker opens on: Terminal, Brief or the last one used.
- An extension can colour a worker: its title, or a wash over its card.
- Menus show an icon beside each action. In a worker's ⋯ menu, a pin at the end of a row keeps that action on the
  worker's header or card. An action's hint shows beside the menu as you point at it; Settings → Layout → Menus puts the
  hints under each row, or hides them.
- An extension can add its own buttons beside Attach wherever you write: to a worker, in Messages, in a document's notes
  and in the new worker's form.
- On a tower from v2.130.0, a document's or a kept item's menu has **Open with**: the view its type opens in from then
  on, in every page of the tower.
- On a tower from v2.128.0, a worker's Reviews tab is a round of messages, with whether the work can land at its top.
- Opening a past worker's link says which worker is being looked up, and an edit of the page's layout in the config
  shows without a reload.

### Fixed
- The Inbox choice in Settings → Layout stays under the sidebar's sections. It jumped to the end of the tab as soon as
  a worker's state changed while Settings was open.

## [0.13.0] - 2026-12-22

### Changed
- Lobby now runs the tower's page as of v2.88.0 (commit 1de4eb92), so it needs a tower at API 2.130 or newer within
  2.x (v2.83.0 and later). On an older tower the tower refuses it and `tower extensions` says why; Lobby 0.12.1 still
  runs there.
- A stopped worker's Resume is an icon at the end of its card's name row, beside the ⋯, shown while you point at the
  card. It no longer covers the worker's status, time and last words, and the card keeps its height. Let go is in the
  card's ⋯ menu.
- New from the tower's v2.82 to v2.88 pages: opening a worker or a view keeps the one you were on drawn until the new
  one is ready, so the main pane no longer shows it empty in between.
- What extensions ask of you is called "requests" in the counts, and a few tips and messages use plainer words.

## [0.12.1] - 2026-12-21

### Fixed
- The sidebar draws no lines between floors: the floors are set apart by their spacing and their heads.

## [0.12.0] - 2026-12-21

### Changed
- Lobby now runs the tower's page as of v2.81.1 (commit d255b92c), so it needs a tower at API 2.119 or newer within
  2.x (v2.81.1 and later). On an older tower the tower refuses it and `tower extensions` says why; Lobby 0.11.0 still
  runs there.
- New from the tower's v2.72 to v2.78 pages: the rail, a column on the window's left edge that switches between
  Floors, the surfaces extensions add (Messages) and the tower's other renderers, each framed over the sidebar and
  the main pane. The renderers' links leave the sidebar's foot for it.
- New from the tower's v2.79 to v2.81 pages: Lobby hosts its own rail. Messages and the other renderers open inside
  Lobby, not in the stock page, and the stock page is one entry among them. A renderer opened from the rail takes
  the whole window right of it, shells dock included, and asking for a shell brings you back to Floors. A worker's
  row drops the mark before what it said, and a prompt it hasn't started on reads "Prompt:" first, in muted text
  (the inbox shows the same words).
- The rail stands on the window's chrome, as the sidebar does, and the open entry is a raised tile, as a segmented
  control draws its choice. Floors' count of waits takes the colour of the loudest wait, as the inbox's count does.
  The Lobby theme for the tower's own page draws the rail the same way.
- On the rail, Lobby goes by its name and a door of its own, not the page's plain glyph.

## [0.11.0] - 2026-12-19

### Changed
- Lobby now runs the tower's v2.71.0 page, so it needs a tower at API 2.102 or newer within 2.x (v2.71.0 and later).
  On an older tower the tower refuses it and `tower extensions` says why; Lobby 0.10.0 still runs there.
- New from the tower's v2.45 to v2.71 pages: a worker waiting on you is answered in its Brief. The banner over its
  tabs says what it asks, a question or a plan (not the tool it asks with), has an **Open Brief** button, and steps
  aside while the Brief or the terminal is showing. The same words are on its row in the sidebar.
- Drafts aren't part of the page any more, but of the drafts extension. The palette lists any kept item, and the New
  worker form opens on whatever you start it from, with that item's text as its first prompt.
- The "read now" line under each command's rate limits is drawn by the quota extension, and it's gone when nothing
  is drawn there.
- A dialog about one worker names it in its title, such as "Export NOVA-03" for the Brief's export.

### Fixed
- An open Worktrees or Tidy well under a floor shows its heading once again, not twice: the page had renamed the
  heading Lobby hides.

## [0.10.0] - 2026-12-14

### Added
- Lobby's look as a theme for the tower's own page, beside the Lobby renderer: pick **Lobby** in the page's Settings
  (Appearance → Theme), or set `renderers.page.theme` to `lobby/lobby` for every screen. It brings the palette, the
  type, the inset main pane, quiet floor signs, white worker cards, the popovers, the graphite terminal and the
  GitHub-style diffs to the stock page. The inbox, floor menus and the other parts `lobby.js` adds stay in the
  renderer only.

## [0.9.0] - 2026-12-12

### Changed
- Lobby now runs the tower's v2.44.0 page, so it needs a tower at API 2.81 or newer within 2.x (v2.44.0 and later).
  On an older tower the tower refuses it and `tower extensions` says why; Lobby 0.8.1 still runs there.
- New from the tower's v2.39 to v2.44 pages: going back to a worker by its row (in the sidebar or the inbox) opens
  the tab you left it on, instead of its default one. Going to the next worker waiting on you (⌥J or N) or clicking
  a notification opens that worker's terminal while it is running, where you answer it, whatever tab it was on.

## [0.8.1] - 2026-12-08

### Fixed
- A crew's drag grip shows on its lead's card again, in the lamp's place while the card is pointed at, rather than
  hanging off the card's top-left corner.

## [0.8.0] - 2026-12-08

### Changed
- Lobby now runs the tower's v2.38.1 page, so it needs a tower at API 2.79 or newer within 2.x (v2.38.0 and later).
  On an older tower the tower refuses it and `tower extensions` says why; Lobby 0.7.0 still runs there.
- New from the tower's v2.36 to v2.38 pages: a worker's tabs leave out the new Shown list, since each document it
  showed is already a tab of its own, and a draft's Start session opens the New worker form through the drafts
  extension, which says why when the draft can't be opened.

## [0.7.0] - 2026-12-08

### Changed
- In Tower.app, each web page opened from a worker's terminal is a tab of its own in the worker's tabs, after its
  shown files, named after the page, with × closing it, in place of one Web tab listing them. This needs the tower
  with per-page tabs; on a tower that still has the Web tab, Lobby keeps it.

### Fixed
- In Tower.app, while a web page is in view in the main pane, tooltips there stand above their buttons, off the page,
  so the page no longer flickers as a tooltip shows. A menu or dialog open over the page still shows it as a picture,
  and a page kept under another tab is left alone.

## [0.6.3] - 2026-12-08

### Fixed
- A crew's tree is one clean line again: each hire hangs from a single trunk by one rounded elbow, instead of a
  bracket the height of its card beside each one.

## [0.6.2] - 2026-12-07

### Fixed
- In Tower.app, a tooltip over a worker's Web tab no longer makes the page jump: its picture fills the same place as
  the page, without a border showing around it.

## [0.6.1] - 2026-12-07

### Fixed
- In Tower.app, tooltips, menus and dialogs open over a worker's Web tab show over the page instead of behind it: the
  page shows as a picture while one is open, as on the tower's own page.

## [0.6.0] - 2026-12-07

### Changed
- In Tower.app, a web link clicked in a worker's terminal opens in that worker's Web tab, as on the tower's own page,
  instead of as a loose tab in the dock. This needs a tower with worker web pages (API 2.77). On an older tower,
  outside Tower.app, and in shells and jobs, a link opens a browser tab as before, and Lobby still runs on any tower
  at API 2.76 or newer within 2.x.

## [0.5.0] - 2026-12-03

### Changed
- Lobby now runs the tower's v2.35.0 page, so it needs a tower at API 2.76 or newer within 2.x (v2.35.0 and later).
  On an older tower the tower refuses it and `tower extensions` says why; Lobby 0.4.0 still runs there.
- Settings open as the tower's settings dialog, in tabs (Appearance, Accessibility, Alerts, Layout, Extensions), from
  the gear or ⌘K Settings…. The Inbox setting (Open, Folded or Off) is on the Layout tab, under the sidebar's sections.
- A light/dark button in the sidebar's header flips the scheme for this browser.
- The sidebar's foot folds the config path and the renderers under the page's own "config · renderers" button; Lobby's
  version sits just before it, on the Extensions line, and shows whether the fold is open or not.
- In a worker's header, the callsign copies on a press too, as the branch's copy button already did.
- New from the tower's v2.20.0 page: drag the sidebar's edge to make it wider or narrower (double-click it for its
  usual width), and drag the line above the shells to change their height. Each viewer's sizes are kept.
- The rate limits and the new-shell picker open as the tower's own popovers, styled as Lobby's menu-bar popovers were.
- New from the tower's v2.23.0 and v2.24.0 pages: a worker's Brief shows each conversation whole, every message as a
  bubble headed by its callsign, with an "N new" button while you read above its end. A markdown file a worker shows
  opens in a tab of its own with a toolbar (Contents, where the column sits, Copy); the sides of its contents and
  section actions are under Settings > Layout > Documents. Drafts are written in a markdown editor that formats a
  selection and offers blocks on /.
- New from the tower's v2.25.0 to v2.26.2 pages: ⌥W lets a stranded worker go, as it sends a running one home, and
  the Resume on the "Sent … home" toast resumes the worker that was sent home. In the markdown editor, N, ? and Escape
  type instead of jumping to the next waiting worker, opening the keys sheet or closing the editor, and the toolbar
  opens above where the selection starts.
- New from the tower's v2.27.0 and v2.28.0 pages: on a phone-sized touch screen, Lobby offers the tower's phone view
  once (Open the phone view, or close the offer). The page takes the board as changes rather than whole, keeps a
  resumed worker's earlier sessions in its Brief only while their fold is open, and rewrites its clock only where
  the words changed, so a busy tower costs the page less. "N new" in the Brief now counts on a resumed worker too.
- New from the tower's v2.29.0 to v2.35.0 pages: what an extension offers on a document's section (narrate's
  Listen, for one) opens from a ⋯ level with each heading, sub-headings included, instead of a column beside the
  document. A file an archived worker showed opens as a tab of that worker. A worker's chat offers its terminal only
  where the page can open one.

## [0.4.0] - 2026-11-27

### Changed
- A tower update no longer changes or breaks Lobby. Lobby now carries the tower's page it was checked with (the
  tower's v2.19.0 page, in `page/`) instead of copying whichever page your tower has, so everyone runs the same page,
  on any tower from v2.19.0 (API 2.41) within 2.x. Upstream's newest page changes reach Lobby with its next release,
  once the nightly check has passed on them.
- Lobby needs a tower at API 2.41 or newer within 2.x. On an older tower, or a new major, the tower refuses it and
  `tower extensions` says why, instead of serving a page that could break. Lobby 0.3.7 still runs on older towers.
- `./sync.sh` no longer needs a running tower, and leaves `out/` as it was when a build fails.

## [0.3.7] - 2026-11-27

### Fixed
- On the tower from v2.18.0, whose sidebar opens Stats and extensions' views from a row of entries above the floors,
  the page draws again: Lobby used to take that row out, and the page, which now fills it, stopped before drawing the
  floors. The row stays, hidden; the brand's chart opens the tower's Stats in the main pane, lit while they show, and
  a second press closes them; the grid icon opens the row's other entries, such as the Learning center.
- The tower's own "Waiting on you" section, new in v2.18.0, gives way to Lobby's inbox while the inbox shows, so the
  waits aren't listed twice. Older towers get the same Lobby as before.

## [0.3.6] - 2026-11-26

### Fixed
- A worker's terminal no longer cuts off the last letter at its right edge: Lobby's slightly tighter letter spacing
  no longer reaches the terminal, so each line fits the pane it is drawn in.

## [0.3.5] - 2026-11-25

### Fixed
- A worker's ⋯ is no longer hidden under Resume and Let go: while a card that can be resumed is pointed at, the ⋯ is
  the floating toolbar's last button, past a hairline, so its menu is one click away again.
- The ⋯ on a worker's card shows only while the card is pointed at or focused (or its menu is open), as a quiet glyph
  that no longer makes the card's name row taller.

## [0.3.4] - 2026-11-24

### Fixed
- On the tower from v2.17.0 (API 2.31), which puts its page's CSS in cascade layers: a floor's name sits on the
  sidebar again instead of a white box, each worker's new ⋯ is a quiet glyph rather than a framed button, and the
  status words on the workers' cards keep their colours. Older towers get the same Lobby as before.

## [0.3.3] - 2026-11-20

### Fixed
- An extension's sidebar tab, such as the Artifacts gallery's, shows again: as a grid icon in the brand, next to
  Stats, lit while its view is open, and pressed again to close it. It used to land, hidden, in the Stats pane's
  header. With more than one such tab, the icon opens a menu of them.

## [0.3.2] - 2026-11-19

### Fixed
- In a crew, a hire working on another floor hangs from the trunk like the others: its elbow turns into the chip's
  middle, and the trunk no longer jogs sideways past it.

## [0.3.1] - 2026-11-19

### Fixed
- On the tower from v2.14.0-12 (API 2.20): a floor's draft and + buttons show only on hover again, a folded floor's
  + holds the right edge again, and the floor keeps one ⋯, Lobby's, where the page now draws its own beside it. A
  right-click on a floor's name opens Lobby's menu alone.
- Closing a floor's menu with Esc or Tab no longer throws a page error on the newer tower.

## [0.3.0] - 2026-11-18

### Changed
- Lobby installs as a tower extension: `extensions.lobby.path` in the config, pointing at the clone, in place of
  `renderers.lobby` with the path of `out/`. It needs a tower from 2.13, and `./sync.sh` still builds the page.

### Fixed
- A hire's callsign in a crew stays on one line (`ODIN-18`, not `ODIN-` over `18`); the floor and status beside it
  ellipsize instead.

## [0.2.4] - 2026-11-18

### Changed
- The tower's new Extensions entry, apart from the rate limits now, sits in Lobby's foot as one quiet line above
  "Config and renderers": its lamp under the fold's ›, one hairline over both, nothing pushed apart when the floors
  are few.
- The Extensions view drops its grey box: each extension is a card on the pane, like the workers, with the colour
  bar kept for the ones that need a look.

## [0.2.3] - 2026-11-17

### Fixed
- After a tower update and `./sync.sh`, Tower.app loads the new page on a reload. It used to keep the page it had
  already loaded, so it could show the inbox and no floors until it was quit and opened again.

## [0.2.2] - 2026-11-17

### Changed
- A floor's ⋯ menu no longer offers Messages: the tower no longer has Comms, so the item could never show.

### Fixed
- A card that grew for its subagents shrinks back quickly once they end: an ended subagent dims and stays a
  moment, then its row folds away in under half a second instead of crawling shut over two.

## [0.2.1] - 2026-11-17

### Changed
- The glance row (the counts and the usage chip) keeps to one line. Short of room, the chips' words go one at a time,
  quiet first and "waiting" last, leaving each dot and number; a chip's tip still names it.
- The waits' pill says "waiting" rather than "waiting on you".

### Fixed
- The inbox head's chevron sits level with its title, folded or open.

## [0.2.0] - 2026-11-17

### Added
- The inbox keeps to about four rows and scrolls the rest, so the floors keep their room. Its head folds it to its
  count.
- **Inbox: Open, Folded or Off** in Settings. Off gives the count back to the glance row's pill.
- `renderers.lobby.settings.inbox` in the config (`"open"`, `"folded"` or `"off"`) sets the default until a viewer
  picks in Settings.

### Fixed
- The floor menu opens on a tower whose board carries no messages (#1, thanks @RegiByte).

## [0.1.0] - 2026-11-17

### Added
- Lobby: a calm, macOS-style page for the tower. The "Waiting on you" inbox, quiet floors, one ⋯ menu per floor, a
  cleaner worker header, stats in the main pane, GitHub-style diffs and a graphite terminal.
- Lobby's version at the foot of the sidebar, which copies a line for a bug report.
- The MIT license.

[Unreleased]: https://github.com/fliptaboada/tower-renderer-lobby/compare/v0.14.0...HEAD
[0.14.0]: https://github.com/fliptaboada/tower-renderer-lobby/compare/v0.13.0...v0.14.0
[0.13.0]: https://github.com/fliptaboada/tower-renderer-lobby/compare/v0.12.1...v0.13.0
[0.12.1]: https://github.com/fliptaboada/tower-renderer-lobby/releases/tag/v0.12.1
[0.10.0]: https://github.com/fliptaboada/tower-renderer-lobby/compare/v0.9.0...v0.10.0
[0.9.0]: https://github.com/fliptaboada/tower-renderer-lobby/compare/v0.8.1...v0.9.0
[0.8.1]: https://github.com/fliptaboada/tower-renderer-lobby/compare/v0.8.0...v0.8.1
[0.8.0]: https://github.com/fliptaboada/tower-renderer-lobby/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/fliptaboada/tower-renderer-lobby/compare/v0.6.3...v0.7.0
[0.6.3]: https://github.com/fliptaboada/tower-renderer-lobby/compare/v0.6.2...v0.6.3
[0.6.2]: https://github.com/fliptaboada/tower-renderer-lobby/compare/v0.6.1...v0.6.2
[0.6.1]: https://github.com/fliptaboada/tower-renderer-lobby/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/fliptaboada/tower-renderer-lobby/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/fliptaboada/tower-renderer-lobby/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/fliptaboada/tower-renderer-lobby/compare/v0.3.7...v0.4.0
[0.3.7]: https://github.com/fliptaboada/tower-renderer-lobby/compare/v0.3.6...v0.3.7
[0.3.6]: https://github.com/fliptaboada/tower-renderer-lobby/compare/v0.3.5...v0.3.6
[0.3.5]: https://github.com/fliptaboada/tower-renderer-lobby/compare/v0.3.4...v0.3.5
[0.3.4]: https://github.com/fliptaboada/tower-renderer-lobby/compare/v0.3.3...v0.3.4
[0.3.3]: https://github.com/fliptaboada/tower-renderer-lobby/compare/v0.3.2...v0.3.3
[0.3.2]: https://github.com/fliptaboada/tower-renderer-lobby/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/fliptaboada/tower-renderer-lobby/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/fliptaboada/tower-renderer-lobby/compare/v0.2.4...v0.3.0
[0.2.4]: https://github.com/fliptaboada/tower-renderer-lobby/compare/v0.2.3...v0.2.4
[0.2.3]: https://github.com/fliptaboada/tower-renderer-lobby/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/fliptaboada/tower-renderer-lobby/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/fliptaboada/tower-renderer-lobby/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/fliptaboada/tower-renderer-lobby/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/fliptaboada/tower-renderer-lobby/releases/tag/v0.1.0
