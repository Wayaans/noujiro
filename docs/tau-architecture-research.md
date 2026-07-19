# Tau architecture research

**Issue:** [#8](https://github.com/Wayaans/noujiro/issues/8)  
**Date:** 2026-07-19  
**Planning only:** no Noujiro implementation is proposed here.

## Scope and evidence boundary

This review reads the current [`deflating/tau`](https://github.com/deflating/tau) tree at immutable commit [`f68152d5435bb7175613d5de76f7b3638cce0a96`](https://github.com/deflating/tau/tree/f68152d5435bb7175613d5de76f7b3638cce0a96), not `main` links. Tau describes itself as a browser mirror of an already-running Pi TUI, with no separate server and the extension acting as the server ([README](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/README.md#L1-L20), [architecture](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/README.md#L138-L151)).

The Noujiro boundary used for this decision is [`docs/PRODUCT.md`](PRODUCT.md): macOS-only Tauri + React, one Noujiro-owned Pi process per live session, installed Pi rather than an embedded runtime, native host Git/files/PTY, and no direct live-session-file mutation. The visual and pane requirements remain [`DESIGN.md`](../DESIGN.md); Tau's web layout is not a visual source.

## Executive decision

**Reuse Tau's semantic split, not its transport.** Pi should remain the authority for session state, event meaning, tools, model selection, compaction, and queued delivery. Noujiro should own a narrow Rust supervisor and native Tauri IPC around the installed `pi --mode rpc`; React should consume a reducer-friendly event model. Use Tau as evidence that one Pi runtime can serve multiple views and that a session index can be read separately from the live stream. Reject Tau's embedded HTTP/WebSocket server, browser-origin command authority, broad filesystem routes, direct session-file mutation, LAN/Tailscale exposure, and ad-hoc process registry.

## What Tau actually couples together

### Runtime and ownership

Tau loads as a Pi extension and creates `http.Server` plus `WebSocketServer` inside the Pi process ([imports and factory](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/extensions/mirror-server.ts#L13-L20), [server state](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/extensions/mirror-server.ts#L217-L245)). It retains one mutable `latestCtx`, then executes browser commands against that context and the Pi extension API ([context and command handler](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/extensions/mirror-server.ts#L223-L229), [commands](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/extensions/mirror-server.ts#L491-L520)). The server follows the Pi session lifecycle and is stopped on `session_shutdown` ([startup/cleanup](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/extensions/mirror-server.ts#L1713-L1739)).

This is a strong **Pi-owned runtime** model, but it is tightly coupled in three ways:

1. The web server and Pi agent share one Node process and extension context.
2. The browser can call privileged Pi methods directly through a hand-written command switch.
3. A single `latestCtx` is the authority; browser clients are views of that one runtime, not independently supervised sessions.

Tau adds a PID/file registry under `~/.pi/tau-instances` and uses `ps`, `pgrep`, `lsof`, and `SIGTERM` to identify or kill stale instances ([registry](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/extensions/mirror-server.ts#L85-L124), [zombie detection](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/extensions/mirror-server.ts#L132-L169)). That is an operational workaround for Tau's multi-terminal use case, not a session ownership protocol.

### Events, snapshots, and mirrored state

The extension subscribes to a selected list of agent, turn, message, tool, compaction, retry, and model events and broadcasts each event to every connected client ([event subscriptions](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/extensions/mirror-server.ts#L340-L357)). A newly connected browser receives a complete `mirror_sync` snapshot containing `sessionManager.getEntries()`, model, thinking level, name, session file, streaming state, and context usage ([snapshot](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/extensions/mirror-server.ts#L465-L485); [connection handling](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/extensions/mirror-server.ts#L1568-L1598)).

The browser keeps separate transient maps for messages and tool calls ([state manager](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/public/state.js#L1-L85)) and renders streamed message/tool events ([event reducer](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/public/app.js#L202-L257), [tool lifecycle](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/public/app.js#L384-L418)). Reconnect is exponential WebSocket reconnect followed by another full snapshot; there is no durable event cursor or `since` reconciliation ([client reconnect](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/public/websocket-client.js#L1-L104)).

**Reuse:** Pi-owned event meaning, a full initial snapshot, explicit tool-call identity, and a UI reducer.  
**Improve:** Rust must preserve ordered typed events, correlate requests, and recover with Pi RPC `get_state` plus `get_entries({ since })`; `agent_settled` must be the idle boundary. Pi 0.80.10 exposes those fields and commands in its RPC types ([RPC state/commands](https://github.com/earendil-works/pi/blob/8dc78834cde4e329284cf505f9e3f99763df5529/packages/coding-agent/src/modes/rpc/rpc-types.ts#L21-L104), [entries/tree responses](https://github.com/earendil-works/pi/blob/8dc78834cde4e329284cf505f9e3f99763df5529/packages/coding-agent/src/modes/rpc/rpc-types.ts#L175-L208), [settled subscription](https://github.com/earendil-works/pi/blob/8dc78834cde4e329284cf505f9e3f99763df5529/packages/coding-agent/src/modes/rpc/rpc-mode.ts#L347-L359)).

### Sessions, projects, and queues

Tau discovers historical sessions by scanning the configured Pi sessions directory, decoding directory names, parsing JSONL, and grouping sessions by project ([session list](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/extensions/mirror-server.ts#L1221-L1265), [header parser](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/extensions/mirror-server.ts#L1318-L1368)). Historical sessions are loaded through a JSON endpoint and are intended to be read-only in the browser. The live session is selected by `sessionFile`; if another Tau instance owns it, the browser reconnects to that instance; otherwise switching historical sessions is disabled/no-op in mirror mode ([session switch](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/public/app.js#L1125-L1214)).

Tau's queue is mostly a **browser-local presentation queue**: while `state.isStreaming`, the browser stores prompt objects in `messageQueue`, displays cancel buttons, and flushes one prompt after it observes the agent end ([queue](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/public/app.js#L647-L721)). The server separately maps a prompt during streaming to Pi's `steer` or `followUp` delivery mode ([prompt handling](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/extensions/mirror-server.ts#L530-L578)). This creates two queue authorities: browser timing and Pi delivery semantics. A reload can lose the browser queue, and an optimistic send has no durable command acknowledgement beyond the hand-written response.

**Reuse:** read-only session catalog shape, project grouping, live indicator, and historical read-only mode.  
**Improve:** make project bookmarks Noujiro-owned, session metadata Pi-derived, and ownership explicit in Rust. Use direct Pi queue commands and state (`set_steering_mode`, `set_follow_up_mode`, `pendingMessageCount`) rather than a React-only queue; those are current RPC capabilities ([queue RPC types](https://github.com/earendil-works/pi/blob/8dc78834cde4e329284cf505f9e3f99763df5529/packages/coding-agent/src/modes/rpc/rpc-types.ts#L40-L42), [state](https://github.com/earendil-works/pi/blob/8dc78834cde4e329284cf505f9e3f99763df5529/packages/coding-agent/src/modes/rpc/rpc-types.ts#L92-L104)).  
**Reject:** treating a PID scan or opening a JSONL path as attach. Noujiro's existing one-writer policy is stricter and safer.

### Files and diffs

Tau has three different file surfaces:

- Session history is read from JSONL and returned in full ([session endpoint](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/extensions/mirror-server.ts#L1279-L1316)).
- The file browser accepts a requested absolute path, lists it, returns absolute paths and metadata, and opens arbitrary paths with the platform opener ([file listing](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/extensions/mirror-server.ts#L1380-L1415), [open route](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/extensions/mirror-server.ts#L994-L1040)).
- The “diff” is not a Git diff. It is a client-side rendering of `oldText` and `newText` in an `edit` tool call ([edit detection](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/public/tool-card.js#L22-L49), [diff renderer](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/public/tool-card.js#L270-L291)).

Tau also exposes direct session deletion by `fs.unlinkSync` without an ownership check or Trash workflow ([delete route](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/extensions/mirror-server.ts#L1090-L1108)). Its session and file routes skip malformed JSON lines rather than treating a partially-written live file as an explicit unavailable state ([parsing](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/extensions/mirror-server.ts#L1288-L1316)).

**Reuse:** keep session history read-only and let Pi own live session mutation. Keep edit-tool details useful for a tool-event view.  
**Improve:** Rust must canonicalize paths, enforce approved-root containment and symlink policy, bound file/output sizes, and distinguish staged/unstaged/untracked/binary/rename Git state. Git review, revert, commit, push, and PRs remain a separate typed host service.  
**Reject:** arbitrary renderer paths, direct JSONL mutation/deletion, and calling tool text a repository diff.

### Authentication and remote/browser access

Tau defaults to `0.0.0.0:3001`, advertises a LAN address, detects a Tailscale `100.x` address, and provides QR links ([defaults](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/extensions/mirror-server.ts#L21-L50), [listen/remote URLs](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/extensions/mirror-server.ts#L1541-L1706)). The README explicitly presents phone/tablet/other-monitor access ([remote use](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/README.md#L13-L20)).

Authentication is optional HTTP Basic Auth. Credentials come from plain settings or environment variables; the same gate covers HTTP and WebSocket when enabled, but `/api/health` is unauthenticated ([README auth](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/README.md#L91-L119), [auth check](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/extensions/mirror-server.ts#L189-L215), [HTTP/upgrade gates](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/extensions/mirror-server.ts#L799-L814)). The API adds `Access-Control-Allow-Origin: *` ([CORS](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/extensions/mirror-server.ts#L858-L870)), and the browser can toggle authentication through the same command surface ([auth commands](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/extensions/mirror-server.ts#L779-L795)). The transport is plain `http://`, not a Tauri capability boundary or a TLS service.

This remote design is outside Noujiro's local-only macOS scope. **Reject all of it:** no listening socket, QR/Tailscale discovery, browser HTTP auth, CORS authority, or network-facing Pi command surface. Local Tauri IPC and Rust-owned handles provide a smaller and stronger trust boundary. If remote access becomes a future product requirement, it needs a separately designed authenticated transport; Tau's Basic Auth is not a substitute.

## Pi 0.80.10 compatibility check

The installed executable is `/Users/wayanary/.nvm/versions/node/v24.18.0/bin/pi`, reports **0.80.10**, and requires Node `>=22.19.0`. The package metadata at the matching upstream commit [`8dc78834cde4e329284cf505f9e3f99763df5529`](https://github.com/earendil-works/pi/tree/8dc78834cde4e329284cf505f9e3f99763df5529) identifies the package as `@earendil-works/pi-coding-agent` ([package metadata](https://github.com/earendil-works/pi/blob/8dc78834cde4e329284cf505f9e3f99763df5529/packages/coding-agent/package.json#L1-L15), [engine](https://github.com/earendil-works/pi/blob/8dc78834cde4e329284cf505f9e3f99763df5529/packages/coding-agent/package.json#L75-L88)).

Tau's extension imports `@mariozechner/pi-coding-agent` ([Tau import](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/extensions/mirror-server.ts#L13-L20)), while its package manifest declares only `ws` and `qrcode` and no Pi dependency ([Tau package](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/package.json#L1-L30)). The installed 0.80.10 environment contains the `@earendil-works` package, not the imported `@mariozechner/pi-coding-agent`; therefore **this immutable Tau commit is not loadable as-is against installed Pi 0.80.10**.

After fixing that import, most of Tau's extension calls have current counterparts: lifecycle events, `registerCommand`, `sendUserMessage`, model/thinking setters, context state, and compaction callbacks remain in the current extension API ([current extension context](https://github.com/earendil-works/pi/blob/8dc78834cde4e329284cf505f9e3f99763df5529/packages/coding-agent/src/core/extensions/types.ts#L292-L296), [message delivery](https://github.com/earendil-works/pi/blob/8dc78834cde4e329284cf505f9e3f99763df5529/packages/coding-agent/src/core/extensions/types.ts#L1402-L1426), [tree/session lifecycle API](https://github.com/earendil-works/pi/blob/8dc78834cde4e329284cf505f9e3f99763df5529/packages/coding-agent/src/core/extensions/types.ts#L360-L450)). There is at least one additional payload incompatibility: Tau sends images as `{ type: "image", data, mimeType }` ([browser payload](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/public/app.js#L653-L665)), while Pi 0.80.10 documents `{ type: "image", source: { type: "base64", mediaType, data } }` ([current Pi example](https://github.com/earendil-works/pi/blob/8dc78834cde4e329284cf505f9e3f99763df5529/packages/coding-agent/docs/extensions.md#L1402-L1426)). Compatibility must therefore be capability/version-tested, not inferred from similar method names.

## Noujiro decision matrix

| Tau pattern | Decision | Noujiro adaptation |
|---|---|---|
| Pi process owns agent/session semantics | **Reuse** | Spawn the installed Pi in RPC; Pi remains the writer and authority. |
| Event fan-out plus initial state snapshot | **Reuse, improve** | Rust typed channel; React reducer; reconcile from durable RPC entries cursor. |
| One `latestCtx` and browser command switch | **Reject** | Per-session Rust owner registry and typed Tauri commands; no raw context in React. |
| JSONL session scan and project grouping | **Reuse, improve** | Read-only index, canonical `cwd`/session identity, malformed-file handling, no writes. |
| Browser-local message queue | **Reject** | Use Pi RPC queue modes and pending counts; retain only presentation state locally. |
| Tool-call old/new text display | **Reuse narrowly** | Render Pi tool events; obtain actual Git diffs from a separate Rust Git service. |
| Direct file browser/open APIs | **Reject as-is** | Root-contained Rust file service with size and symlink rules. |
| Direct `unlink` session deletion | **Reject** | Ownership check, confirmation, and Trash workflow per PRODUCT.md. |
| Embedded HTTP + WebSocket | **Reject** | Installed `pi --mode rpc` over Rust-owned stdin/stdout; Tauri Channel to React. |
| Basic Auth, CORS, LAN/Tailscale/QR | **Reject** | Not part of local-only macOS Noujiro. |
| PID registry and zombie killing | **Improve, do not copy** | Rust tracks children it started; never kill arbitrary/external Pi processes. |
| Extension UI dialogs | **Reuse conceptually** | Use documented Pi RPC extension UI requests; unsupported TUI components remain explicit. |

## Planned architecture implied by this research

1. **Supervisor:** one Rust-owned installed-Pi RPC child per live session path; explicit executable/version probe; inherited Pi environment and selected `cwd`; no attach claim.
2. **Protocol:** strict JSONL on the child boundary, response IDs, stderr separation, typed Tauri channel, and capability negotiation against the installed Pi version/bridge.
3. **State:** initial `get_state`/`get_entries`/`get_tree`, event reducer keyed by session and tool-call IDs, and reconnect via `get_entries(since)`; final persisted entries outrank dropped deltas.
4. **Sessions:** Noujiro project bookmarks plus a read-only Pi session catalog. Never write or repair Pi session JSONL. Existing external owners get read-only/fork/take-ownership choices, not process killing.
5. **Queues:** direct RPC prompts, steering, follow-up, queue modes, abort, retry, compaction, and `agent_settled`; no renderer-only delivery authority.
6. **Files/Git:** Rust path-safe files and a separate typed Git/review service. Tool edit previews are not Git status/diff.
7. **Remote boundary:** local Tauri/macOS only. No HTTP server, browser auth, network listener, or remote session discovery.

This preserves what Tau proves useful—Pi as the semantic runtime with multiple views—while fitting Noujiro's installed-Pi, local-only, single-writer product contract.

## Sources inspected

- Tau immutable tree: [`f68152d5435bb7175613d5de76f7b3638cce0a96`](https://github.com/deflating/tau/tree/f68152d5435bb7175613d5de76f7b3638cce0a96)
- Tau primary sources: [`README.md`](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/README.md), [`extensions/mirror-server.ts`](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/extensions/mirror-server.ts), [`public/app.js`](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/public/app.js), [`public/websocket-client.js`](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/public/websocket-client.js), [`public/session-sidebar.js`](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/public/session-sidebar.js), [`public/tool-card.js`](https://github.com/deflating/tau/blob/f68152d5435bb7175613d5de76f7b3638cce0a96/public/tool-card.js)
- Pi 0.80.10 matching source commit: [`8dc78834cde4e329284cf505f9e3f99763df5529`](https://github.com/earendil-works/pi/tree/8dc78834cde4e329284cf505f9e3f99763df5529)
- Noujiro constraints: [`docs/PRODUCT.md`](PRODUCT.md), [`docs/pi-gui-integration-research.md`](pi-gui-integration-research.md), [`docs/public-pi-gui-research.md`](public-pi-gui-research.md), [`DESIGN.md`](../DESIGN.md)
