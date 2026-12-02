# Anamnesis

![Anamnesis Logo](assets/AnamnesisLogo.png)

[![CI](https://github.com/Chepech/anamnesis-rust/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Chepech/anamnesis-rust/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Chepech/anamnesis-rust?sort=semver)](https://github.com/Chepech/anamnesis-rust/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Chepech/anamnesis-rust/total)](https://github.com/Chepech/anamnesis-rust/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Platforms](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)
![Rust](https://img.shields.io/badge/Rust-stable-orange?logo=rust)
![Tauri 2](https://img.shields.io/badge/Tauri-2-24C8DB?logo=tauri)
![MCP](https://img.shields.io/badge/MCP-HTTP%20%7C%20stdio-8A2BE2)
![SQLite](https://img.shields.io/badge/SQLite-FTS5%20%2B%20sqlite--vec-003B57?logo=sqlite)

> **One local retrieval service for every agent you run.** Index your notes, PDFs and documents once, keep them fresh in the background, and let Claude, Cursor and your own tools search them over MCP. No Docker, no database server, no cloud.

**Anamnesis** is a local-first semantic search engine and [MCP](https://modelcontextprotocol.io) server for your notes and documents. It lives in your system tray, indexes the folders you choose, and lets any MCP-compatible AI agent (Claude, Cursor, your own tools) search them in natural language.

No cloud, no API keys, no subscriptions. Your files never leave your machine.

This is the Rust rewrite of [anamnesis-standalone](https://github.com/Chepech/anamnesis-standalone): one small native binary (Tauri 2) instead of Electron + a Node daemon, with the same UI, config file, MCP URL and tools.

![Anamnesis dashboard: two vaults, 120,034 chunks, MCP listening on :8867](assets/screenshots/dashboard.png)

## Why Anamnesis

- **Zero infrastructure.** SQLite, FTS5 and [sqlite-vec](https://github.com/asg017/sqlite-vec) put metadata, chunks, the keyword index and the embeddings in **one database file**. There is no vector database to operate, no Docker, no server to patch. Back it up by copying a file.
- **Retrieval as a shared service.** Anamnesis runs as one persistent process. Every agent connects to it instead of keeping its own copy of your knowledge base, its own embeddings and its own stale cache.
- **Hybrid ranking that understands notes.** Vector similarity finds conceptual relationships, BM25 finds exact terms, Reciprocal Rank Fusion combines both rankings, and backlink importance rewards the notes your other notes point to.
- **Indexing that does almost nothing.** Four layers of dedup (event, mtime, content hash, chunk hash) mean a `git checkout` or a sync client touching 900 files re-embeds nothing, and editing one section of a long note re-embeds one chunk.
- **Small and native.** One Rust process with a tray icon. About 140 MB of memory at idle, an 11 MB Windows installer, ONNX Runtime statically linked.
- **Private by construction.** Embeddings run on your CPU. The MCP server binds to loopback only, rejects DNS-rebinding requests, and can only read files inside the folders you chose.

---

## Features

- **Watches your folders** with native OS file events (no polling) and re-indexes changes in the background
- **Parses** Markdown (frontmatter tags, wikilinks), PDF, DOCX and HTML into heading-aware chunks
- **Hybrid search**: local ONNX embeddings (`all-MiniLM-L6-v2` by default) + BM25 keyword ranking, fused with Reciprocal Rank Fusion, boosted by backlinks
- **Speaks MCP** over HTTP (`http://127.0.0.1:8867/mcp`) or stdio, with `search_vault`, `read_note` and `list_indexed_files`
- **Cheap re-indexing**: unchanged files are skipped by mtime and content hash, and unchanged chunks reuse their stored vectors, so editing one section of a long note re-embeds only that section
- **Vector graph**: a UMAP map of your notes, colored by folder, searchable
- **Themes**: Anvilmar (default), Anvilmar Light, Obsidian

### More features

- **Multi-vault, multi-format**: watch any number of folders at once (Obsidian vaults, PDF libraries, Word document shares) with per-file-type toggles for `.md`, `.pdf`, `.docx` and `.html`/`.htm`
- **Per-folder control**: pause, re-index or remove each watched folder on its own, with live chunk counts per folder
- **Exclude patterns, global and per folder**: bare names (`Archives`), globs (`*.pdf`, `Archives/**`, `draft-*`). Dot folders such as `.obsidian` and `.trash` are always skipped. Changing a pattern purges what it now excludes
- **Obsidian-aware parsing**: frontmatter `tags` (YAML list or comma string), `[[wikilinks]]` with aliases, sections and folders, and heading breadcrumbs (`Note > Section > Subsection`) on every chunk
- **Robust document parsing**: PDF text extraction that survives malformed files, DOCX headings mapped to Markdown headings, HTML cleaned with Readability before conversion. A file that fails to parse is remembered, so it is not retried on every start
- **Bilingual-friendly keyword search**: FTS5 with diacritics removed, so `reflexion` finds `Reflexión` and `AREA` finds `Área`. User input is sanitized, so no query can raise an FTS syntax error
- **Choice of embedding model**: `all-MiniLM-L6-v2` (384d, fast), `bge-small-en-v1.5` (384d, smallest), `bge-base-en-v1.5` (768d, better quality), plus `all-mpnet-base-v2` from `config.json`. Switching models rebuilds the index automatically, even when the dimension is the same
- **Tunable search**: hybrid on or off, results limit, backlink boost weight, chunk size and overlap (changing them re-chunks the index), watcher debounce from 0.5 s up
- **Tray-first control**: index state, queued file count, pause, resume, cancel, re-index and MCP start/stop live in the tray menu. The panel window is only created when you open it
- **Integrated graph explorer**: search highlights matching notes on the map, click any note to see its tags, modified date, outgoing links and its five nearest neighbors by cosine similarity, then hop from neighbor to neighbor. Color by folder, file type, tag or recency
- **Copy-paste MCP setup**: the Dashboard shows the live MCP URL and a ready Claude Desktop config snippet
- **Headless mode**: `anamnesis-core` runs the same engine with no UI, over HTTP or stdio, for servers, CI and remote boxes
- **Drop-in upgrade**: same config location and keys as anamnesis-standalone, so an existing install keeps its folders and settings

## A Look Around

### Dashboard

Shown at the top of this page: watched folders with per-folder chunk counts, pause and re-index, exclude patterns, MCP server status and the index summary.

### Vector graph

A UMAP projection of your notes (one node per file, k-nearest-neighbor edges), colored by vault and subfolder. Two vaults and 2,000 notes shown here.

![Vector graph](assets/screenshots/vector-graph.png)

### Search on the map

Hybrid search from the graph sidebar. Matches light up on the canvas, everything else fades. The **S** and **K** badges show whether a hit came from the semantic ranker, the keyword ranker, or both.

![Search highlighting matches on the graph](assets/screenshots/graph-search.png)

### Nearest neighbors

Click a note to see its metadata, its links and its five closest notes in embedding space. Click a neighbor to keep exploring.

![Note details and nearest neighbors](assets/screenshots/note-neighbors.png)

### Color modes

Switch the map between Folder, File Type, Tags and Recency without recomputing the layout.

| Color mode picker | Colored by file type |
|---|---|
| ![Color modes](assets/screenshots/graph-color-modes.png) | ![Colored by file type](assets/screenshots/graph-filetype.png) |

### Settings

Embedding model, chunking, file types, auto-index, hybrid search, results limit, backlink boost, MCP port, theme and the log file.

| Settings | Embedding model choice |
|---|---|
| ![Settings](assets/screenshots/settings.png) | ![Embedding models](assets/screenshots/settings-models.png) |

## Install

Download the latest release for your platform from [Releases](../../releases):

| Platform | File |
|---|---|
| Windows x64 | `Anamnesis_x.y.z_x64-setup.exe` |
| macOS (Apple Silicon) | `Anamnesis_x.y.z_aarch64.dmg` |
| Linux x64 | `Anamnesis_x.y.z_amd64.AppImage` or `.deb` |
| Headless (any) | `anamnesis-core-<os>` (no UI, MCP only) |

The builds are not code-signed yet. On Windows, SmartScreen may show "Windows protected your PC": choose **More info → Run anyway**. On macOS the app is ad-hoc signed but not notarized: the first launch shows "Apple could not verify...". Click **Done**, then open **System Settings → Privacy & Security** and choose **Open Anyway** (on macOS 14 and earlier, right-clicking the app and choosing **Open** also works). If an older build says the app "is damaged", run `xattr -cr /Applications/Anamnesis.app`.

On first launch the embedding model (~90 MB) downloads once into the app data folder.

## Use

1. **Add folders.** Click the tray icon and open the control panel. On the **Dashboard**, add any folders you want indexed: an Obsidian vault, a PDF library, a notes folder.
2. **Connect an agent.** For Claude Code:

   ```json
   { "mcpServers": { "anamnesis": { "type": "http", "url": "http://127.0.0.1:8867/mcp" } } }
   ```

   Or run the headless binary over stdio:

   ```json
   { "mcpServers": { "anamnesis": { "command": "anamnesis-core", "args": ["--stdio"] } } }
   ```

| Tool | What it does |
|---|---|
| `search_vault` | Hybrid search. Returns ranked chunks with path, heading breadcrumb, tags, backlink importance and score |
| `read_note` | Full content of a file inside one of your watched folders |
| `list_indexed_files` | Every indexed file with its chunk count |

## Configuration

Settings live in the control panel and in `config.json`:

| OS | Location |
|---|---|
| Windows | `%APPDATA%\Anamnesis\config.json` |
| macOS | `~/Library/Application Support/Anamnesis/config.json` |
| Linux | `~/.config/Anamnesis/config.json` |

The location and keys are the same as anamnesis-standalone, so an existing install keeps its folders and settings. The first launch builds a fresh index (`data/anamnesis.db`); the old `data/lancedb` folder can be deleted afterwards.

Headless: `anamnesis-core [--config PATH] [--stdio]` (default config: `<config dir>/anamnesis/config.json`).

## Architecture

```
anamnesis (Tauri 2 tray app, one process)
├─ tray + panel window (React UI, created on open)  ── window.anamnesis → Tauri commands/events
└─ anamnesis-core (Rust library, also a headless binary)
   ├─ watcher   notify (inotify / FSEvents / ReadDirectoryChangesW) → debounced, deduplicated queue
   ├─ indexer   parse (rayon) → chunk → embed in cross-file batches → one transaction per file
   ├─ embedder  fastembed-rs over ONNX Runtime (statically linked)
   ├─ store     SQLite: files, chunks, links, FTS5 (BM25) and sqlite-vec (cosine) in one file
   ├─ search    vector top-3N + BM25 top-3N → RRF (k = 60) + importance boost
   └─ mcp       rmcp streamable HTTP on 127.0.0.1 (+ stdio)
```

### How retrieval works

Anamnesis combines four signals:

- **Vector similarity** for conceptual relationships ("respuesta a incidentes" still finds the incident-response notes)
- **BM25** for lexical relevance (exact names, error codes, ticket keys)
- **Reciprocal Rank Fusion** (k = 60) to combine the two rankings without hand-tuned score scaling
- **Backlink importance** to account for relationships between notes: the more distinct notes link to a note, the higher it ranks (capped, self links ignored)

```mermaid
flowchart LR
    Q[query] --> E[embed query]
    Q --> F[sanitize for FTS5]
    E --> K[sqlite-vec cosine<br/>top 3N]
    F --> B[FTS5 BM25<br/>top 3N]
    K --> I[backlink boost<br/>d - w·ln 1+links]
    I --> R[RRF fuse, k = 60]
    B --> R
    R --> H[top N hits<br/>path · breadcrumb · tags · score · sources]
```

Each hit carries `match_sources` (`semantic`, `bm25` or both), so an agent can tell a conceptual match from a literal one. Importance is computed at query time from the `links` table, so it is always current: no rebuild after you add a link.

### Indexing pipeline

```mermaid
flowchart LR
    FS[OS file events] --> Q[debounced queue<br/>last event per path wins]
    Q --> A[Pass A<br/>mtime → blake3 hash → wikilinks]
    A --> B[Pass B<br/>parallel parse + chunk]
    B --> D{chunk hash<br/>already stored?}
    D -->|yes| V[reuse vector]
    D -->|no| M[ONNX embed<br/>cross-file batches]
    V --> T[(one transaction per file)]
    M --> T
```

| Dedup level | Rule | What it saves |
|---|---|---|
| Event | Bursts of events per path collapse into one operation, trailing debounce | Editor temp files, sync clients |
| mtime | Unchanged mtime (nanoseconds) skips the file without reading it | Disk reads on every startup |
| Content hash | Same blake3 hash only records the new mtime | `touch`, `git checkout`, sync tools |
| Chunk hash | Unchanged chunks reuse their stored vector, also across files | Re-embedding a whole note for a one-line edit |

Small notes are embedded in batches **across files**: 100 one-chunk notes cost 2 model calls, not 100. Writes are one transaction per file, so a crash or an embedder error never leaves a half-indexed file, and the next run retries cleanly. Pause and cancel are honored mid-run.

### Data model

One SQLite file (`<dataDir>/anamnesis.db`, WAL mode) holds everything:

| Table | Holds |
|---|---|
| `meta` | Schema version, model and dimension. Any mismatch rebuilds the index |
| `files` | Path, stem, mtime, content hash, frontmatter tags |
| `chunks` | Heading, breadcrumb, text and embed hash per chunk |
| `links` | Outgoing wikilinks, matched to files by stem for backlinks |
| `chunks_fts` | FTS5 keyword index, kept in sync by triggers |
| `chunks_vec` | sqlite-vec `vec0` cosine index, sharing the chunk rowid |

Deleting a file cascades to its chunks, keywords, vectors and links. The index is portable: one file you can copy, inspect with any SQLite tool, or delete to start over.

### Built for many agents

- **One embedding engine, many clients.** The model loads once. Every MCP session (Claude Code, Claude Desktop, Cursor, a script) shares the same engine, index and memory footprint instead of each agent loading its own.
- **Both MCP transports.** Streamable HTTP for long-lived shared access, stdio for clients that launch the server as a subprocess.
- **Non-blocking sessions.** SQLite and ONNX work run on a blocking thread pool, so a slow embed never stalls other sessions. Indexing embeds in small batches, so queries interleave with a running re-index instead of waiting for it to finish.
- **Live without restarts.** Folder, filter, port and chunking changes apply to the running engine. The tray and the panel get status by events, not polling.

### Security model

| Concern | Behavior |
|---|---|
| Network exposure | MCP binds to `127.0.0.1` only |
| DNS rebinding | Host header allowlist (`localhost`, `127.0.0.1`, `::1`) |
| Browser access | No CORS headers at all. MCP clients are not browsers |
| File access | `read_note` canonicalizes the path (resolving `..` and symlinks) and refuses anything outside the watched folders |
| Management surface | None. The tray app calls the engine in process; headless mode exposes only MCP |
| SQL | Fully parameterized, including paths with quotes |

### Performance

Measured on Windows with the release build, `all-MiniLM-L6-v2` on CPU, a real vault of 917 Markdown, PDF and DOCX files:

| Metric | Result |
|---|---|
| First full index | 33,785 chunks in 5 min 9 s, 0 parse failures |
| Peak memory during a full index | 474 MB (down from 4.7 GB after capping ONNX batches) |
| Idle memory after restart | ~140 MB (Electron predecessor: 250 to 450 MB) |
| Restart with no changes | 917 files checked, 0 embeds |
| `search_vault` | 63 to 64 ms |
| `read_note` | 14 to 19 ms |
| Windows installer | 11 MB |

Backed by 164 automated tests (Rust unit, engine integration, MCP over the wire with the official client, UI), run in CI on Linux, Windows and macOS.

### What Anamnesis is (and is not)

Anamnesis is a **retrieval engine**, not the reasoning layer. Agents reason; Anamnesis retrieves. Access control and business-specific context assembly belong outside the index, in the agent or the harness that calls it. Keeping that line sharp is what lets one small local service serve every agent you run.

## Development

Requirements: Rust (stable), Node 22, pnpm 10. On Linux also `libwebkit2gtk-4.1-dev libayatana-appindicator3-dev librsvg2-dev`.

```bash
pnpm --dir ui install
pnpm --dir ui tauri dev          # run the app
cargo test -p anamnesis-core     # core tests (no UI deps needed)
pnpm --dir ui test               # UI tests
cargo run -p anamnesis-core -- --config ./config.json   # headless
```

`main` accepts PRs from `hotfix/*` and `release/*` branches only. Releases run through the `Release` workflow (see [CLAUDE.md](CLAUDE.md)).

## Roadmap

### AST-aware chunking for code repositories

Headings are the right seams for notes, not for code. Next up is [tree-sitter](https://tree-sitter.github.io/) chunking that cuts source files at function, class and module boundaries and gives every chunk a symbol breadcrumb (`src/store.rs > impl Store > fn replace_file`). Ask "where do we retry failed uploads?" and get the whole function back, not half of it and a stray import block.

### Localhost hardening

Loopback binding, the Host allowlist and folder confinement are the floor, not the ceiling. Planned: optional per-client bearer tokens, per-client folder scopes (your coding agent sees the repo docs, not your journal), request rate limits and an audit log of every tool call, so "which agent read what, and when" has an answer.

### Multi-threaded embedding

Today one ONNX session serves everything, and calls take turns. Next: a small pool of ONNX sessions so indexing batches and agent queries embed in parallel across cores. A full re-index gets faster, and five agents searching at once stop queuing behind each other, while memory stays bounded by the same batch caps that took peak usage from 4.7 GB to 474 MB.

## License

[MIT](LICENSE)
