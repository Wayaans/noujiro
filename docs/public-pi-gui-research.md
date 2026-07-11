# Public Pi GUI research

**Date:** 2026-07-10  
**Purpose:** source-code research only; no implementation is proposed here.  
**Noujiro boundary:** macOS-first Tauri + React, driving the user’s installed Pi, reusing Pi configuration and sessions, and not forking or reimplementing Pi.

## Executive finding

The inspected GUIs converge on a useful semantic model—Pi owns the transcript/runtime, while the host owns navigation, presentation, and host services—but neither inspected desktop/web UI is the right transport for Noujiro as-is:

- **pi-gui** is the strongest desktop reference for catalogs, SDK event normalization, session ownership, worktrees, extension UI, PTY lifecycle, and Electron IPC. It embeds a versioned SDK (`^0.80.3`) rather than spawning the user’s exact `pi` executable, and its current Git surface stops at status/diff/stage. [pi-gui package](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/packages/pi-sdk-driver/package.json) · [pi-gui session supervisor](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/packages/pi-sdk-driver/src/session-supervisor.ts) · [pi-gui Git adapter](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/apps/desktop/electron/app-store-diff.ts)
- **pi-web** is the strongest reference for a local browser API around Pi’s SDK: `SessionManager.listAll()`, JSONL-derived context/tree rendering, SSE plus state reconciliation, file-root authorization, OAuth/API-key UI, and package/resource inventory. It is a local HTTP server with no visible authentication middleware in the inspected routes, and it mutates session/package/resource files from HTTP handlers; those choices are inappropriate without a Tauri-owned capability boundary. [pi-web package](https://github.com/agegr/pi-web/blob/82f94425e82cec05694b1cfd211842bf592697d5/package.json) · [pi-web session reader](https://github.com/agegr/pi-web/blob/82f94425e82cec05694b1cfd211842bf592697d5/lib/session-reader.ts) · [pi-web agent route](https://github.com/agegr/pi-web/blob/82f94425e82cec05694b1cfd211842bf592697d5/app/api/agent/%5Bid%5D/route.ts)
- **Pi Code Gui** is a useful third comparison for resolving a user-installed SDK from PATH/NVM and binding extension UI to a VS Code webview. It is tightly coupled to VS Code, uses dynamic/mostly untyped SDK access, reads private runtime fields, and stubs unsupported TUI behavior; it is a compatibility lesson, not a Noujiro foundation. [Pi Code Gui package](https://github.com/NimbleTronAI/pi-code-gui/blob/66a5397b5e0dcf6eff7138cc54f937cdbdd89d3c/package.json) · [Pi Code Gui SDK resolution](https://github.com/NimbleTronAI/pi-code-gui/blob/66a5397b5e0dcf6eff7138cc54f937cdbdd89d3c/src/pi-service.ts)

For Noujiro, the clean split remains: a **Rust-owned `pi --mode rpc` process supervisor** for agent execution and Pi compatibility; a read-only session/project index; a small `noujiro-` Pi bridge extension only for documented SDK operations missing from RPC; and separate native host services for PTY, files, and Git. The current upstream RPC is explicitly JSONL over stdin/stdout and has no session-list or attach command. [Pi RPC mode](https://github.com/earendil-works/pi/blob/91585d9a3829831b07560901c4b3e9bbe3b4e35a/packages/coding-agent/src/modes/rpc/rpc-mode.ts) · [Pi RPC types](https://github.com/earendil-works/pi/blob/91585d9a3829831b07560901c4b3e9bbe3b4e35a/packages/coding-agent/src/modes/rpc/rpc-types.ts)

## Research method and version boundary

This review inspected source at immutable commits, not screenshots or feature lists:

| Project | Commit inspected | What it contributes |
|---|---|---|
| [minghinmatthewlam/pi-gui](https://github.com/minghinmatthewlam/pi-gui/tree/0f05dcff48b794b58214be616255a3cb418d20fe) | `0f05dcff48b794b58214be616255a3cb418d20fe` | Electron desktop, SDK driver, catalog, worktrees, PTY, diff, settings/extensions |
| [agegr/pi-web](https://github.com/agegr/pi-web/tree/82f94425e82cec05694b1cfd211842bf592697d5) | `82f94425e82cec05694b1cfd211842bf592697d5` | Next.js local web UI, SDK wrapper, SSE, sessions, files, plugins |
| [NimbleTronAI/pi-code-gui](https://github.com/NimbleTronAI/pi-code-gui/tree/66a5397b5e0dcf6eff7138cc54f937cdbdd89d3c) | `66a5397b5e0dcf6eff7138cc54f937cdbdd89d3c` | VS Code webview/extension host and installed-SDK lookup |
| [earendil-works/pi](https://github.com/earendil-works/pi/tree/91585d9a3829831b07560901c4b3e9bbe3b4e35a) | `91585d9a3829831b07560901c4b3e9bbe3b4e35a` | Current RPC, SDK, session, and package-manager contracts |

The repository’s existing `docs/pi-gui-integration-research.md` and `docs/pi-feature-parity.md` already establish the key Noujiro constraint: use the installed Pi CLI in RPC mode, preserve normal Pi configuration/resources/sessions, treat native equivalents and TUI parity differently, and never write live session JSONL directly. `DESIGN.md` remains the visual authority; this document therefore evaluates architecture, not layout.

## Comparison at a glance

| Concern | pi-gui | pi-web | Pi Code Gui | Noujiro implication |
|---|---|---|---|---|
| Runtime | In-process `AgentSessionRuntime` SDK | In-process `AgentSession` SDK in a Next server | Dynamically imported installed SDK | Use installed CLI RPC; do not embed a second agent runtime in Rust |
| Event delivery | Typed `SessionDriverEvent` to Electron main/renderer | SDK subscription rebroadcast through SSE | Custom extension-to-webview event protocol | Normalize Pi events once in Rust; send typed Tauri channel events |
| Session authority | Pi JSONL plus app catalog | Pi JSONL; global runtime registry | Pi JSONL plus VS Code tree state | Index read-only; Pi process owns mutation |
| Tree/fork | SDK `navigateTree`, fork positions, cross-workspace fork | Direct SDK `navigateTree`; custom fork route | Commands against SDK session | RPC tree read is direct; navigation needs `noujiro-` bridge or upstream RPC |
| PTY | `node-pty`, owner-scoped and process-group cleanup | None as a native terminal transport | VS Code supplies terminal/editor host | Native integrated terminal is separate from Pi RPC |
| Files/diff | Electron main `execFile`, path resolver, inline diff | HTTP file root allowlist and previews | VS Code editor/diagnostic bridge | Rust-owned, path-validated file/Git service |
| Git workflow | Status, diff, stage only | Worktrees only; no commit/push/PR route | No Git workflow in inspected source | Design the missing review-to-PR workflow explicitly |
| Resources | SDK managers and reload; skill/extension toggles | Package manager route; skill metadata file edit | Package tree and commands | Use Pi managers/CLI; never duplicate npm/git resolution |
| Security boundary | Electron sandbox + narrow preload, but SDK has local authority | Local HTTP routes, no visible auth middleware | VS Code trust and extension host | Tauri capabilities + Rust allowlists; no browser HTTP server |

## 1. RPC process management

### What the public code does

Neither pi-gui nor pi-web uses Pi’s child-process RPC transport. pi-gui constructs runtime dependencies and creates a `SessionManager` plus `AgentSessionRuntime` in the Electron main process; the desktop driver exposes a semantic `SessionDriver` to the UI. [pi-gui driver](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/packages/pi-sdk-driver/src/pi-sdk-driver.ts) · [pi-gui runtime creation](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/packages/pi-sdk-driver/src/session-supervisor.ts)

pi-web follows the same SDK approach behind HTTP: a global session registry returns an existing wrapper or creates one using `createAgentSessionServices`, `SessionManager.open/create`, and `createAgentSessionFromServices`. Its API routes then expose commands by session id. [pi-web wrapper and registry](https://github.com/agegr/pi-web/blob/82f94425e82cec05694b1cfd211842bf592697d5/lib/rpc-manager.ts) · [pi-web command route](https://github.com/agegr/pi-web/blob/82f94425e82cec05694b1cfd211842bf592697d5/app/api/agent/%5Bid%5D/route.ts)

Pi Code Gui instead searches project-local and PATH-derived global `node_modules/@earendil-works/pi-coding-agent` locations, including NVM versions, then dynamically imports `dist/index.js`. This is closer to “use what the user installed” than a pinned dependency, but its path scan and runtime API assumptions are application-specific. [Pi Code Gui resolver](https://github.com/NimbleTronAI/pi-code-gui/blob/66a5397b5e0dcf6eff7138cc54f937cdbdd89d3c/src/pi-service.ts)

Upstream Pi’s current RPC mode is deliberately a headless embedding boundary: commands arrive as JSON lines on stdin, responses/events leave as JSON lines on stdout, and extension UI requests use a request/response subprotocol. [Pi RPC mode](https://github.com/earendil-works/pi/blob/91585d9a3829831b07560901c4b3e9bbe3b4e35a/packages/coding-agent/src/modes/rpc/rpc-mode.ts) · [Pi RPC types](https://github.com/earendil-works/pi/blob/91585d9a3829831b07560901c4b3e9bbe3b4e35a/packages/coding-agent/src/modes/rpc/rpc-types.ts)

### Reusable patterns

1. Keep the UI behind a narrow semantic driver. pi-gui’s `SessionDriver` is the right shape: create/open/send/cancel/subscribe plus stateful session operations, rather than exposing SDK objects to React. [pi-gui driver interface](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/packages/session-driver/src/index.ts)
2. Make one owner responsible for session lifecycle. pi-gui deduplicates concurrent reopen/create operations and refuses to bind a foreign live lease. [pi-gui supervisor single-flight/lease use](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/packages/pi-sdk-driver/src/session-supervisor.ts)
3. For Noujiro, keep the process owner in Rust and make RPC framing a small, version-aware adapter. The process should inherit the user’s normal Pi environment and selected project `cwd`; it should not expose arbitrary child-process control to the webview. This is an adaptation of Pi’s stdin/stdout contract, not a claim that either GUI already implements it. [Pi RPC mode](https://github.com/earendil-works/pi/blob/91585d9a3829831b07560901c4b3e9bbe3b4e35a/packages/coding-agent/src/modes/rpc/rpc-mode.ts)
4. Treat “SDK reads the same `~/.pi/agent` files” and “the exact installed executable/version runs” as separate guarantees. pi-gui and pi-web provide the first; Pi Code Gui dynamically finds an installed SDK; only spawning the installed CLI gives Noujiro the second. [pi-gui dependency](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/packages/pi-sdk-driver/package.json) · [Pi Code Gui resolver](https://github.com/NimbleTronAI/pi-code-gui/blob/66a5397b5e0dcf6eff7138cc54f937cdbdd89d3c/src/pi-service.ts)

### Patterns not to copy

- Do not make a Next.js HTTP endpoint the trust boundary for local Pi control. pi-web’s route accepts a session id and command body and starts/reuses a process-side SDK wrapper; that is reasonable for a localhost experiment, not equivalent to Tauri command permissions. [pi-web agent route](https://github.com/agegr/pi-web/blob/82f94425e82cec05694b1cfd211842bf592697d5/app/api/agent/%5Bid%5D/route.ts)
- Do not treat an in-process SDK wrapper as a drop-in substitute for the installed CLI. It can drift independently and can have a different Node/module resolution environment. pi-gui’s dependency range demonstrates that coupling. [pi-gui package](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/packages/pi-sdk-driver/package.json)
- Do not copy Pi Code Gui’s broad dynamic-import/`any` strategy into a Rust bridge. It reads private `_extensionRunner` state and directly assumes package-internal file layout. [Pi Code Gui runtime access](https://github.com/NimbleTronAI/pi-code-gui/blob/66a5397b5e0dcf6eff7138cc54f937cdbdd89d3c/src/pi-service.ts)

## 2. Message, event, and state architecture

### Event translation

pi-gui converts SDK events into a small app-owned `SessionDriverEvent` union and serializes transcript updates separately from the global desktop state. Its event reducer updates status, preview, unread state, and timestamps while the transcript cache is maintained per session. [pi-gui session events](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/packages/session-driver/src/index.ts) · [pi-gui event state reducer](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/apps/desktop/electron/app-store-session-state.ts) · [pi-gui timeline event handling](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/apps/desktop/electron/app-store-timeline.ts)

pi-web’s wrapper forwards raw SDK-shaped events and its React hook reduces streaming messages, message ends, tool lifecycle, queue updates, retry, compaction, extension UI, and notices. It also periodically asks the server for state to recover if SSE loses a terminal event. [pi-web wrapper](https://github.com/agegr/pi-web/blob/82f94425e82cec05694b1cfd211842bf592697d5/lib/rpc-manager.ts) · [pi-web hook event reducer](https://github.com/agegr/pi-web/blob/82f94425e82cec05694b1cfd211842bf592697d5/hooks/useAgentSession.ts)

Pi itself emits `agent_end` before it knows whether retry/compaction/queued continuation will occur, and emits `agent_settled` after the whole run is idle. Its `AgentSession` also emits queue, compaction, retry, entry, and session-info events. [Pi AgentSession events](https://github.com/earendil-works/pi/blob/91585d9a3829831b07560901c4b3e9bbe3b4e35a/packages/coding-agent/src/core/agent-session.ts)

### Reusable state rules for Noujiro

- Use a reducer keyed by `sessionRef`, `toolCallId`, entry id, and request id. Keep streaming deltas ephemeral; use Pi’s final message/entry data for reconciliation. This follows pi-web’s late-event guards and polling fallback, while adopting Pi’s durable session model. [pi-web hook reconciliation](https://github.com/agegr/pi-web/blob/82f94425e82cec05694b1cfd211842bf592697d5/hooks/useAgentSession.ts) · [Pi session persistence](https://github.com/earendil-works/pi/blob/91585d9a3829831b07560901c4b3e9bbe3b4e35a/packages/coding-agent/src/core/agent-session.ts)
- Make `agent_settled` the idle boundary, not `agent_end`. [Pi AgentSession settled event](https://github.com/earendil-works/pi/blob/91585d9a3829831b07560901c4b3e9bbe3b4e35a/packages/coding-agent/src/core/agent-session.ts)
- Preserve the full event payload needed for rendering tool arguments, partial results, errors, thinking, compaction, retry, and extension UI. Do not reduce the protocol to “assistant text.” [Pi RPC types](https://github.com/earendil-works/pi/blob/91585d9a3829831b07560901c4b3e9bbe3b4e35a/packages/coding-agent/src/modes/rpc/rpc-types.ts)
- Use a durable cursor for reconnect. Pi’s RPC `get_entries` accepts `since` and returns entries after that id; an unknown cursor is an error. [Pi RPC implementation](https://github.com/earendil-works/pi/blob/91585d9a3829831b07560901c4b3e9bbe3b4e35a/packages/coding-agent/src/modes/rpc/rpc-mode.ts)
- A Tauri channel should carry ordered typed events; `invoke` should carry commands and correlated responses. The browser SSE pattern is useful as a failure model, but Tauri does not need a local HTTP server.

### Extension UI

pi-gui’s SDK driver maps extension dialogs into host requests and keeps pending requests per session; it also exposes status/widgets and handles extension lifecycle around session replacement. [pi-gui extension UI state](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/packages/pi-sdk-driver/src/extension-ui-state.ts) · [pi-gui extension binding](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/packages/pi-sdk-driver/src/session-supervisor.ts)

pi-web goes further than upstream RPC for `custom()` by constructing the returned TUI component, calling `render(width)`, forwarding input, and displaying rendered text lines. That is clever for some text widgets but couples the web UI to Pi’s terminal component shape; it cannot generically turn arbitrary TUI components into accessible React controls. [pi-web custom UI bridge](https://github.com/agegr/pi-web/blob/82f94425e82cec05694b1cfd211842bf592697d5/lib/rpc-manager.ts)

Upstream RPC intentionally degrades custom TUI components, custom headers/footers/editors, autocomplete, and theme mutation. It supports select/confirm/input/editor, notifications, status, string-array widgets, title, and editor text. [Pi RPC UI implementation](https://github.com/earendil-works/pi/blob/91585d9a3829831b07560901c4b3e9bbe3b4e35a/packages/coding-agent/src/modes/rpc/rpc-mode.ts) · [Pi RPC UI types](https://github.com/earendil-works/pi/blob/91585d9a3829831b07560901c4b3e9bbe3b4e35a/packages/coding-agent/src/modes/rpc/rpc-types.ts)

**Adaptation:** implement the documented RPC UI protocol natively; show an explicit unsupported-extension state for TUI-only methods; use `noujiro-` bridge commands only where a real structured operation is needed. Do not silently convert ANSI/TUI text into privileged buttons.

## 3. Projects and session indexing

### pi-gui catalog

pi-gui stores a thin app catalog for workspaces/sessions, while `SessionManager.list(cwd)` remains the discovery source. Its sync pass registers a workspace, maps Pi session metadata, preserves catalog entries when a file cannot be proven missing, and records session-file paths separately from the UI snapshot. [pi-gui session sync](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/packages/pi-sdk-driver/src/session-supervisor.ts) · [pi-gui catalog package](https://github.com/minghinmatthewlam/pi-gui/tree/0f05dcff48b794b58214be616255a3cb418d20fe/packages/catalogs)

This is reusable: projects are canonical working directories, sessions are Pi session ids plus file paths, and display metadata is derived/cacheable. The catalog must never become a second transcript database.

### pi-web index

pi-web’s `listAllSessions()` delegates all-session discovery to Pi’s `SessionManager.listAll()`, caches id-to-path mappings, and derives a project/worktree display grouping from each session’s `cwd`. [pi-web session reader](https://github.com/agegr/pi-web/blob/82f94425e82cec05694b1cfd211842bf592697d5/lib/session-reader.ts) · [pi-web project resolver](https://github.com/agegr/pi-web/blob/82f94425e82cec05694b1cfd211842bf592697d5/lib/worktree.ts)

Its per-session route opens the Pi session, reads entries/tree/leaf, builds context, and optionally includes live runtime state. [pi-web session route](https://github.com/agegr/pi-web/blob/82f94425e82cec05694b1cfd211842bf592697d5/app/api/sessions/%5Bid%5D/route.ts)

### Noujiro rules

- Discover existing sessions for each manually added project; do not invent a Pi project registry.
- Use the documented session header (`cwd`, `id`, `parentSession`) and `SessionManager.list/listAll` semantics for indexing. [Pi session manager](https://github.com/earendil-works/pi/blob/91585d9a3829831b07560901c4b3e9bbe3b4e35a/packages/coding-agent/src/core/session-manager.ts)
- Read malformed/partially written files as unavailable; never repair a live file from the indexer.
- Keep a separate in-memory owner registry `{sessionPath, cwd, pid, version, state, cursor}`.
- Assume one writer per session file. pi-gui’s lease is useful as an advisory same-app warning, but it is not an upstream lock and the Pi CLI does not honor it. [pi-gui lease](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/packages/pi-sdk-driver/src/session-lease.ts)
- Do not call “open the same JSONL in a new process” attach. Pi’s RPC has stdin/stdout ownership, not a listener or attach protocol. [Pi RPC loop](https://github.com/earendil-works/pi/blob/91585d9a3829831b07560901c4b3e9bbe3b4e35a/packages/coding-agent/src/modes/rpc/rpc-mode.ts)

## 4. Tree, fork, and clone

Pi’s session manager represents entries as an append-only parent/child tree with a mutable leaf pointer; `getTree()` is read-only and `branch()`/navigation changes the active leaf. [Pi session tree](https://github.com/earendil-works/pi/blob/91585d9a3829831b07560901c4b3e9bbe3b4e35a/packages/coding-agent/src/core/session-manager.ts)

pi-gui exposes tree retrieval and navigation as driver methods, passes summarization/options to `AgentSession.navigateTree`, and has a richer fork API that can fork before/at/after a selected message and target another workspace/worktree. [pi-gui tree driver](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/packages/pi-sdk-driver/src/pi-sdk-driver.ts) · [pi-gui navigation](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/packages/pi-sdk-driver/src/session-supervisor.ts) · [pi-gui fork/worktree flow](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/apps/desktop/electron/app-store-worktree.ts)

pi-web implements a custom `navigate_tree` command directly against its SDK session and its hook loads context then sends navigation. The hook updates the displayed leaf optimistically before awaiting the command, so a rejected navigation needs a later reload to correct the UI. [pi-web navigation wrapper](https://github.com/agegr/pi-web/blob/82f94425e82cec05694b1cfd211842bf592697d5/lib/rpc-manager.ts) · [pi-web navigation hook](https://github.com/agegr/pi-web/blob/82f94425e82cec05694b1cfd211842bf592697d5/hooks/useAgentSession.ts)

Current upstream RPC exposes `get_tree`, `fork`, `clone`, and `get_fork_messages`, but its command union does not contain `navigate_tree`; navigation exists at the SDK/extension context layer. [Pi RPC commands](https://github.com/earendil-works/pi/blob/91585d9a3829831b07560901c4b3e9bbe3b4e35a/packages/coding-agent/src/modes/rpc/rpc-types.ts) · [Pi SDK navigation binding](https://github.com/earendil-works/pi/blob/91585d9a3829831b07560901c4b3e9bbe3b4e35a/packages/coding-agent/src/modes/rpc/rpc-mode.ts)

**Recommended adaptation:** render the tree from RPC, but perform navigation through a versioned `noujiro-navigate-tree` extension command loaded into Pi, or request an upstream `navigate_tree` RPC command. Reconcile state/tree/entries after the mutation. Fork and clone should use direct RPC commands and then rebind the owner to the returned session identity.

**Rejected:** editing `leafId`, `parentId`, or session entries in JSONL from Noujiro. The public Pi code treats session entries as append-only and owns tree mutation. [Pi session manager](https://github.com/earendil-works/pi/blob/91585d9a3829831b07560901c4b3e9bbe3b4e35a/packages/coding-agent/src/core/session-manager.ts)

## 5. Terminal and PTY

pi-gui’s terminal service is a good host-service reference: it uses `node-pty`, keys roots by web contents/workspace/scope, caps terminal tabs, tracks replay, validates shell executability, resizes PTYs, sends data only to the owner web contents, and kills Unix process groups during disposal. [pi-gui terminal service](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/apps/desktop/electron/terminal-service.ts) · [pi-gui terminal IPC](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/apps/desktop/electron/preload.ts)

That PTY is an **integrated user terminal**, not the Pi agent transport. It preserves shell ANSI behavior and makes terminal-only Pi features available, but it cannot provide semantic agent events. Noujiro should keep the same separation: RPC for the native agent timeline; PTY for an integrated terminal or exact interactive Pi fallback.

The terminal service’s Unix process-group cleanup is macOS-relevant, but it is Node/Electron code and cannot be transplanted into Tauri unchanged. A Tauri implementation needs a Rust PTY backend, resize and SIGINT semantics, child-process-group cleanup, app/window ownership, and a policy for keeping terminals alive across webview reloads.

## 6. File tree, diff, and rendering

### File access

pi-web exposes list/read/download/preview/watch routes and checks requested paths against allowed session/project roots or a session-referenced file. It bounds preview sizes, supports ranges for binary media, and sets a restrictive CSP for generated DOCX preview HTML. [pi-web file route](https://github.com/agegr/pi-web/blob/82f94425e82cec05694b1cfd211842bf592697d5/app/api/files/%5B...path%5D/route.ts) · [pi-web root policy](https://github.com/agegr/pi-web/blob/82f94425e82cec05694b1cfd211842bf592697d5/lib/file-access.ts)

pi-gui keeps file listing/reading in Electron main, validates workspace-relative paths, and returns changed-file/diff data through a narrow preload API. [pi-gui file service](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/apps/desktop/electron/app-store-files.ts) · [pi-gui path resolver](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/apps/desktop/electron/workspace-paths.ts)

**Adaptation:** Rust owns path canonicalization, root containment, symlink policy, size limits, and read-only previews. React receives sanitized metadata/content, not arbitrary filesystem capabilities. The file tree should remain a host view; Pi’s `read/find/grep` tools remain Pi-owned.

### Diff rendering

pi-gui obtains status with `git status --porcelain`, tries unstaged then cached diff, and falls back to `git diff --no-index` for an untracked file. It parses and renders an inline diff in React and exposes only `stageFile` as a mutation. [pi-gui Git diff adapter](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/apps/desktop/electron/app-store-diff.ts) · [pi-gui diff panel](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/apps/desktop/src/diff-panel.tsx) · [pi-gui inline renderer](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/apps/desktop/src/diff-inline.tsx)

This is reusable for Noujiro’s `DESIGN.md` review surface, but status parsing should be more robust than a two-character line parser: support `-z`/porcelain-v2, renames, conflicts, staged-vs-unstaged pairs, binary files, and large-output truncation without losing path boundaries.

## 7. Git status, stage, revert, commit, push, and GitHub PRs

### What was actually found

The inspected pi-gui preload contract exposes `getChangedFiles`, `getFileDiff`, and `stageFile`; its main Git adapter has no commit, push, unstage, revert, or PR operation. [pi-gui IPC contract](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/apps/desktop/src/ipc.ts) · [pi-gui Git adapter](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/apps/desktop/electron/app-store-diff.ts)

pi-web has worktree list/create/remove routes, but its API route inventory contains no Git status/diff/stage/commit/push/PR route. [pi-web worktree route](https://github.com/agegr/pi-web/blob/82f94425e82cec05694b1cfd211842bf592697d5/app/api/worktrees/route.ts) · [pi-web API inventory](https://github.com/agegr/pi-web/tree/82f94425e82cec05694b1cfd211842bf592697d5/app/api)

Pi Code Gui’s inspected source focuses on the Pi/VS Code session and package surfaces; no Git mutation or GitHub PR service appears in its extension commands or Pi service. [Pi Code Gui commands](https://github.com/NimbleTronAI/pi-code-gui/blob/66a5397b5e0dcf6eff7138cc54f937cdbdd89d3c/src/extension.ts) · [Pi Code Gui service](https://github.com/NimbleTronAI/pi-code-gui/blob/66a5397b5e0dcf6eff7138cc54f937cdbdd89d3c/src/pi-service.ts)

Therefore there is no public Pi GUI implementation in this comparison to reuse for commit/push/PR semantics. The absence matters: the reference design’s commit/PR popovers are product requirements, not existing Pi-GUI parity.

### Recommended Noujiro boundary (research recommendation)

Create a separate host Git service, not a Pi bridge and not a React `git` command:

1. Read status/diff through structured, path-safe Git subprocess calls.
2. Stage/unstage individual files and hunks only after explicit user action.
3. Offer revert with a destructive confirmation and a precise scope (unstaged file, staged file, or all changes); never infer “revert” from a refresh.
4. Commit only selected/staged paths, show the exact branch/HEAD before and after, and retain Git stderr in a user-visible diagnostic without leaking credentials.
5. Push with explicit remote/branch and force-push disabled by default. Surface upstream, divergence, and authentication failures.
6. Create a GitHub PR through a deliberately chosen authenticated mechanism—`gh pr create` via a constrained host process or a GitHub API client—with repository/remote validation, base/head selection, draft/title/body confirmation, and browser-open fallback. No inspected Pi GUI currently supplies this behavior.

This should be a Rust/Tauri capability with structured arguments and allowlisted operations. It must not be exposed as arbitrary shell execution. The integrated terminal remains the escape hatch for Git features that are intentionally terminal-only, consistent with the repository’s existing constraints.

## 8. Settings, extensions, skills, prompts, themes, and packages

### pi-gui

pi-gui’s `RuntimeSupervisor` uses Pi’s `SettingsManager`, `AuthStorage`, `ModelRegistry`, `DefaultPackageManager`, and `DefaultResourceLoader`. It refreshes auth/models/resources, implements OAuth callback adaptation, persists model/thinking settings, and toggles skills/extensions using Pi resource metadata rather than editing package files. [pi-gui runtime supervisor](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/packages/pi-sdk-driver/src/runtime-supervisor.ts)

This is the strongest pattern to adapt conceptually: Pi’s managers own resolution and persistence; the GUI displays sanitized snapshots and asks Pi to reload. The limitation is that this is SDK embedding and includes direct settings-manager API assumptions tied to the dependency range. [pi-gui package dependency](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/packages/pi-sdk-driver/package.json)

### pi-web

pi-web exposes a package inventory through `DefaultPackageManager.resolve/listConfiguredPackages`, including scope, filtered/disabled state, installed path, version, and resource counts; its POST handler calls `installAndPersist`, `removeAndPersist`, `update`, and settings flush. [pi-web plugin route](https://github.com/agegr/pi-web/blob/82f94425e82cec05694b1cfd211842bf592697d5/app/api/plugins/route.ts)

Its skills route loads through `DefaultResourceLoader`, but its PATCH handler directly edits `SKILL.md` frontmatter to set `disable-model-invocation`. That preserves surrounding text but bypasses a typed settings/resource mutation model; it should not be treated as a general enable/disable pattern. [pi-web skills route](https://github.com/agegr/pi-web/blob/82f94425e82cec05694b1cfd211842bf592697d5/app/api/skills/route.ts)

### Pi Code Gui

Pi Code Gui exposes package installation/update commands through VS Code commands and dynamically imports the installed SDK, but the host is dependent on VS Code’s command/tree APIs and uses untyped internal access. [Pi Code Gui package commands](https://github.com/NimbleTronAI/pi-code-gui/blob/66a5397b5e0dcf6eff7138cc54f937cdbdd89d3c/src/extension.ts) · [Pi Code Gui dynamic SDK use](https://github.com/NimbleTronAI/pi-code-gui/blob/66a5397b5e0dcf6eff7138cc54f937cdbdd89d3c/src/pi-service.ts)

### Noujiro adaptation

- Direct RPC: model, thinking, queue, compaction, retry, tools, command discovery, skills/prompts invocation, and extension dialogs.
- `noujiro-` bridge extension: tree navigation, resource reload, sanitized settings/resource inventory, runtime tool toggles, scoped models, and persistent trust operations that RPC does not expose.
- Installed Pi CLI, serialized by the host: package install/remove/list/update and exact `pi config` TUI fallback. Pi’s package manager owns npm/git resolution, filters, dependencies, and trust. [Pi package CLI](https://github.com/earendil-works/pi/blob/91585d9a3829831b07560901c4b3e9bbe3b4e35a/packages/coding-agent/src/package-manager-cli.ts) · [Pi package manager](https://github.com/earendil-works/pi/blob/91585d9a3829831b07560901c4b3e9bbe3b4e35a/packages/coding-agent/src/core/package-manager.ts)
- Never show raw API keys, auth file contents, extension source, or full system prompt/context contents in the renderer merely because a settings screen exists.
- A settings write is not necessarily live runtime state. Report whether the operation applies immediately, after Pi reload, or after process restart.

## 9. Security

### Observed strengths

pi-gui’s Electron window enables `contextIsolation`, disables Node integration, enables sandboxing, and exposes a typed preload surface rather than broad renderer Node access. Its external navigation handler accepts only HTTP(S) URLs and denies in-app navigation outside the application URL. [pi-gui window setup](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/apps/desktop/electron/main.ts) · [pi-gui preload](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/apps/desktop/electron/preload.ts)

pi-web’s file route has meaningful root containment, session-reference checks, size limits, and generated-preview CSP. [pi-web file route](https://github.com/agegr/pi-web/blob/82f94425e82cec05694b1cfd211842bf592697d5/app/api/files/%5B...path%5D/route.ts) · [pi-web file access](https://github.com/agegr/pi-web/blob/82f94425e82cec05694b1cfd211842bf592697d5/lib/file-access.ts)

### Observed risks and boundaries

- pi-web’s API-key endpoint accepts a key over POST and writes it through `AuthStorage`, while the inspected routes contain no authentication middleware. Its CLI can bind a configured hostname, so deployment must be treated as a local privileged server, not a safe LAN service. [pi-web API-key route](https://github.com/agegr/pi-web/blob/82f94425e82cec05694b1cfd211842bf592697d5/app/api/auth/api-key/%5Bprovider%5D/route.ts) · [pi-web CLI](https://github.com/agegr/pi-web/blob/82f94425e82cec05694b1cfd211842bf592697d5/bin/pi-web.js)
- Pi Code Gui injects configured provider keys into runtime auth and registers powerful VS Code bridge tools; that is valid for a trusted VS Code extension but not a model for exposing secrets or arbitrary editor actions to a browser renderer. [Pi Code Gui auth/bridge setup](https://github.com/NimbleTronAI/pi-code-gui/blob/66a5397b5e0dcf6eff7138cc54f937cdbdd89d3c/src/pi-service.ts) · [Pi Code Gui bridge tools](https://github.com/NimbleTronAI/pi-code-gui/blob/66a5397b5e0dcf6eff7138cc54f937cdbdd89d3c/src/bridge-tools.ts)
- Pi extensions and Pi tools execute with the user’s local authority. Extension dialogs are not harmless data; they can block the agent, ask for confirmation, or trigger privileged behavior. The upstream RPC implementation makes this explicit through pending dialog promises. [Pi RPC extension UI](https://github.com/earendil-works/pi/blob/91585d9a3829831b07560901c4b3e9bbe3b4e35a/packages/coding-agent/src/modes/rpc/rpc-mode.ts)

### macOS/Tauri security requirements

Noujiro should keep the strongest Electron pattern—isolated renderer and narrow typed bridge—but enforce it with Tauri capabilities and Rust commands: validate canonical project/session paths, constrain Git/file roots, keep child process handles in Rust, configure a restrictive CSP, and never expose arbitrary `spawn`, shell text, auth files, or session-file writes to React. This follows the existing Noujiro integration/security research and is stricter than pi-web’s localhost HTTP boundary.

## 10. macOS and desktop concerns

pi-gui explicitly compensates for Finder/Dock’s minimal PATH by prepending common Homebrew/npm-global locations, and its Electron window uses macOS hidden-inset title bars, traffic-light positioning, sandboxed web preferences, and a packaged native PTY helper. [pi-gui PATH/window setup](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/apps/desktop/electron/main.ts) · [pi-gui terminal native helper handling](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/apps/desktop/electron/terminal-service.ts)

The macOS lesson for Noujiro is not to copy those paths. GUI-launched PATH discovery must be explicit and diagnosable: resolve a configured Pi executable, probe `--version`, display the path/version, and preserve `PI_CODING_AGENT_DIR`, session-dir, shell, and provider environment. Do not guess a Node version-manager install silently.

Tauri-specific consequences:

- Rust owns the Pi child and PTY lifecycles; React sees only typed commands/events.
- The integrated terminal is a separate PTY service and must handle macOS process groups, resize, Ctrl-C, close, and webview reload.
- Tauri capability files and CSP are part of the architecture, not packaging afterthoughts.
- macOS app sandbox/signing/notarization, user-selected folders, executable discovery, and access to `~/.pi/agent` need real packaged-app tests. Electron’s existing packaged test discipline is a useful process reference, not a reason to add Electron. [pi-gui desktop test/package scripts](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/apps/desktop/package.json)

## 11. What is reusable, incomplete, stale, or inappropriate

### Worth adapting

- pi-gui’s thin driver/catalog split, single-flight session reopen, per-session extension UI state, worktree transaction/rollback, PTY owner checks, and typed preload surface. [pi-gui supervisor](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/packages/pi-sdk-driver/src/session-supervisor.ts) · [pi-gui worktree flow](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/apps/desktop/electron/app-store-worktree.ts) · [pi-gui terminal](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/apps/desktop/electron/terminal-service.ts)
- pi-web’s session-file index, state reconciliation after dropped SSE, structured extension dialog mapping, file size/root controls, and package/resource inventory. [pi-web session reader](https://github.com/agegr/pi-web/blob/82f94425e82cec05694b1cfd211842bf592697d5/lib/session-reader.ts) · [pi-web hook](https://github.com/agegr/pi-web/blob/82f94425e82cec05694b1cfd211842bf592697d5/hooks/useAgentSession.ts) · [pi-web plugins](https://github.com/agegr/pi-web/blob/82f94425e82cec05694b1cfd211842bf592697d5/app/api/plugins/route.ts)
- Pi Code Gui’s installed-SDK discovery idea, but only as diagnostic research for executable/version discovery—not as a dependency-injection model. [Pi Code Gui resolver](https://github.com/NimbleTronAI/pi-code-gui/blob/66a5397b5e0dcf6eff7138cc54f937cdbdd89d3c/src/pi-service.ts)

### Incomplete for Noujiro’s target

- pi-gui has no commit/push/revert/PR implementation in the inspected commit. [pi-gui IPC](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/apps/desktop/src/ipc.ts)
- pi-web has no integrated PTY and no full Git review workflow; SSE is a browser transport, not an ideal native IPC boundary. [pi-web agent events](https://github.com/agegr/pi-web/blob/82f94425e82cec05694b1cfd211842bf592697d5/app/api/agent/%5Bid%5D/events/route.ts) · [pi-web API inventory](https://github.com/agegr/pi-web/tree/82f94425e82cec05694b1cfd211842bf592697d5/app/api)
- All three rely on SDK semantics rather than Noujiro’s required exact installed Pi CLI process. [pi-gui package](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/packages/pi-sdk-driver/package.json) · [pi-web package](https://github.com/agegr/pi-web/blob/82f94425e82cec05694b1cfd211842bf592697d5/package.json) · [Pi Code Gui dynamic SDK](https://github.com/NimbleTronAI/pi-code-gui/blob/66a5397b5e0dcf6eff7138cc54f937cdbdd89d3c/src/pi-service.ts)

### Coupled, stale, or inappropriate

- pi-gui’s SDK driver is coupled to its own `SessionDriver`, catalogs, Electron store, and semver dependency; transplanting it would violate Noujiro’s Rust-owned RPC direction. [pi-gui driver](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/packages/pi-sdk-driver/src/pi-sdk-driver.ts)
- pi-web’s custom TUI component-to-text bridge is coupled to terminal component APIs and is not a generic React extension protocol. [pi-web custom UI](https://github.com/agegr/pi-web/blob/82f94425e82cec05694b1cfd211842bf592697d5/lib/rpc-manager.ts)
- pi-web’s HTTP auth/file/package endpoints are inappropriate as-is for a desktop privileged boundary because browser-origin requests are the authority surface and no authentication layer is visible in those handlers. [pi-web auth route](https://github.com/agegr/pi-web/blob/82f94425e82cec05694b1cfd211842bf592697d5/app/api/auth/api-key/%5Bprovider%5D/route.ts) · [pi-web file route](https://github.com/agegr/pi-web/blob/82f94425e82cec05694b1cfd211842bf592697d5/app/api/files/%5B...path%5D/route.ts)
- Pi Code Gui’s private `_extensionRunner` access, dynamic `any` types, VS Code APIs, and application-specific virtual prompts are unsuitable as Noujiro’s stable bridge contract. [Pi Code Gui runtime](https://github.com/NimbleTronAI/pi-code-gui/blob/66a5397b5e0dcf6eff7138cc54f937cdbdd89d3c/src/pi-service.ts)
- Directly editing a skill’s frontmatter or session files from a generic HTTP/UI handler should not be copied. Use Pi’s typed settings/resource/session managers or the installed CLI. [pi-web skills mutation](https://github.com/agegr/pi-web/blob/82f94425e82cec05694b1cfd211842bf592697d5/app/api/skills/route.ts) · [Pi session manager](https://github.com/earendil-works/pi/blob/91585d9a3829831b07560901c4b3e9bbe3b4e35a/packages/coding-agent/src/core/session-manager.ts)

## Recommended Noujiro adaptations

1. **Transport:** Rust supervisor launches the selected installed `pi --mode rpc` with structured argv, selected `cwd`, normal environment, stderr capture, strict JSONL framing, response correlation, and process-tree shutdown. [Pi RPC mode](https://github.com/earendil-works/pi/blob/91585d9a3829831b07560901c4b3e9bbe3b4e35a/packages/coding-agent/src/modes/rpc/rpc-mode.ts)
2. **State:** React reducer consumes semantic event records; Rust owns process state; `get_state` + `get_entries(since)` + `get_tree` reconcile reconnects. Treat `agent_settled` as idle. [Pi AgentSession](https://github.com/earendil-works/pi/blob/91585d9a3829831b07560901c4b3e9bbe3b4e35a/packages/coding-agent/src/core/agent-session.ts) · [Pi RPC](https://github.com/earendil-works/pi/blob/91585d9a3829831b07560901c4b3e9bbe3b4e35a/packages/coding-agent/src/modes/rpc/rpc-mode.ts)
3. **Index:** Manually added project roots are catalog entries; Pi session files are discovered/read-only index data; one Noujiro live owner per session path. pi-gui’s advisory lease can inspire a warning, but is not a Pi lock. [pi-gui lease](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/packages/pi-sdk-driver/src/session-lease.ts)
4. **Tree:** Native tree rendering uses RPC data; a `noujiro-navigate-tree` extension command is the compatibility seam until upstream RPC adds navigation. [Pi RPC types](https://github.com/earendil-works/pi/blob/91585d9a3829831b07560901c4b3e9bbe3b4e35a/packages/coding-agent/src/modes/rpc/rpc-types.ts) · [Pi extension navigation in RPC](https://github.com/earendil-works/pi/blob/91585d9a3829831b07560901c4b3e9bbe3b4e35a/packages/coding-agent/src/modes/rpc/rpc-mode.ts)
5. **Terminal:** Native Tauri PTY is a host service, never the primary agent transport. Use it for terminal-only Pi behavior and exact interactive fallback. pi-gui’s ownership/resize/replay/process-group decisions are the useful reference. [pi-gui terminal](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/apps/desktop/electron/terminal-service.ts)
6. **Review/Git:** build the missing full Git service as a separate capability: status/diff/stage/unstage/revert/commit/push/PR with confirmations, branch/upstream validation, structured subprocesses, and explicit auth/error handling. Do not claim parity based on pi-gui’s stage-only API. [pi-gui IPC](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/apps/desktop/src/ipc.ts)
7. **Resources:** direct RPC for runtime controls; `noujiro-` bridge for reload/settings/resource inventory/tool toggles/trust; installed CLI for package lifecycle. Pi owns package resolution and resource semantics. [Pi package manager](https://github.com/earendil-works/pi/blob/91585d9a3829831b07560901c4b3e9bbe3b4e35a/packages/coding-agent/src/core/package-manager.ts)
8. **Security:** Tauri capabilities/CSP/Rust allowlists replace pi-web’s HTTP trust model; renderer receives sanitized data and no arbitrary process/filesystem/auth capability. Electron’s isolated-preload pattern is a useful analogue. [pi-gui preload](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/apps/desktop/electron/preload.ts)
9. **Compatibility:** probe and display installed Pi path/version; negotiate bridge capabilities; fail closed when commands/events are unavailable; do not silently fall back to a bundled SDK.

## Rejected patterns

- PTY-wrapping interactive Pi as the primary native chat transport: preserves terminal pixels but loses semantic messages, tool state, structured extension dialogs, and native diff/settings rendering.
- Embedding a pinned SDK in Noujiro’s first runtime: useful for a separate app, but violates exact installed-Pi reuse and creates version drift.
- Browser HTTP/SSE as the desktop security boundary: useful for pi-web’s local web use case, but unnecessarily broad for Tauri and risks cross-origin/local-network exposure.
- Writing or repairing Pi JSONL to implement navigation, delete, fork, or attach: session ownership and append/tree semantics belong to Pi.
- Recreating Pi’s package manager, resource loader, OAuth, or trust logic in Noujiro: these are precisely the behaviors that drift with Pi versions.
- Rendering arbitrary TUI extension components as if they were portable React components: RPC explicitly does not serialize that component model.
- Treating process discovery as attach: a PID/session-file scan cannot recover another process’s stdin/stdout or in-memory extension state.

## Unresolved architecture questions

1. What supported installed-Pi version range will Noujiro declare, and how will an independently upgraded CLI be marked incompatible?
2. Is the bridge extension installed globally, project-local, or shipped at a versioned path, and how is its trust/update lifecycle shown?
3. Should tree navigation wait for an upstream RPC command, or should Noujiro ship `noujiro-navigate-tree` immediately?
4. What is the exact policy when external Pi or another Noujiro window is already writing the selected session: refuse, read-only history, fork, or future broker attach?
5. Must session indexing cover every project/session immediately, or can the first release use continue-recent/open-known-session plus manual project discovery?
6. Does “GitHub PR creation” mean `gh` CLI reuse, direct GitHub API, or both? Where do GitHub credentials live, and how are remote ownership/base branch/fork permissions confirmed?
7. What are the safe semantics for revert: file-level, hunk-level, staged-only, worktree-wide, and recovery/undo?
8. Can commit/push/PR operations run while Pi is active, or must Noujiro require `agent_settled` and serialize against package/settings/session operations?
9. Which extension UI methods are required for the first supported extension set, and what visible fallback is required for `custom()`, footer/header/editor components, theme access, or terminal input?
10. Should Noujiro’s native theme/settings intentionally differ from Pi TUI theme settings, and which settings require reload versus process restart?
11. How will macOS packaged builds discover Node-managed Pi installations and access the user’s `~/.pi/agent` without silently changing PATH or trust?
12. What is the privacy policy for cross-project session indexing, exported HTML/JSONL, diff contents, GitHub PR bodies, extension widgets, and diagnostics?

## Source index

- Pi official RPC: [rpc-mode.ts](https://github.com/earendil-works/pi/blob/91585d9a3829831b07560901c4b3e9bbe3b4e35a/packages/coding-agent/src/modes/rpc/rpc-mode.ts), [rpc-types.ts](https://github.com/earendil-works/pi/blob/91585d9a3829831b07560901c4b3e9bbe3b4e35a/packages/coding-agent/src/modes/rpc/rpc-types.ts)
- Pi official runtime/session: [agent-session.ts](https://github.com/earendil-works/pi/blob/91585d9a3829831b07560901c4b3e9bbe3b4e35a/packages/coding-agent/src/core/agent-session.ts), [session-manager.ts](https://github.com/earendil-works/pi/blob/91585d9a3829831b07560901c4b3e9bbe3b4e35a/packages/coding-agent/src/core/session-manager.ts), [sdk.ts](https://github.com/earendil-works/pi/blob/91585d9a3829831b07560901c4b3e9bbe3b4e35a/packages/coding-agent/src/core/sdk.ts)
- Pi official resources/packages: [package-manager.ts](https://github.com/earendil-works/pi/blob/91585d9a3829831b07560901c4b3e9bbe3b4e35a/packages/coding-agent/src/core/package-manager.ts), [package-manager-cli.ts](https://github.com/earendil-works/pi/blob/91585d9a3829831b07560901c4b3e9bbe3b4e35a/packages/coding-agent/src/package-manager-cli.ts)
- pi-gui: [session supervisor](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/packages/pi-sdk-driver/src/session-supervisor.ts), [runtime supervisor](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/packages/pi-sdk-driver/src/runtime-supervisor.ts), [lease](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/packages/pi-sdk-driver/src/session-lease.ts), [terminal](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/apps/desktop/electron/terminal-service.ts), [Git diff](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/apps/desktop/electron/app-store-diff.ts), [IPC/preload](https://github.com/minghinmatthewlam/pi-gui/blob/0f05dcff48b794b58214be616255a3cb418d20fe/apps/desktop/electron/preload.ts)
- pi-web: [RPC manager](https://github.com/agegr/pi-web/blob/82f94425e82cec05694b1cfd211842bf592697d5/lib/rpc-manager.ts), [session reader](https://github.com/agegr/pi-web/blob/82f94425e82cec05694b1cfd211842bf592697d5/lib/session-reader.ts), [agent SSE](https://github.com/agegr/pi-web/blob/82f94425e82cec05694b1cfd211842bf592697d5/app/api/agent/%5Bid%5D/events/route.ts), [files](https://github.com/agegr/pi-web/blob/82f94425e82cec05694b1cfd211842bf592697d5/app/api/files/%5B...path%5D/route.ts), [plugins](https://github.com/agegr/pi-web/blob/82f94425e82cec05694b1cfd211842bf592697d5/app/api/plugins/route.ts)
- Pi Code Gui: [service](https://github.com/NimbleTronAI/pi-code-gui/blob/66a5397b5e0dcf6eff7138cc54f937cdbdd89d3c/src/pi-service.ts), [extension commands](https://github.com/NimbleTronAI/pi-code-gui/blob/66a5397b5e0dcf6eff7138cc54f937cdbdd89d3c/src/extension.ts), [bridge tools](https://github.com/NimbleTronAI/pi-code-gui/blob/66a5397b5e0dcf6eff7138cc54f937cdbdd89d3c/src/bridge-tools.ts)
