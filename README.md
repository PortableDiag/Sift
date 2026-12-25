# Sift — File Explorer

A fast, sleek, tab-based file manager for Android with first-class support for
local storage, **root**, and **network shares (SMB & SFTP/SSH)** — built so you
can keep two or more locations open at once and copy/move between them without
the cramped split-screen dance.

## The tab model (the headline feature)
- Each tab is an independent browser at its own location.
- **Swipe right past the right-most tab to open a new tab.** The new-tab page is
  a launcher (internal storage, SD card, root, saved network shares, add new).
- **Swipe left/right between existing tabs** to jump between locations. Copy in
  one, swipe, paste in the next.
- Tap a tab chip to jump to it; tap **×** to close it; tap **+** for a new tab.

## Storage backends
All behind one uniform engine, so every feature works everywhere:
- **Internal storage / SD card** — standard files (asks for *All files access*).
- **Root (`/`)** — whole-device access via `su` (rooted devices only).
- **SMB / CIFS** — SMB2/3 via jcifs-ng. Guest or credentialed.
- **SFTP / SSH** — via JSch. Password or private-key auth.
- **FTP / FTPS** — via Apache Commons Net. Anonymous or credentialed;
  FTPS is explicit TLS (data channel encrypted, accepts self-signed certs).

Saved connections are stored in **AES-256 EncryptedSharedPreferences** — your
credentials are never written to disk in plaintext.

## Features
- List **and** grid views, per-tab.
- **Image & video thumbnails**, and **folder previews** — a 2×2 collage of the
  images inside a folder, rendered on its tile.
- **Pop-out image windows** — "Pop out" any image (per-file ⋮ menu, or the viewer's
  toolbar) into a resizable window that floats over Sift *and over other apps*.
  Drag by the title bar, resize from the corner grip, pinch-zoom inside. Up to six
  at once, so two images can sit side by side while you keep browsing. Needs the
  per-app "Display over other apps" permission; a foreground-service notification
  offers **Close all**, and each window has its own ×. Arrows along the bottom step
  to the previous / next image of the same folder.
- Built-in **image viewer** (pinch-zoom / double-tap / pan) and **text viewer/editor**
  — edit and save on **any** backend (writes back to remote shares), find, word-wrap
  toggle, copy-all, and **"Open as text"** to force any file into the editor.
- Multi-select: **copy, move (cut), delete, share, rename, compress to ZIP,
  extract ZIP, copy path, properties** (with recursive folder-size calc).
- Cross-backend operations with progress + cancel (e.g. SFTP → SMB copy streams
  straight through; same-backend moves are server-side/instant).
- **Open with** any installed app (with a remembered default per file type).
  Handoffs launch in their **own task** — a media player gets its own Recents
  entry and is closed independently of Sift, so audio/video never lingers in the
  background. Indexed local media is handed off via a **MediaStore URI**, and
  audio/video handoffs also carry **the rest of the folder as `ClipData`** — so
  the player's next/previous can move through the folder even when the system
  media index can't see it (e.g. under a `.nomedia`), with no media permission
  needed on its side. Files opened from a network share or root are downloaded to
  a private per-file cache directory first, so they are handed over as a single
  item — the folder they came from isn't local to offer.
- Sort by name / size / date / type, folders-first, show/hide hidden files.
- **Live folder view** — files copied in, moved, renamed or deleted (by Sift, another
  app, or a PC over USB) appear without refreshing. Local folders update instantly via
  a filesystem watch; root and network folders are re-checked every 5–10 s while visible.
- Breadcrumb path bar, in-folder search, pull-to-refresh.
- **All 17 house palettes** — drawer › Theme: Material You (wallpaper colours, the
  default), Ocean, Terminal, Trellis, Graphite, Blueprint, Futuristic, Neon, SynthWave,
  White Glow, Silkscreen, Sticky Notes, Amber Terminal, Phosphor Green, Phosphor P31, Zoro,
  Nebula. Material You, Ocean and Terminal follow the Dark mode switch; the rest are one
  look each. The mono palettes set every font in monospace. Material 3, edge-to-edge,
  status/navigation-bar icons follow the palette.
