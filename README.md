# My Bible — Offline Fork

This is a fork of [GsLogiMaker/my-bible-obsidian-plugin](https://github.com/GsLogiMaker/my-bible-obsidian-plugin), modified to work fully offline.

## Why this fork exists

The original plugin depends on [bolls.life](https://bolls.life/api/) for Bible text, translation lists, and book metadata. As of early 2026, that API went down — returning `ERR_CONNECTION_REFUSED` on every request. This broke the plugin completely: verses wouldn't render, the plugin would hang on startup, and a mutex deadlock in `SyncCache` caused cascading failures when the API was unreachable.

Rather than wait for the API to come back, this fork removes all network dependencies and makes the plugin operate entirely from local files.

## What changed

### Offline operation
- **Removed all bolls.life API calls** — zero network requests during normal use
- **Removed `httpGet()` and `requestUrl` import** — no HTTP client code remains
- **Renamed `BollsLifeBibleAPI` to `OfflineBibleAPI`** — it's not that anymore
- **`_get_translation()` reads from local `.chapters/` files** instead of fetching from bolls.life
- **`_get_translations()` returns hardcoded ESV** — no translation list fetch needed
- **`generate_translation_map()` uses `OFFLINE_BOOK_DATA`** — book/chapter metadata is built-in
- **`set_translation()` sets immediately** — no background network validation

### Bug fixes
- **Fixed `SyncCache.sync()` mutex deadlock** — if the API body threw an error, `mutex.cancel()` and `mutex.release()` were never called (they were inside `.then()`), hanging all subsequent callers forever. Wrapped in `try/finally`.
- **Fixed `set_translation()` blocking startup** — original awaited network validation before the plugin could load

### Code simplification
- **`random_verses.ts`: 32,963 lines → 3 lines** — replaced hardcoded TypeScript array with a JSON import from `random_verses.json`. esbuild inlines it at build time.
- **Removed `random_verses_source.json` (10MB)** — raw topical source data not needed at runtime
- **Merged `BOOK_ID_TO_NAME` and `OFFLINE_BOOK_DATA`** — were two separate constants with duplicate book name data. Now `OFFLINE_BOOK_DATA` is the single source of truth and `BOOK_ID_TO_NAME` is derived from it.
- **Extracted API base URLs as constants** — centralized instead of scattered as raw strings (only `BOLLS_LIFE_BASE` remained briefly before full removal)
- **Deduplicated `generate_translation_map()`** — try/catch blocks had identical BookData construction logic; refactored to share one loop

## Setup

### 1. Download the Bible text

Use the included `download_bible.py` script to fetch all 1,189 chapters (ESV) from the [rkeplin Bible API](https://bible-go-api.rkeplin.com):

```bash
python3 download_bible.py
```

This creates `.chapters/` files in the format `ESV {book_id} {chapter}.txt`, one verse per line.

### 2. Copy files to your vault

Copy the `.chapters/` directory to your plugin folder:

```
<vault>/.obsidian/plugins/gslogimaker-my-bible/.chapters/
```

### 3. Build the plugin

```bash
npm install
npm run build
```

Copy `main.js` to your plugin directory alongside `manifest.json` and `styles.css`.

### 4. Set translation to ESV

In Obsidian settings → My Bible, set the translation to `ESV`.

## Currently supported translations

- **ESV** (English Standard Version) — the only translation with offline chapter files via rkeplin API

The original plugin supported 30+ translations via bolls.life. This fork trades breadth for reliability: one translation that always works, no network required.

## Original plugin

All credit for the original plugin goes to [GsLogiMaker](https://github.com/GsLogiMaker). Check out the [original repo](https://github.com/GsLogiMaker/my-bible-obsidian-plugin) and the [My Bible Discord](https://discord.gg/TkvdwWQ7uB).

If you want to support the original author:

<a href="https://www.buymeacoffee.com/gslogimake0" target="_blank"><img src="https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png" alt="Buy Me A Coffee" style="height: 41px !important;width: 174px !important;" ></a>
