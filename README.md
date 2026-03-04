<p align="center">
  <h1 align="center">🧠 Engram Nexus</h1>
</p>

<p align="center">
  <strong>Your developer memory, made visible</strong><br>
  <em>A VS Code knowledge graph for the Engram memory system.</em>
</p>

<p align="center">
  <a href="#what-is-engram-nexus">What it is</a> &bull;
  <a href="#features">Features</a> &bull;
  <a href="#getting-started">Getting Started</a> &bull;
  <a href="#configuration">Configuration</a> &bull;
  <a href="#sentinel-integration">Sentinel Integration</a> &bull;
  <a href="#architecture">Architecture</a> &bull;
  <a href="#release-notes">Release Notes</a>
</p>

---

> Engram Nexus connects directly to your local `~/.engram/engram.db` and renders your technical decisions, patterns, bug fixes, and architectural choices as a living, interactive knowledge graph — your developer brain, made visible.

Every observation your AI agents save to Engram becomes a node. Every project becomes a cluster. Every decision thread becomes a navigable trail.

```
VS Code Webview (React + react-force-graph-2d)
    ↓ IPC (postMessage / onDidReceiveMessage)
Extension Backend (TypeScript / Node.js)
    ↓ better-sqlite3 (read-only)
~/.engram/engram.db  (SQLite on disk)
```

---

## What is Engram Nexus?

