# Changelog

All notable changes to Sift are documented here. Versions are tagged `vX.Y`.

## [1.16] — 2026-12-24
### Added
- **Browse the folder from a pop-out window.** A floating image has ‹ and › arrows at the
  bottom, with a count (e.g. "2 / 12"), that step to the previous and next image of the folder
  it came from, in the order the folder shows them. The arrows grey out at either end. The window
  keeps its size while you browse, so the arrows stay under your finger. Images on a share or
  root are fetched as you step. Works from the file menu, the viewer's Pop out, and
  `POST /api/popout`.

## [1.15.3] — 2026-10-27
### Fixed
- An update of Sift no longer leaves the local API off until Sift is opened: if it was on,
  it starts again straight after the update.

## [1.15.2] — 2026-10-27
### Fixed
- PhoneAPI's key screen has side margins, and when PhoneAPI already has a key its
  See and Change switches start where that key has them.

## [1.15.1] — 2026-10-27
### Added
- **PhoneAPI handshake.** PhoneAPI's release build can ask for its own key: Sift asks
  "Let PhoneAPI use Sift?" with two switches, both off: **See** (every GET) and **Change**
  (everything else, refused with 403 when off). Allow switches the local API on. A new
  handshake replaces the old key; the key goes when PhoneAPI is uninstalled or is no
  longer its pinned release build. Your own key is untouched.
- Every API answer carries `X-PhoneAPI-Proof` when PhoneAPI sends a challenge, so it can
  tell Sift from another app on port 8802.

## [1.15] — 2026-10-27
### Changed
- **Local API port is now 8802** (was 8791, which PermaFrost also uses). A port you set
  yourself in drawer › Local API is kept.

## [1.14] — 2026-10-27
### Added
- **Local API.** Drawer › Local API: everything Sift does, over HTTP on the phone, for a
  script or an agent (and for PhoneAPI, which pairs agents and holds their permissions).
  Files on every backend (list, stat, download, upload, mkdir, new file, rename, delete,
  properties, disk usage), copy / move / zip / extract as cancellable jobs, connections
  (secrets write-only), bookmarks, Recycle Bin, tabs, open / share / pop-out, settings.
  Off by default; `127.0.0.1` unless network access is switched on; generated key;
  `GET /api/docs` is the full reference. Port 8791.
- **All 17 house palettes**, from drawer › Theme, each with a swatch: Material You (the
  default on a new install), Ocean, Terminal, Trellis, Graphite, Blueprint, Futuristic,
  Neon, SynthWave, White Glow, Silkscreen, Sticky Notes, Amber Terminal, Phosphor Green,
  Phosphor P31, Zoro, Nebula. Saved by name. Upgrading keeps your Ocean or Terminal.
### Changed
- Ocean and Terminal now use the house colours exactly (light forms included).
- The dark mode switch is greyed out for palettes that are one look.
- Navigation-bar icons follow the palette; the active tab and the new-folder button use the
  palette's own text colour (no white on Zoro's green).
### Fixed
- Changing dark mode from outside the drawer could be undone when the screen was rebuilt
  (the switch restored its old state and wrote it back).

## [1.13] — 2026-09-26
### Added
- **The folder you're looking at refreshes itself.** Files copied in or out, renamed or
  deleted — by Sift, another app, or a PC over USB — show up without pull-to-refresh.
  - Local folders are watched (`FileObserver`), so changes land within ~0.3 s; bursts
    such as a large copy are coalesced into one re-list.
  - A light poll backs this up (local 4 s, root 5 s, network shares 10 s), since writes
    that bypass the FUSE layer raise no event and remote backends have nothing to watch.
  - Only changed rows update: scroll position, thumbnails and the current selection are
    kept, and selected items that vanished are dropped. Only the visible tab watches;
    other tabs catch up the moment you switch to them or return to the app.

