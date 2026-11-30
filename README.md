<div align="center">

<img src="src-tauri/icons/icon.png" width="110" alt="Sectator icon" />

# Sectator

Search multiple torrent indexes from one Windows app and download results with its built-in BitTorrent client.

<img src="https://img.shields.io/badge/Tauri-v2-22d3ee?style=flat-square" alt="Tauri v2" />
<img src="https://img.shields.io/badge/version-0.5.2-2b2d34?style=flat-square" alt="Version 0.5.2" />
<img src="https://img.shields.io/badge/Windows-x64-2b2d34?style=flat-square" alt="Windows x64" />
<img src="https://img.shields.io/github/last-commit/projectGloria/Sectator?style=flat-square&amp;color=22d3ee" alt="Last commit" />

<br /><br />

<img src="docs/assets/banner.svg" alt="Sectator banner" width="100%" />

<br /><br />

[Features](#features) • [Screenshots](#screenshots) • [How it works](#how-it-works) • [Installation](#installation) • [Usage](#usage) • [Configuration](#configuration) • [Troubleshooting](#troubleshooting)

</div>

## About

Sectator is a local-first torrent search tool built with Tauri v2, React, and a Rust backend. It queries public torrent indexes, external DHT indexes, and optional Torznab feeds. It combines their results into one ranked list and uses libtorrent for downloads. Live searches contact the enabled indexers, while the result cache, search history, presets, bookmarks, and settings are stored in local SQLite.

## Features

- **Parallel search.** Results stream in as each source responds. Built-in sources include The Pirate Bay, Nyaa, Knaben, BT4G, BTDig, Bitsearch, LimeTorrents, and YTS. Per-indexer timeouts and a circuit breaker limit delays from failing sources. Starting a new search cancels the previous one.
- **Deduplication and ranking.** Sectator merges matches by normalized infohash, combining source reports, trackers, and available file lists. Ranking uses text relevance, peer health, recency, and agreement across sources. Optional tracker scrapes refresh peer counts.
- **Search filters and inspection.** Filter by category, filename, release metadata, size, seeders, indexer, or uploader. Select a result to inspect its sources, trackers, and file list when available.
- **Built-in and external downloads.** Preview magnet metadata, choose files, and enable sequential downloading in the built-in client. Sectator restores downloads on relaunch and can stop seeding at a configured ratio. You can also send magnets to qBittorrent or Transmission, or open them in your Windows magnet handler.
- **Local library and cache.** Rerun searches from history, save query presets, and bookmark results. Repeat searches can replay from cache. A local full-text index provides a fallback if the live search yields no hits and a source fails.

## Screenshots

<p align="center">
  <img src="docs/assets/screenshot-main.png" alt="Sectator search results for Ubuntu with a selected torrent in the inspector" width="720" />
  <br />
  <em>Live Ubuntu search results with peer counts, scores, and a selected torrent in the inspector.</em>
</p>

<p align="center">
  <img src="docs/assets/screenshot-settings.png" alt="Sectator Indexers settings showing sources and enable switches" width="720" />
  <br />
  <em>Indexer settings for managing built-in sources and adding Torznab feeds.</em>
</p>

## How it works

```mermaid
flowchart LR
    A["Enter a query"] --> B["Parse keywords and filters"]
    B --> C{"Reusable cached results?"}
    C -- "Yes" --> D["Load the cached batch"]
    C -- "No or forced refresh" --> E["Query enabled indexers in parallel"]
    E -- "As matches arrive" --> H["Merge live hits by infohash"]
    E -- "After all sources finish" --> F{"How did the live search finish?"}
    F -- "No hits and a source failed" --> G["Search the local SQLite FTS5 index"]
    F -- "Live hits available" --> K["Optionally scrape trackers for peer counts"]
    F -- "No hits and no failures" --> M["Show no results"]
    H --> I["Rank, filter, and stream results"]
    K --> I
    K --> J["Cache completed live results"]
    D --> I
    G --> I
    I --> L["Inspect a result or download its magnet"]
```

## Installation

On Windows x64, download and run the `Sectator_*_x64-setup.exe` installer. Sectator uses Microsoft Edge WebView2. [GitHub Releases](https://github.com/projectGloria/Sectator/releases)

### Build from source

The release workflow uses Node.js 22. When using that version locally, use 22.12 or newer. A Windows build also needs the Rust MSVC toolchain, Microsoft C++ build tools, and vcpkg. From the repository root in PowerShell, install the frontend and native dependencies, then start the app.

```powershell
npm ci
Push-Location src-tauri
vcpkg install --triplet x64-windows-static-md --x-install-root=vcpkg_installed
Pop-Location
npm run tauri dev
```

Run `npx tauri build --no-bundle` to build `src-tauri/target/release/Sectator.exe`. Run `npm run test:rust` for the Rust tests and `npm run build` to check and build the frontend.

## Usage

1. Focus the search bar with **Ctrl+K**, enter a query, and press **Enter**. For example, try `ubuntu 24.04 cat:software -arm size:>1gb`.
2. Select a row to inspect it. Double-click the row or press **D** to open the download dialog, where you can choose a folder and select files once magnet metadata arrives. The inspector also offers magnet copy, system open, and a send button when a default external client is configured.
3. Open **Downloads** with **Ctrl+J** to track, pause, resume, or recheck transfers. Use **Ctrl+B** for history, presets, and saved bookmarks.

| Search syntax | Purpose |
| --- | --- |
| `"exact phrase"`, `-arm` | Match a phrase or exclude a term. |
| `file:*.iso`, `cat:software` | Filter by filename pattern or category. |
| `res:1080p`, `codec:hevc`, `src:web-dl` | Filter by release metadata. |
| `seeds:>=5`, `size:>1gb`, `size:<8gb` | Filter by reported seeders or set size bounds. |
| `site:nyaa`, `source:dht`, `by:QxR` | Filter by indexer, source type, uploader, or release group. |

## Configuration

Open **Settings** with **Ctrl+,**. Sectator stores settings and library data in `%APPDATA%\dev.gloria.sectator\sectator.db` and download resume files under `%APPDATA%\dev.gloria.sectator\downloads`.

| Settings tab | Controls and defaults |
| --- | --- |
| **Indexers** | Enable sources, edit mirrors in fallback order, and override routing or timeout per source. Use **Add Torznab feed** for a Jackett or Prowlarr endpoint and enter its API key when required. The shipped Tor and Prowlarr entries start disabled. |
| **Network** | Set a global proxy, DNS-over-HTTPS endpoint, user agent, and default timeouts. The defaults are 5 seconds for direct requests and 11 seconds for SOCKS-routed requests, with individual overrides such as LimeTorrents at 10 seconds. |
| **Downloads** | Choose a save folder, listen port, speed limits, and seeding ratio. Defaults are the Windows Downloads folder, port `50413`, unlimited speeds, and a stop ratio of `2.0`. Closing the window keeps Sectator in the tray by default. |
| **Clients** | Add and test qBittorrent WebUI or Transmission RPC endpoints, then choose the default external client. |
| **Cache** | The replay window defaults to 30 minutes. The tracker scrape limit defaults to 60 results. Set either to `0` to turn that feature off. |
| **Appearance** | Choose Claude, Claude Dark, or Midnight and set the UI zoom. |

## Troubleshooting

- **A repeat search is showing cached results.** Press **Ctrl+R** or **F5** to bypass the replay cache.
- **A source times out or returns an error.** Hover over its indicator in the status bar for details. Check the source's mirrors, route, and timeout under **Settings → Indexers**. The optional BTDig Tor entry expects a running SOCKS proxy at `socks5h://127.0.0.1:9050` by default.
- **An external client rejects a connection.** Check the WebUI or RPC URL and credentials under **Settings → Clients**, then use **Test** to verify the connection.
- **The build reports `libtorrent not found`.** Run the vcpkg command above from `src-tauri`, or point `SECTATOR_VCPKG_INSTALLED` at the installed `x64-windows-static-md` triplet directory.