- **Local API** — everything above, over HTTP on the phone (below).

## The local API
**Sift can be driven by a script or an agent.** Drawer › **Local API** › switch it on; Sift
generates a key and shows the address. Off until you turn it on.

```bash
adb forward tcp:8802 tcp:8802                       # from a computer
curl -s -H "X-API-Key: $KEY" 127.0.0.1:8802/api/docs           # the full reference
curl -s -H "X-API-Key: $KEY" "127.0.0.1:8802/api/files?path=/storage/emulated/0/Download&sort=date&desc=1"
curl -s -H "X-API-Key: $KEY" -T song.mp3 "127.0.0.1:8802/api/files/content?path=/storage/emulated/0/Music/song.mp3"
curl -s -H "X-API-Key: $KEY" -d '{"fs":"<nas-id>","paths":["smb://nas/media/a.mkv"],"dest":"/storage/emulated/0/Movies","dest_fs":"local","wait":true}' 127.0.0.1:8802/api/files/copy
curl -s -H "X-API-Key: $KEY" -X PATCH -d '{"palette":"Zoro"}' 127.0.0.1:8802/api/settings
```

| | |
|---|---|
| **Files** | list (sort, hidden, filter, paging), stat, download, upload, new folder / file, rename, delete (honours the Recycle Bin), properties, disk usage — on local, root and every saved connection |
| **Jobs** | copy, move, zip, extract across any two backends; progress and cancel, or `"wait": true` |
| **Connections** | list, add, edit, delete SMB / SFTP / FTP / FTPS — passwords and keys are write-only |
| **Bookmarks · Recycle Bin** | list, add, remove; list, restore, delete forever, empty |
| **Screen** | open, navigate, switch and close tabs; open a file as a tap would (or Open with… / Open as text); share sheet; pop-out window |
| **Settings** | palette, dark mode, Recycle Bin, default sort; the house palette list; forget an "always open with" app |

- **Bound to `127.0.0.1`** unless *Allow access from the network* is on, which says what it
  changes. **The key is generated**, compared in constant time; *New key* revokes the old one.
  Everything but `GET /api/health` without it is a `401`.
- Runs in its own foreground service whose notification names the address and has **Stop**;
  comes back after a reboot only if it was on.
- **It is a second pair of hands, not new features**: every route goes through the same code
  the screens use. Open and share need Sift on screen — Android drops a window from an app
  that isn't — so off screen they answer `409` saying so, never a silent `200`.
- `GET /api/docs` serves the whole reference, so an agent needs the port and the key, nothing
  else. PhoneAPI uses this as Sift's provider interface.

## Build
Requirements: JDK 17, Android SDK (platform 35, build-tools 34.0.0).

```bash
export JAVA_HOME=/path/to/jdk-17
export ANDROID_HOME=/path/to/android-sdk
./gradlew :app:assembleRelease
# -> app/build/outputs/apk/release/app-release.apk
```

### Palettes
`res/values*/palettes.xml` and `util/Palettes.java` are generated from the house palettes
(ProjectForge `palettes.toml`). When they change, `pf gate` says so; regenerate with
`python3 tools/palettes.py`, then `pf palette apply . --done`.

### Signing
Release builds are signed with credentials read from `keystore.properties` at the
project root. **This file and the keystore are not committed** — you supply your own.

1. Generate a keystore (one-time):
   ```bash
   keytool -genkeypair -v -keystore sift-release.jks -alias sift \
     -keyalg RSA -keysize 2048 -validity 10000
   ```
2. Create `keystore.properties` next to `build.gradle`:
   ```properties
   storeFile=sift-release.jks
   storePassword=yourStorePassword
   keyAlias=sift
   keyPassword=yourKeyPassword
   ```

Both are gitignored. If `keystore.properties` is absent the release build is left
unsigned rather than failing, so the project still builds without it.

- `minSdk` 26, `targetSdk` 35, package `com.sift.explorer`.
- Libraries: jcifs-ng (SMB), JSch/mwiede (SFTP), Commons Net (FTP/FTPS),
  Glide (thumbnails), AndroidX Security (encrypted credential store),
  Material 3, ViewPager2.