## [1.12] — 2026-08-29
### Added
- **Pop out an image into a floating window.** "Pop out" on any image — in the
  per-file ⋮ menu, or from the toolbar of the built-in viewer — puts it in a
  resizable window that floats over Sift *and over other apps*. Drag it by its
  title bar, resize it from the corner grip, pinch-zoom and pan inside it as in
  the full viewer. Up to six at once, so you can compare images side by side
  while you keep browsing.
  - Needs the per-app **"Display over other apps"** permission; Sift explains why
    and opens the settings screen rather than failing silently.
  - The windows outlive the screen that opened them, so they are held by a
    foreground service. Its ongoing notification carries **Close all**; each
    window also has its own ×. Closing the last one stops the service.
  - The window takes the image's own aspect ratio once the bitmap is decoded, and
    is kept inside the usable screen area on drag, resize and rotation.
  - Images on a network share or the root backend are staged to the per-file
    cache directory first, exactly as every other path that needs a real file.

## [1.11] — 2026-08-03
### Fixed
- Opening audio or video from a network share or the root backend no longer hands
  the player unrelated files as its "folder". Remote files are downloaded to the
  cache before being handed over, and the folder passed as `ClipData` in 1.10 was
  read from that cache directory — so every file opened earlier looked like a
  sibling. Each remote file is now staged into its own directory, keyed by its
  filesystem and path, and the sibling scan skips cache-staged files outright.
  Such files now play as a single item, which is the correct answer for a folder
  whose other files have not been downloaded.
- As a consequence, two shares holding a file of the same name no longer overwrite
  each other's cached copy.

## [1.10] — 2026-08-03
### Added
- Opening audio or video now hands the player the rest of the folder as intent
  `ClipData`, so its next/previous can move through the folder. The read grant
  on the intent covers every item, so this works for folders the system media
  index can't see — anything under a `.nomedia`, or files copied in since the
  last scan — and needs no media permission in the receiving app. Attached only
  for folders with 2–500 items of the same kind.

## [1.9] — 2026-08-02
### Added
- Opening indexed local media now hands the external player a
  `content://media/external/<type>/media/<id>` (MediaStore) URI instead of a
  private FileProvider URI, so players can resolve the file by id and reliably
  queue the whole containing folder. Non-indexed, remote, and non-media files
  fall back to the FileProvider URI as before.
- `.ts` / `.m2ts` / `.mts` now report `video/mp2t` so video players' `video/*`
  intent filters recognize MPEG-TS files.

## [1.8] — 2026-08-02
### Fixed
- Audio/video opened from Sift no longer keeps playing in the background until
  Sift is force-closed. External apps are now launched in their own task
  (`FLAG_ACTIVITY_NEW_TASK`), so the player gets its own Recents entry and is
  closed independently of Sift.

## [1.7] — 2026-07-25
### Fixed
- Word wrap in the text editor (it never actually wrapped).

## [1.6] — 2026-07-24
### Changed
- Text editor overhaul: save on any backend (writes back to remote shares),
  find, word-wrap toggle, and "Open as text" to force any file into the editor.

## [1.5] — 2026-07-17
### Changed
- Dark-mode top bar is now black; fixed the DrawerLayout status-bar scrim.

## [1.4] — 2026-07-17
### Added
- Disk usage view with a storage bar.
### Changed
- Darkened the dark-mode top bar.

## [1.3] — 2026-07-17
### Docs
- Documented that contributors must supply their own signing keystore.

## [1.2] — 2026-07-17
### Added
- FTP and FTPS support (Apache Commons Net); FTPS is explicit TLS.

## [1.1] — 2026-07-16
### Added
- Persist last-used sort across tabs and app launches.
### Fixed
- Opened location now focuses correctly when launched from the home page.

## [1.0]
- Initial release: tabbed file explorer with local, root, SMB and SFTP backends,
  image/text viewers, multi-select file operations, and cross-backend copy/move.
