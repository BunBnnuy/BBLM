# Changelog

All notable changes to BB's LibMan are documented here.

This project adheres to [Semantic Versioning](https://semver.org/).

---

## [Unreleased]

---

## [1.8.2] — 2026-12-31

### Fixed

- **Download R-18 BOOTH items from a link** — when BOOTH showed its age confirmation page for an adult item, the hidden download window found no download link and reported *"No Booth download link was found"*. BB's LibMan now confirms the age gate once (same as clicking **Yes**) and reads the download links after the page reloads. This works from the desktop app, the web library, and Booth Free Items.

---

## [1.8.1] — 2026-12-16

### Changed

- **External downloads no longer click Download automatically** — BB's LibMan keeps the automatic password entry on the workupload password page, but you click **Download** in the window yourself. Ad overlays are no longer dismissed automatically. The window still minimizes when a download starts and closes it when every file is done.

---

## [1.8.0] — 2026-11-24

### Added

- **Install the browser companion from Settings** — **Settings → Integrations → Browser Companion (Tampermonkey)** serves the userscript from a temporary loopback address and opens the Tampermonkey install page. **Copy Script** is a fallback. Tampermonkey always asks for one confirmation click.
- **Free BOOTH items in the browser** — the companion script adds a **Download with BB's LibMan** button to free BOOTH items and sends the item through the registered `booth-library-manager://` handler.
- **Forum downloads from pixeldrain and workupload** — the separate forum helper sends the download link and the BOOTH item link over `bunslm://external`. Pixeldrain downloads directly; workupload and Cloudflare-protected forum hidelinks open a window. Files are linked to the BOOTH asset and appended when it already exists.
- **Archive passwords from the forum** — the forum helper reads an English password label from the topic post (`PW:`, `Password:`, `Pass =`, `PWD -`, `Archive password:`, `Passcode:`), sends it with the download, fills it on the workupload password page, and presses Confirm. BBLM saves it in `meta.json` as `archivePassword`, shows a 🔑 badge on the card (click to copy), and adds the field to the asset window. Lines such as "if the password is wrong" are ignored.
- **The external download window runs itself** — BBLM clicks Download, closes ad overlays that block the page and tries again, minimizes the window when the download starts, and closes it when every file is done. If no download starts within 10 seconds, the window comes back to the front.

---

## [1.7.1] — 2026-10-28

### Added

- **Unlock from the page** — when the server has a token, the top bar shows **🔒 Unlock**. Enter the token once and this tab keeps it; **Lock this tab again** removes it. `?token=YOUR_TOKEN` still works.
- Free Items in the browser shows a lock notice with an Unlock button when the token is missing, instead of an empty list.

### Changed

- **The web library opens without the token** — the library view (assets, thumbnails, tags, search, filters) is public. Downloads, Booth Free Items, malware scan answers, Settings and every other change need the access token.
- Settings in the browser is behind the token. Without it, it answers with a small token form.
- **The search bar is much faster** — typing filters the list already in memory instead of reloading the whole library from disk for each key. A large library no longer lags while you type.
- **Start-up is faster** — the library index no longer carries the malware scanner logs (7.7 MB → 1.6 MB in a 468-item library), a translated title no longer forces a full library rescan, and the Booth item list is read only when the Booth database changes.
- The malware scan report loads the scanner log from the item only when you press **Copy**.
- An unknown or malformed static path is now a 404 instead of a file from the app folder.

### Fixed

- **Free Items grid cards keep their size** — a single row of cards no longer stretches to the full height of the panel.
- **Free Items pagination follows a running scan** — when a new free item pushed the list over the page limit, the bar stayed on page 1 with the old count until the tab was reopened.

---

## [1.7.0] — 2026-10-26

### Added

- **Booth link downloads from the web library** — the browser page now has a "Download from Booth" bar. Paste a Booth item link and press Download: the desktop app opens the item page with your saved Booth session, finds the Booth Library Manager download link, queues the file, and the page shows the queue state and download progress. Every variation of the item is queued. Booth download links are accepted too.
- **Free Items download from the web** — the Download buttons in the Booth Free Items tab now work in the browser. They use the same path as the desktop: the link goes to the desktop app, which opens it with your saved Booth session and catches the Booth Library Manager redirect. The row shows "Queued", the download percent, and "Downloaded". The desktop app must be running.
- **Download request state** — the web page follows the request from "Reading the Booth page" to "Queued", "Downloading …%", and "Done", and shows the reason when a download fails.

### Changed

- Downloads started from the browser queue in the desktop app. At most five can wait at once, and an unfinished request expires after 15 minutes.
- The Remote Access settings explain the browser download bar.
- Booth downloads are refused when the desktop app is not running and report that Remote Access must be on.

### Fixed

- **"Mark as unsafe" is now saved in the web library** — answering the malware scan popup in a browser writes the answer to the item, the same way the desktop app does. The popup no longer comes back each time you open the web library, and Critical items still cannot be marked safe.

---

## [1.6.1] — 2026-10-23

### Added

- **Web library view** — open your library in a browser on the same network. The page shows your assets, tags, thumbnails, and translated titles. Delete, import, and other file actions stay in the desktop app.
- **Remote Access settings** — a new Settings > Integrations section turns the web server on or off. It has a configurable port (default 47823), an optional access token, the current addresses, and an Open in Browser button.

### Changed

- The web server is off by default and starts without a window. The desktop app starts it only when the setting is on.
- The server reports a clear message when its port is already in use.
- Save Settings applies a new port or token and restarts the server with the new values.

### Security

- API routes require the access token when you set one. The server is off until you turn it on.

---

## [1.6.0] — 2026-09-11

### Added

- **English title translations** — an optional Settings control translates Japanese library titles through MyMemory. Original titles are kept, and saved translations are reused across items and app restarts. Search accepts original and displayed titles, and alphabetical sorting uses the displayed title.
- **Background translation queue** — titles are processed one at a time in a worker thread. A local daily character budget, title length limit, and saved retry delays limit requests. The footer shows the active title or the next retry time.

### Changed

- Settings now has General, Integrations, Safety, and About tabs. The layout adapts to the window width, and the Back and Save controls stay visible while the content scrolls.
- Settings tabs support the arrow, Home, and End keys. Press Escape to return to the library.
- Completed translations update visible card titles without reloading the library or its thumbnails. Hover over a title to see the original name.

### Security

- Updated compatible dependencies, including Electron, Sharp, js-yaml, and the build tools, to resolve the issues reported by the dependency audit.

---

## [1.5.0] — 2026-09-04

### Added

- **BOOTH Origin Finder** — the Library Scanner can use archive names, Unity package pathnames, and local README or metadata files to search for the matching BOOTH item. Searches run in a resumable background queue with a 30-day cache, an 8–12 second request interval, and a five-minute pause after a rate-limit response.
- **Origin review controls** — scanner results now show ranked BOOTH candidates, high-confidence highlights, individual search buttons, origin-state filters, and a confirmed origin URL field. High-confidence search results are selected automatically.
- **Recursive compressed-file scanning** — ZIP, RAR, 7Z, TAR, and other supported archives are opened recursively to find nested Unity packages. Results show the full `Assets/...` pathname stored inside each package.
- **Public showcase publishing** — Settings can create a sanitized catalog snapshot and publish it to a configured HTTPS showcase endpoint. Private absolute paths, hidden entries, and adult entries are not included.

### Changed

- The Library Scanner remembers the last selected folder and removes a result from the saved list after a successful import.
- The Settings page shows the installed version. Downloaded updates now ask whether to install immediately or when the app closes.

### Fixed

- **Scanner imports from the same BOOTH item created numbered asset folders.** Later files now use the first item folder and are added to its file list with collision-safe names.
- Searching one scanner result no longer scrolls the list to the top or moves the selected result out of view.
- BOOTH item IDs found in filenames or package metadata are treated as review candidates instead of exact matches because they can refer to dependencies.

---

## [1.4.1] — 2026-08-28

### Fixed

- **Failed BOOTH downloads created duplicate library cards.** Incomplete download shells are now removed when a download fails, stale empty shells are cleaned at startup, and repeated delivery of the same download URL is ignored while it is already queued.
- **BOOTH variants were saved as separate `<item-id>-N` assets.** Downloads from the same BOOTH item now reuse one library card and append each variant to its file list. If two variants use the same file name, both are preserved with a numbered local suffix.

---

## [1.4.0] — 2026-08-21

### Added

- **Malware scanning** — imported `.unitypackage`, `.zip`, `.rar`, and `.7z` files are scanned in the background with the [vrchat-scanner](https://github.com/vicentefelipechile/vrchat-scanner) CLI, which is downloaded and kept up to date automatically. Flagged assets show a warning modal with the scan output, and can be marked safe or unsafe. A **⚠ Threat** filter lets you browse the library by scan result. Assets already in your library are swept one at a time whenever the computer has been idle for a few minutes, and a **Scan All Assets Now** button in Settings runs the whole library on demand. Scanning (and the idle backlog sweep) can each be turned off in Settings.
- **Unity project import** — right-click any asset with an archive or `.unitypackage` file and choose **Add to project** to copy selected files straight into an open Unity project, including files nested inside archives. A companion Editor script (`companion/unity/BBLM_Importer.unitypackage`, installed once per project via Settings → Unity Import) lets BB's LibMan detect which Unity projects are currently open and drop packages in for Unity to import automatically.
- **Release notes popup** — shows a summary of what changed after an auto-update, pulled straight from this changelog. Revisit it anytime from Settings → About → **Show Release Notes**.
- **Adult content flag and filter** — items marked adult by the Booth API are tagged as such; a **🔞 Show All** toggle in the library header hides or reveals them.

### Changed

- The Library, Booth Free Items, and Library Scanner tabs now share one header bar, with search and tag/threat filters grouped together above the asset grid.

---

## [1.3.0] — 2026-08-20

### Added

- **Automatic updates** — the app now checks GitHub Releases on launch, downloads updates silently in the background, and installs them on the next quit.
- **Grid / List view toggle** for the Booth Free Items tab, remembered across sessions.

### Fixed

- **Booth Free Items scanning failed with "Invalid IP address: undefined".** The shared HTTPS client's custom DNS resolver didn't handle the calling convention Node uses for Happy Eyeballs (`autoSelectFamily`, on by default since Node 18.13/20), which requests an array of addresses; it received a bare string instead and tried to connect to `undefined`.
- **Free item downloads were silently rejected.** Real Booth deeplinks include `order_id`, `variation_id`, and `client` query parameters that the strict protocol parser didn't allow, so every genuine download link was dropped before it reached the queue.
- **Free item downloads could hang for a full minute and then time out.** The hidden Booth sign-in window only queued a download when Booth's page issued an HTTP redirect to the `booth-library-manager://` scheme; a same-page JS navigation to that scheme was ignored entirely.

### Security

- Hardened filesystem, network, protocol-parsing, and Electron/IPC boundaries against path traversal, SSRF/DNS rebinding, malformed protocol input, and unvalidated privileged messages. Asset imports and metadata writes are now transactional (staged, atomic, rollback-on-failure), and archive scanning runs in a sandboxed worker with strict size/time/nesting limits. See `plan.md` for the full scope.

### Changed

- Quieted noisy debug logging (Booth Library Manager DB reads, protocol payload dumps) from the console.

---

## [1.2.2] — 2026-08-12

Bug-fix release focused on the import pipeline.

### Fixed

- **Multi-file imports lost their fetched metadata.** When importing several files at once, the title and thumbnail retrieved by **Fetch data** were discarded — cards were saved with the raw `.zip` filename as their name and no thumbnail at all. The batch importer was passing the filename as the asset name and hardcoding the thumbnail to empty, so nothing fetched from the page ever reached `meta.json`. Tags were unaffected, which is why partially-correct cards appeared.
- **Multi-file imports overwrote each other.** Files sharing an origin URL resolve to the same asset folder, but each file re-ran the full import, rewriting `meta.json` every time and clobbering the previous file's metadata and file list. Files sharing an origin are now appended to a single asset instead.
- **Import dialog sometimes refused to open until the app was restarted.** A closed or crashed dialog could leave behind a stale window reference; every later attempt to open the dialog then silently focused a dead window and did nothing. The reference is now validated before reuse and cleared if the window fails to load or its render process is gone.
- **Drop overlay could get stuck on screen.** Dragging a file into the window, hovering the *Add to Existing* zone long enough to arm it, then dragging back out left the overlay open indefinitely, since the cancel path was suppressed once that mode engaged. The overlay now clears when the drag ends, with a 10-second failsafe.

### Changed

- **Auto-fetch is no longer limited to single-file imports.** A multi-file import that arrives with a known origin URL now fetches the page data automatically.
- **The asset name field is visible for multi-file imports.** It was previously hidden, leaving the fetched name invisible and uneditable.
- Multi-file imports **with** an origin URL now merge into one asset rather than creating one asset per file. Files with no origin URL are still imported separately, as before.

---

## [1.2.1] — 2026-07-12

### Changed

- Moved the Booth source badge from the bottom-right to the bottom-left of the card thumbnail.

### Added

- Hover-only **↗ open origin link** button in the card's bottom-right corner, opening the item's original listing in the browser without leaving the app.

---

## [1.2.0] — 2026-06-16

### Added

- **Library Scanner** tab — scan any folder recursively for archives and Unity packages already on disk, with paginated results, one-click import, Copy All, live progress, and cancellation.
- Desktop **notifications toggle** in Settings for completed and failed downloads.
- **Enable / disable toggle** for the Free Items feature, preserving its settings while off.

---

## [1.1.0] — 2026-06-09

### Added

- **Booth Free Items** tab — automatic scanning of Booth.pm for ¥0 VRChat items, including detection of partially-free items via per-variation price checks, price-range display, one-click download with remembered login session, and live "In Library" detection.

---

## [1.0.1] — 2026-06-07

### Added

- Two-zone **drag & drop** (Add New / Add to Existing) with card drop targets.
- **Download queue** with per-card progress bars and a footer indicator.
- **Tag system** with Booth JSON API integration and a searchable filter panel.
- Card **glow animation** on modification.
- **Pagination** (10 / 30 / 50 items per page).

---

## [1.0.0] — 2026-06-05

Initial release.

[1.4.0]: https://github.com/BunBnnuy/BBLM/releases/tag/v1.4.0
[1.3.0]: https://github.com/BunBnnuy/BBLM/releases/tag/v1.3.0
[1.2.2]: https://github.com/BunBnnuy/BBLM/releases/tag/v1.2.2
[1.2.1]: https://github.com/BunBnnuy/BBLM/releases/tag/v1.2.1
[1.2.0]: https://github.com/BunBnnuy/BBLM/releases/tag/v1.2.0
[1.1.0]: https://github.com/BunBnnuy/BBLM/releases/tag/v1.1.0
[1.0.1]: https://github.com/BunBnnuy/BBLM/releases/tag/1.0.1
[1.0.0]: https://github.com/BunBnnuy/BBLM/releases/tag/1.0.0