[Engram](https://github.com/Gentleman-Programming/engram) is a persistent memory system for AI coding agents. It stores technical observations — decisions, bug fixes, architectural choices, patterns, discoveries, session summaries — in a local SQLite database at `~/.engram/engram.db`.

Engram Nexus is a VS Code extension that makes that database visual and explorable. It reads the database directly (**never writes to it**) and renders your memory as a force-directed knowledge graph — a constellation of nodes organized by project, type, and time.

---

## Features

### Interactive Knowledge Graph

Observations appear as color-coded nodes connected by semantic and temporal links. Projects cluster into collapsible super-nodes to prevent cognitive overload on large databases. The physics engine organizes your memories into a dense, organic sphere.

A **two-tier hub-and-spoke topology** keeps the graph readable at any scale:

```
                     SOMA
                    /    \
            Project A    Project B
           / | | | \      / | \
         obs obs obs    obs obs obs
```

- `SOMA` is the root node — the central anchor for the entire graph.
- Each **project node** branches directly from SOMA.
- Each **observation node** branches directly from its project node.
- Type Hubs group observations visually without adding extra database nodes.

### Semantic Coloring by Type

Each observation type has a distinct color, fully customizable from VS Code Settings:

| Type | Default Color |
|---|---|
| `decision` | Amber `#f59e0b` |
| `architecture` | Blue `#3b82f6` |
| `bugfix` | Red `#ef4444` |
| `pattern` | Purple `#a855f7` |
| `learning` | Green `#22c55e` |
| `config` | Orange `#f97316` |
| `discovery` | Emerald `#10b981` |
| `session_summary` | Slate `#94a3b8` |
| `manual` | Slate `#64748b` |

### Advanced Filtering

Stack multiple filters simultaneously — all filtering happens in SQL at the backend, never in the frontend:

- **Full-Text Search** — Powered by SQLite FTS5 for instant search across all memory content, with a `LIKE` fallback for databases without FTS5.
- **Observation Type Filter** — Isolate Decisions, Architecture, Bugfixes, Patterns, Learnings, or Sessions with one click. Color-coded buttons on any side of the panel (or hidden via settings).
- **Date Range (Calendar)** — Filter observations by a start/end date range. The calendar adapts to panel width: inline on narrow panels, floating overlay on wider ones.
- **Focus Mode** — Isolate a single project in the graph via the crosshair dropdown, hiding all other projects. Resetting focus restores the full view.
- **Collapse/Expand** — Double-click a project node (or use the global toggle button) to collapse or expand entire projects at once.

### List View Mode

Switch between the force-directed graph and a flat, chronological list of observations with a single button in the toolbar. All active filters — search, date, type, Focus Mode — apply identically to both views. Each entry shows a **project pill** that activates Focus Mode for that project on click. Your preferred default view (`graph` or `list`) can be saved via `nexus.defaultViewMode`.

### Knowledge Trail (Time Machine)

Select any node and click **Show Trail** to transform the graph into a top-down chronological tree. Trails group related observations by `topic_key` (same theme across sessions) or `session_id` (same work session). Use **Copy Entire Trail** to generate a markdown-formatted report of the entire decision thread — ready to paste into an AI agent or design doc.

### Deep VS Code Integration

- **Node Details Panel** — Click any node to see full metadata: title, type, project, author origin, creation date, and full content.
- **Inject Context** — One click copies the full observation content to clipboard in a format ready to paste into an AI agent or chat.
- **Read-Only** — The extension never writes to your database. Zero risk of data corruption.

### Adaptive Floating Calendar

The calendar dynamically switches between inline and floating overlay mode based on panel width (configurable threshold, default 380 px). Move the overlay corner (left/right) with a single button without touching settings.

### Light & Dark Theme Support

Follows VS Code's active theme automatically, with a manual override toggle in the toolbar. Styled with CSS variables (`--nexus-bg`, `--nexus-text`, `--nexus-accent`, `--nexus-border`) for smooth integration with any VS Code color palette.

---

## Getting Started

### Requirements

- **VS Code** `^1.80.0`
- **Engram** — The extension reads the SQLite database created by the [Engram memory system](https://github.com/Gentleman-Programming/engram) at `~/.engram/engram.db`. Engram must be installed and have at least one saved observation for the graph to render.

### Install

Search for **Engram Nexus** in the VS Code Extensions Marketplace (`Cmd+Shift+X`), or install from the command line:

```bash
code --install-extension ALLC84.engram-nexus
```

After installation, the Engram icon appears in the Activity Bar. Click it to open the graph panel.

### First Launch

1. Ensure `~/.engram/engram.db` exists with at least one observation.
2. Click the **Engram Nexus** icon in the Activity Bar (`🧠`).
3. The graph loads automatically. SOMA is the central root node; your projects branch from it; your observations branch from each project.

If the database is empty or not found, the panel displays a prompt with the path it is looking for.

---

## Configuration

Open VS Code Settings (`Cmd+,` → Extensions → Engram Nexus) to customize the extension.

### Layout & Behavior

| Setting | Default | Description |
|---|---|---|
| `nexus.rootNodeLabel` | `"SOMA"` | Label for the central root node (1–30 characters). |
| `nexus.maxNodes` | `100` | Max observations loaded in the graph (10–500). Higher values may impact performance. |
| `nexus.defaultGraphState` | `"expanded"` | Whether projects start collapsed or expanded on load. |
| `nexus.defaultViewMode` | `"graph"` | Default view when the extension opens. Options: `graph`, `list`. |
| `nexus.filterPanelSide` | `"top"` | Where the semantic type filter panel appears. Options: `left`, `right`, `top`, `bottom`, `none`. |
| `nexus.sentinelPanelSide` | `"none"` | Where the Sentinel telemetry panel appears. Options: `top-left`, `top-right`, `bottom-left`, `bottom-right`, `none`. |
| `nexus.calendarDefaultCorner` | `"right"` | Default corner for the floating calendar. Options: `left`, `right`. |
| `nexus.floatCalendarThreshold` | `380` | Panel width (px) at which the calendar switches to floating overlay mode. |

### Node Colors

Customize the color of each observation type using hex color values:

```
nexus.colors.decision         #f59e0b
nexus.colors.architecture     #3b82f6
nexus.colors.bugfix           #ef4444
nexus.colors.pattern          #a855f7
nexus.colors.learning         #22c55e
nexus.colors.config           #f97316
nexus.colors.discovery        #10b981
nexus.colors.session_summary  #94a3b8
nexus.colors.manual           #64748b
```

Color changes apply live without reloading the extension.

---

## Sentinel Integration

Engram Nexus can overlay a real-time security telemetry feed on top of the graph canvas using SSE from **[MCP Sentinel](https://github.com/Aether-Labs-Studio/mcp-aether-sentinel)**.

> MCP Sentinel is a separate tool — a zero-trust proxy/firewall for the Model Context Protocol. This integration is entirely optional. If Sentinel is not running, keep `nexus.sentinelPanelSide` as `none`.

### How it works

```
MCP Sentinel (running locally)
    ↓ SSE on http://127.0.0.1:7438/events
Engram Nexus Webview
    ↓ overlay rendered on the graph canvas
```

- **Connection source**: `http://127.0.0.1:7438/events` with `http://localhost:7438/events` as fallback.
- **Live status indicator**: `LIVE` (connected) / `RECONNECTING` (Sentinel unavailable or restarting).
- **Security event types**:
  - `INVOCATION` → green terminal-style event row (tool call passed through).
  - `BLOCK` → red event row + explicit `reason` (policy violation or IPI detection).
- **Performance-safe buffering**: circular buffer of the last 10 events — never grows unbounded.
- **Toggle**: show/hide the Sentinel panel from the bottom toolbar (eye icon).

### Enabling the panel

Set `nexus.sentinelPanelSide` to a corner position in your VS Code settings:

```json
"nexus.sentinelPanelSide": "bottom-right"
```

Options: `top-left`, `top-right`, `bottom-left`, `bottom-right`, `none` (default).

---

## Architecture

The extension follows a strict separation of concerns between the backend (Node.js, full filesystem access) and the webview (sandboxed browser environment, no direct disk access).

```
src/
  extension.ts                  — Extension entry point, webview panel lifecycle
  backend/
    ipc/messageHandler.ts       — Central IPC router (FETCH_DATA, SEARCH, GET_TRAIL, INJECT_CONTEXT)
    repository/
      engramRepository.ts       — Data access layer (read-only SQLite queries, graph mapping)
      graphBuilder.ts           — Two-tier hub-and-spoke graph topology assembly
      queries.ts                — SQL query builder (Query Object pattern, no inline SQL elsewhere)

webview-ui/src/
  components/
    Graph/NetworkGraph.tsx      — Force-directed graph (react-force-graph-2d)
    List/ListView.tsx           — Chronological flat list (alternative to graph)
    Sidebar/NodeDetails.tsx     — Node metadata + Inject Context + Show Trail
    Sidebar/FilterPanel.tsx     — Observation type filter buttons
    Timeline/TimelineView.tsx   — Chronological trail view + Copy Entire Trail
    Sentinel/SentinelPanel.tsx  — Real-time SSE telemetry overlay
    Calendar.tsx                — Date range picker
    SearchBar.tsx               — FTS5 search input
    ui/                         — Reusable primitives (IconButton, CTAButton, MetadataRow, ...)
  hooks/
    useGraphData.ts             — IPC data flow, search/trail triggers
    useGraphSettings.ts         — Settings, theme, layout state
    useSentinelTelemetry.ts     — SSE subscription + reconnect + circular buffer
    overlayPolicy.ts            — Overlay lane rules (filter/sentinel/detail/toolbar docking)
    useSmartCamera.ts           — Force graph camera control (auto-zoom, physics tuning)
    useClickTracker.ts          — Single vs double-click disambiguation (250 ms debounce)
```

### Design Principles

- **Zero Frontend Data Filtering** — React renders only. All filters, search, date ranges, and project focus are resolved in SQL at the backend before any data reaches the webview.
- **O(N) graph links** — Anti-hairball: the hub-and-spoke topology gives every node exactly one parent link. No cliques, no exponential edge growth, no visual hairballs on large databases.
- **Read-only database access** — The extension opens the SQLite file in read-only mode. No writes, no transactions, no migrations, no risk of data corruption.
- **IPC as the only bridge** — The webview has no direct access to the filesystem or Node APIs. All data crosses the IPC boundary via typed message objects.

---

## Release Notes

### 1.4.0
- **Sentinel Live Feed (optional)** — SSE telemetry overlay from MCP Sentinel with connection status and terminal-style event feed.
- **Security event semantics** — `INVOCATION` in green, `BLOCK` in red with explicit `reason` shown for blocked events.
- **Sentinel panel toggle** — Eye button in the bottom toolbar to collapse/expand the telemetry panel.
- **Sentinel panel positioning** — New `nexus.sentinelPanelSide` setting: `top-left`, `top-right`, `bottom-left`, `bottom-right`, `none`.
- **Overlay lane policy refactor** — Centralized layout logic to prevent collisions between filter panel, sentinel panel, detail panel, calendar, and graph action buttons.

### 1.3.0
- **List View Mode** — New chronological list as an alternative to the graph, toggled with a toolbar button. All active filters apply to both views identically.
- **Project Pill** — Each observation in list and trail views shows a clickable project badge that activates Focus Mode for that project.
- **`nexus.defaultViewMode` setting** — Persist the preferred view (`graph` or `list`) across sessions.
- **Smart filter panel relocation** — When switching to list mode, the filter panel automatically moves to `top` and restores the user's original position on switching back.

### 1.2.0
- **Focus Mode** — Isolate a single project in the graph via a custom dropdown.
- **Global Collapse/Expand** — Single button to collapse or expand all projects simultaneously.
- **Customizable Node Colors** — 10 new `nexus.colors.*` settings for full color control per observation type.
- **Anti-hairball graph topology** — Replaced O(N²) clique linking with O(N) hub-and-spoke links.
- **UI Component Library** — Extracted reusable primitives (`IconButton`, `CTAButton`, `MetadataRow`, `PanelHeader`, `FloatingLabelBox`, `TimelineItem`).
- **Filter Panel positioning** — `nexus.filterPanelSide` now supports `top`, `bottom`, `left`, `right`, and `none`.
- **Query Object pattern** — All SQL extracted from the repository into a dedicated `queries.ts` module.
- **Adaptive tooltip system** — All icon buttons have 8-position tooltips that never get clipped by panel edges.
- **Light theme support** — Calendar and filter bar adapt correctly to VS Code's light theme.

### 1.1.0
- Knowledge Trail (Time Machine): chronological tree view of related observations.
- Adaptive Floating Calendar with configurable threshold and corner toggle.
- Multiplayer Awareness: visual distinction between local and imported (git-synced) observations.
- Inject Context button for instant AI agent integration.

### 1.0.0
- Interactive force-directed knowledge graph.
- Full-text search via SQLite FTS5.
- Semantic type filters.
- Node details panel.
- Light/dark theme toggle.

---

## License

MIT
