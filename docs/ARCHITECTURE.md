# Noujiro Architecture

**Status:** architecture design and consistency review complete; awaiting explicit user approval. This document does not authorize implementation.

**Product boundary:** Noujiro is a macOS-native Tauri + React client for the user's installed Pi executable. It is not a Pi fork, replacement runtime, embedded SDK, or second transcript database.

**Authority:** `docs/PRODUCT.md` is the product decision record. `docs/pi-gui-integration-research.md`, `docs/pi-feature-parity.md`, `docs/public-pi-gui-research.md`, `DESIGN.md`, `AGENTS.md`, and the current Tauri scaffold provide the implementation constraints and evidence for this design.

## 1. Architectural decisions

### 1.1 Runtime shape

```text
React renderer
  │ typed Tauri commands + one ordered Tauri channel
  ▼
Rust application modules
  ├─ Pi discovery/capability adapter
  ├─ Pi RPC supervisor ── strict JSONL ── installed `pi --mode rpc`
  │                         └─ conditional owner-only JSONL socket ── bundled `noujiro-bridge`
  ├─ read-only project/session catalog ── Pi session JSONL
  ├─ ownership/handoff coordinator
  ├─ PTY terminal manager
  ├─ Git/gh workspace adapter
  ├─ worktree lifecycle adapter
  ├─ settings/resource coordinator
  └─ lifecycle/update/notification coordinator

Pi-owned data: configuration, credentials, resources, sessions, agent mutations
Noujiro-owned data: bookmarks, archive metadata, UI preferences, process ownership, diagnostics, worktree records
```

The external seam is the Tauri IPC seam. React never receives a child-process handle, raw stdin/stdout, bridge socket path or token, arbitrary executable spawning, arbitrary shell execution, credentials, or permission to write Pi session files. Rust owns process and filesystem authority and exposes small typed interfaces. Direct documented Pi RPC remains preferred and is the only agent/message transport; the conditional socket carries only structured bridge data and correlated bridge-operation results.

A **module** may contain smaller internal modules and adapters. Those internal seams are test seams, not renderer contracts. The external interface of every module includes its states, ordering constraints, error modes, and persistence ownership.

### 1.2 Required invariants

1. Every live session has at most one Noujiro-owned Pi process.
2. Noujiro never attaches to an arbitrary Pi process. Process discovery is not attach; opening a session file in a new process is resume, not attach.
3. Noujiro never permits two known writers to the same session file. Cross-process protection against external Pi is best-effort because Pi exposes no documented session lock or ownership lease.
4. Pi owns session JSONL mutation. Noujiro may read documented session data, but never edits `parentId`, `leafId`, entries, messages, labels, or summaries directly.
5. Pi RPC stdout is protocol-only strict JSONL. Diagnostics belong on stderr and local diagnostics storage.
6. `agent_settled`, not merely `agent_end`, is the stable idle boundary for mutation, handoff, Git mutation, and notifications.
7. A lost request response is unknown, not safe to retry. Reconcile with Pi state and durable entries before deciding what happened.
8. Native React renders semantic Pi events, not ANSI terminal frames. PTY is a separate host capability and an exact interactive fallback.
9. Pi's installed executable, configuration, credentials, resources, and session semantics remain authoritative. Noujiro does not silently substitute a bundled Pi or SDK.
10. Project trust is explicit. Noujiro never silently passes `--approve` or persists a trust decision.
11. Host Git and GitHub operations are typed operations, not arbitrary shell execution.
12. Pi extensions run with the user's local authority. Extension UI requests require visible handling and are not trusted merely because they arrive as data.
13. The renderer receives sanitized, bounded data. Prompts, responses, diffs, tool arguments, API keys, environment variables, and credential contents do not enter normal logs.
14. The native visual surface follows `DESIGN.md`; Pi TUI themes never override Noujiro's native theme.
15. The conditional bridge socket is created and exposed only by Rust for one owned Pi process. It has an owner-only runtime path, a random per-process token, a versioned correlated JSONL protocol, bounded I/O, and no role in agent, message, event, or transcript transport.

### 1.3 Current scaffold and target delta

The current scaffold is intentionally thin:

- `src-tauri/src/lib.rs` exposes only `greet` and registers `tauri-plugin-opener`.
- `src-tauri/src/main.rs` is already a thin passthrough to `noujiro_lib::run()`.
- `src-tauri/Cargo.toml` contains Tauri, opener, Serde, and JSON; it has no process/PTY implementation.
- `src-tauri/capabilities/default.json` grants `core:default` and `opener:default` only.
- `src-tauri/tauri.conf.json` has an 800 × 600 window and `security.csp: null`.
- The frontend is a Vite React shell with no Pi state or Tauri domain interface.

The target architecture does not require exposing the Tauri shell plugin to React. The Pi supervisor and Git/worktree adapters are narrowly scoped Rust implementations. Any future plugin use requires an explicit capability entry and current Tauri documentation review. A restrictive CSP and production window geometry must be established before shipping; the current `csp: null` is not a production invariant.

## 2. Module map

| Module | Small external interface | Primary authority | Noujiro persistence |
|---|---|---|---|
| Installed-Pi discovery and capabilities | Resolve, probe, negotiate, explain compatibility | Installed executable and its documented RPC/extension behavior | Selected executable path/version and compatibility observations in app settings |
| Rust Pi RPC supervisor | Start, send typed RPC, subscribe, reconcile, stop | One installed Pi child per session | Volatile owner/process state; diagnostics and last-known cursors may be cached |
| Read-only project/session catalog | Add, refresh, list, inspect, archive, trash after ownership check | Pi session files and manually added project roots | Project bookmarks, archive metadata, UI display cache |
| Bundled `noujiro-bridge` extension | Versioned Noujiro commands loaded into owned Pi only; conditional structured-data adapter | Documented Pi extension interfaces, direct RPC, and the Rust-only socket seam | None in session files; bridge version is bundled resource |
| Ownership/handoff state machine | Claim, release, hand off, reconcile, resolve conflict | Noujiro process registry plus user assertion for external Pi | Runtime ownership only; no false durable lock |
| PTY terminal manager | Open, write, resize, subscribe, close, hand off | OS PTY and interactive Pi/shell process | No transcript persistence; terminal tabs may have app-owned UI metadata |
| Git/`gh` workspace | Read status/diff; stage, revert, commit, push, PR | Installed `git` and `gh` | No credentials; optional UI draft preferences only |
| Worktree lifecycle | Plan, create, inspect, remove, reconcile | Git worktree/branch state | Noujiro worktree records; Git remains source of truth |
| Settings/resource coordinator | Read/update scoped settings, inventory, install/remove/update, reload | Pi settings/package/resource managers and installed CLI | App settings separate from Pi settings; no duplicate resource database |
| App update/lifecycle/notifications | Update Pi, close/hide, quit, notify, menu-bar projection | Installed Pi CLI and macOS lifecycle | App preferences, notification settings, diagnostics |
| Frontend state reducer | Dispatch domain events, issue typed intents, derive view state | Tauri snapshots/events and user intents | Renderer memory; durable values belong to backend owners |

## 3. Module interfaces and invariants

### 3.1 Installed-Pi discovery and capabilities module

**Purpose and depth:** Hide macOS GUI environment differences, executable selection, version probing, and capability negotiation behind a small compatibility result. Callers do not search PATH, parse shell output, or infer support from a version string.

**Interface:**

- `discover()` — try, in order: previously saved explicit path; Noujiro's process `PATH`; `/bin/zsh -lic 'command -v pi'`; manual executable selection.
- `probe(path)` — run the selected executable with structured argv `--version`, capture sanitized stdout/stderr, canonicalize the executable path, and return path/version.
- `negotiate(path, version)` — start a short-lived capability probe or use the supervisor's first handshake to verify documented RPC commands, extension UI support, the bundled bridge command set, and the owner-only bridge socket protocol/version.
- `explain(capability)` — return supported, unsupported, degraded, untested, or blocked with a user-readable reason.
- `selected()` / `forget()` — read or explicitly replace the saved selection; never silently replace it.

**States:** `unresolved → resolving → candidate_found → probing → compatible | degraded | incompatible | missing | permission_denied`. A disappeared selected path remains `missing` until the user chooses another path.

**Ordering constraints:** Path resolution precedes every Pi process start. Probe precedes saving a new selection. Capability negotiation precedes presenting a native feature as enabled. A newer version is allowed only when required capabilities pass; version `0.80.6` is the initial tested baseline.

**Errors:** no candidate, path not executable, `--version` failure, malformed version output, inaccessible user environment, unsupported RPC command, bridge absent, bridge version/socket mismatch, socket permission or handshake failure, untested version. Errors must preserve enough sanitized command/status detail for Settings and diagnostics without exposing environment values.

**Persistence ownership:** The module owns the selected canonical executable path, observed version, and compatibility result in Noujiro app settings. It does not persist Pi credentials, models, resources, or sessions.

**Security/path rules:** Manual selection must target an executable file. Start arguments are an argv vector, never a shell string. The module must not guess a Node version-manager path after selection disappears. The child inherits the normal user environment unless a deliberate, visible setting changes it.

**Test seam:** An executable-discovery adapter with fake PATH/login-shell/manual-selection results; a probe adapter returning version/stdout/stderr; capability fixtures for Pi 0.80.6, newer compatible Pi, missing bridge, socket protocol mismatch, and malformed protocol. No test needs a real model provider.

### 3.2 Rust Pi RPC supervisor

**Purpose and depth:** Own all installed Pi RPC child processes, strict JSONL framing, request correlation, stderr capture, session binding, reconnect reconciliation, and graceful process-tree shutdown. React sees a semantic session interface rather than process mechanics.

**Interface:**

- `start(sessionSpec, channel)` — lazily start one owned `pi --mode rpc` child for a selected project/session.
- `send(sessionRef, typedCommand)` — send only documented RPC commands or a bridge invocation intent; return acceptance, immediate response, structured bridge result, or an unknown result.
- `snapshot(sessionRef)` — request/retrieve `get_state`, `get_entries`, `get_tree`, and relevant stats.
- `subscribe(sessionRef, channel)` — attach or replace a renderer subscriber without stopping the child.
- `reconcile(sessionRef, cursor)` — use `get_state`, `get_entries({ since })`, and `get_tree`; fall back to a full entry reload when the cursor is unknown.
- `stop(sessionRef, reason)` — abort, wait for settlement/process exit, then terminate the remaining process tree only if required.
- `owners()` — expose sanitized ownership and process state to the ownership module.

**Process states:** `starting → ready → idle → running → settling → stopped`; exceptional states are `startup_failed`, `protocol_failed`, `crashed`, `blocked_on_extension_ui`, `handoff_pending`, and `conflicted`.

**JSONL invariants:**

- Read bytes through an incremental UTF-8 decoder.
- Split records on LF only; strip an optional trailing CR.
- Never use a generic reader that treats Unicode line separators as delimiters.
- Parse one complete JSON object per record.
- Keep stdout protocol-only; capture stderr separately.
- Correlate only `type: "response"` records by caller-supplied id. Events have no request id.
- Route `extension_ui_response` by its extension request id.
- Direct Pi RPC is the only transport for agent prompts, messages, tool events, and transcript data. The conditional bridge socket is never used for those records.
- Enforce a bounded payload policy without silently truncating a protocol record; over-limit input is a protocol failure.
- Treat tool progress as accumulated snapshots, not deltas.

**Event ordering:** Startup sends `get_state`, `get_entries`, and `get_commands` before rendering. The reducer can display streaming deltas, but final message/entry data is authoritative. `agent_end` may be followed by retry, compaction recovery, or queued work; only `agent_settled` releases the idle invariant. After session switch, fork, clone, tree navigation, or reload, reconcile state, entries, and tree before declaring the new view authoritative.

**Multi-session invariant:** The supervisor has a map keyed by canonical session path/session identity. Selecting a sidebar row changes the renderer subscription only; it does not stop unrelated owned children. A session is not started merely because its history is selected; it starts on prompt or explicit resume.

**Errors:** child cannot spawn, cwd invalid, broken pipe, invalid JSON, unexpected response command, lost response, child exit, provider failure, unknown cursor, extension dialog timeout/loss, incompatible event shape, bridge socket permission/path failure, bridge protocol mismatch, bridge disconnect, and bridge backpressure. A lost prompt response is never automatically replayed. A lost structured bridge result is unknown and is not automatically replayed when the operation may have side effects. A protocol parse error stops acceptance of further records and requires explicit recovery.

**Persistence ownership:** Process handles, PID, RPC request map, live state, subscribers, ownership, bridge socket endpoint, and bridge token are in memory. The durable session file and entries remain Pi-owned. A last-known entry cursor may be cached for reconnect, but it is not a transcript or authority. The socket is removed when its owned Pi process ends.

**Security/path rules:** The supervisor accepts only a canonical project cwd and a session path approved by the catalog/ownership module. It passes structured argv, selected session options, normal Pi environment, and the bundled bridge path. Only when capability negotiation or an operation requires structured bridge data does it create a fresh owner-only runtime directory/socket, pass only the socket path and cryptographically random per-process token through private environment variables, and keep both out of renderer state and diagnostics. It never exposes arbitrary process controls or the socket to React.

**Bridge socket lifecycle:** Rust creates and listens on one socket per owned Pi process before spawn. The bridge may connect only with the matching token and protocol version. A reconnect is accepted only from that same live process with the same token; a new Pi process always receives a new path and token. In-flight bridge requests become unknown on disconnect, are not replayed automatically, and require direct RPC/state reconciliation or explicit user retry. Process stop, crash, handoff, and update close the listener and remove the runtime path.

**Test seam:** Replace the child-process adapter with a deterministic duplex byte stream and the bridge socket with a fake listener. Test fragmented UTF-8, CRLF, Unicode separators inside JSON strings, interleaved responses/events, large records, broken pipes, lost responses, cursor reconciliation, agent settlement, extension dialogs, multiple sessions, and process-tree stop ordering. Also test owner-only directory/socket permissions, token and protocol rejection, correlated/out-of-order bridge records, malformed and oversized records, queue saturation/backpressure, same-process reconnect, new-process rejection, cleanup, and unknown-result recovery.

### 3.3 Read-only project/session catalog module

**Purpose and depth:** Present projects and Pi sessions without becoming a second session database or writer. The module hides session-root discovery, canonical cwd matching, malformed-file handling, grouping, and archive/trash policy.

**Interface:**

- `addProject(folder)` / `relocateProject(projectId, folder)` / `removeProject(projectId)` — manage manually added bookmarks only.
- `refresh(projectId?)` — inspect documented Pi session roots and headers for added projects and managed worktrees.
- `list(filter)` — return grouped projects and sessions, including unavailable/missing roots.
- `readHistory(sessionRef)` — read-only history for a session not currently owned by Noujiro.
- `archive(sessionRef)` / `restore(sessionRef)` — change Noujiro metadata only.
- `requestTrash(sessionRef)` — after ownership check and explicit confirmation, move a stopped session file to macOS Trash.
- `resolveSession(sessionRef)` — return canonical path, cwd, identity, and availability for the supervisor.

**States:** Project `bookmarked | available | unavailable | relocated | removed`. Session `discovered | readable | malformed | externally_changed | archived | running_owned | running_external_unknown | trashed`. Malformed or partially written files are unavailable; the indexer never repairs them.

**Ordering constraints:** Canonicalize cwd before matching. Read the header before grouping. The live Pi process is authoritative after start; the catalog refreshes from Pi data after external changes. Delete/trash is forbidden while any Noujiro owner references the file. Removing a project bookmark never deletes folders, sessions, branches, or worktrees.

**Errors:** permission denied, missing root, invalid session header, malformed JSONL, cwd mismatch, duplicate identity, session changed unexpectedly, active owner, external writer warning. The catalog should preserve a missing bookmark as unavailable instead of silently dropping it.

**Persistence ownership:** Noujiro owns project bookmarks, archive flags, display cache, and user filters in app data. Pi owns session JSONL, names, entries, tree lineage, and transcript. The catalog may cache metadata but must be able to invalidate it.

**Security/path rules:** Session paths must remain inside a configured/documented Pi session root or an explicitly user-approved file selection. Cwd matching uses canonical paths and a defined symlink policy. Global search is limited to sessions belonging to added projects.

**Test seam:** A read-only filesystem adapter with fixtures for headers, trees, malformed/truncated files, moved folders, worktrees, archive state, external file changes, and a file held by an owner. Tests assert no write occurs during indexing.

### 3.4 Bundled `noujiro-bridge` extension module

**Purpose and depth:** Provide one versioned, app-bundled extension loaded only into Noujiro-owned Pi processes for documented Pi operations absent from direct RPC. It is a Pi adapter, not a general RPC server and not a private-internals escape hatch.

**Loading contract:** The app resource is passed as an explicit extension path, conceptually `pi -e <noujiro-resource>/noujiro-bridge.ts --mode rpc`. It is never installed into `~/.pi/agent`, project configuration, or a package directory. Commands use the `noujiro-` prefix. The bridge is loaded only after capability negotiation and only for a process Noujiro owns.

**Intended command responsibilities:**

- `noujiro-navigate-tree`: call documented `ctx.navigateTree()` after the command's idle/settlement rules are satisfied.
- `noujiro-reload`: call documented `await ctx.reload()` and treat the handler as terminal.
- `noujiro-tools`: use documented active/all tool methods for runtime tool controls.
- `noujiro-trust`: use documented project-trust operations only after an explicit user choice.
- `noujiro-settings`, `noujiro-scoped-models`, and `noujiro-resources`: use documented Pi manager interfaces, but are subject to the transport risk below.

#### Conditional structured-data seam

Direct documented Pi RPC is always preferred and remains the only agent/message transport. The socket is used only when documented RPC cannot return required structured bridge data: capabilities, settings, resources, runtime tools, trust results, or a correlated result for a bridge operation. It is not a replacement RPC server, agent stream, message bus, transcript channel, or path to Pi internals.

**Connection contract:** Rust creates one Unix-domain socket in a user-private runtime directory for each owned Pi process. The directory is owner-only (`0700`); the socket is owner-only (`0600`), has a fresh per-process name, and is never placed in a project, Pi session directory, or app-shared/public location. Rust passes the path and a cryptographically random per-process authentication token to the owned Pi child through private environment variables. The bridge inherits those variables; React, other Tauri windows, logs, diagnostics, and persisted app data do not receive them. The socket is exposed only to Rust and the bundled bridge; no other application surface can connect, and the bridge accepts no unauthenticated peer.

**Protocol contract:** The socket carries versioned, correlated JSONL records, for example a negotiated `noujiro-bridge/1` protocol with `hello`, `request`, `response`, `event`, and `error` record types. Every operation has a unique request id, responses identify that id, and the bridge never sends agent messages or transcript records on this seam. Rust validates the protocol version, request id, operation name, result shape, and token-bound connection before converting the result into a typed Tauri result/event. Records are LF-delimited JSON objects; partial writes, interleaving, and out-of-order responses are expected and must not break correlation.

**Limits and backpressure:** A single socket record is limited to 4 MiB after UTF-8 encoding; Rust and the bridge reject, rather than truncate, larger records. At most 32 bridge requests may be in flight, and each direction has a bounded queue of 64 records or 8 MiB, whichever is reached first. Producers stop accepting new bridge requests when a queue is full and return a typed backpressure error; consumers drain before accepting more. No unbounded buffering, silent dropping, or conversion of oversized data into notifications/widgets is permitted. Structured results must be sanitized and bounded before reaching React.

**Invocation and ownership:** A bridge command is still invoked through the documented Pi extension/RPC interface when that is how Pi dispatches the command. The bridge uses only documented Pi extension contexts and managers to perform the operation, then returns the required structured result over this conditional seam. It never calls private runner/process fields, writes the session file, or uses `pi.sendMessage()`/`pi.appendEntry()` as transport. Rust creates the socket before spawning Pi, binds it to that child owner, and tears it down with graceful stop, crash, handoff, update, or process replacement. A bridge operation is complete only after its correlated socket response and any required direct RPC/state reconciliation are complete.

**Reconnect and failure contract:** If only the renderer disconnects, Rust keeps Pi and the socket alive. If the bridge socket disconnects while the same owned Pi process remains alive, the bridge may reconnect only with the same token and negotiated version; Rust re-handshakes before accepting new work. In-flight requests become unknown and are not automatically replayed, especially for mutations; reconcile through direct RPC/state or require explicit user retry. If Pi exits, the socket is closed and removed, its token is invalid, and no reconnect is accepted. A missing handshake, wrong token/version, malformed or oversized record, queue overflow, timeout, or invalid result fails the bridge operation closed while direct RPC features continue where possible.

**States:** `not_loaded | loading | socket_listening | handshaking | negotiated | available | operation_pending | reload_pending | blocked_on_ui | reconnecting | backpressured | failed`. A bridge operation is not complete until its correlated result and any required documented observable effect are reconciled; `prompt` acceptance alone is insufficient.

**Errors:** missing bundle resource, load error, command absent, unsupported Pi extension interface, project trust refusal, command cancellation, reload invalidation, socket unavailable, token/version mismatch, malformed or oversized record, backpressure, timeout, disconnect, unknown result, and stale extension context after session replacement. Errors are visible and versioned.

**Persistence ownership:** The bridge writes no Noujiro data and no session entries for transport. Pi managers remain owners of Pi settings/resources; the socket is transient and its path/token are never persisted. Noujiro owns only its own compatibility observations and pending UI state.

**Security/path rules:** The bridge receives only the Pi context it needs. It must not return secrets, auth contents, full system prompts, context-file contents, or arbitrary extension internals. It is trusted code with Pi's user authority and is treated accordingly. It uses documented Pi interfaces only; the socket is a private Rust-to-bridge data seam, not permission to inspect Pi internals or session files.

**Test seam:** Run the bundled bridge against a fake Pi extension host and fake Rust socket. Assert exact command names, documented manager/context calls, no private-internal access, no `sendMessage`/`appendEntry` use for transport, owner-only path/token handling, version negotiation, correlation, reconnect, backpressure, size rejection, cleanup, explicit handling of `custom()` degradation, reload terminality, trust choices, and reconciliation after navigation.

### 3.5 Ownership and handoff state machine module

**Purpose and depth:** Centralize the one-writer rule and all transitions between read-only history, Noujiro-owned RPC, interactive Pi in a terminal, external/unknown activity, and conflict recovery. No caller invents its own ownership check.

**Interface:**

- `inspect(sessionRef)` — return ownership and external-activity state.
- `claimForRpc(sessionRef, reason)` — claim only a stopped/unowned session after the required user choice.
- `release(sessionRef)` — release after graceful stop.
- `handoffToInteractive(sessionRef, terminalRef)` — settle, stop RPC, launch interactive Pi in a dedicated PTY tab.
- `returnFromInteractive(sessionRef)` — observe terminal exit, rebind RPC lazily, and reconcile.
- `resolveConflict(sessionRef, choice)` — read-only, fork, or user assertion that external Pi is closed.

**States:** `unowned_read_only → claim_pending → rpc_starting → rpc_owned_idle → rpc_owned_running → rpc_settling → handoff_pending → interactive_owned → reconciling → rpc_owned_idle`; exceptional `external_unknown`, `conflict`, `read_only`, `fork_required`, and `stopped`.

**Ordering constraints:**

- Existing history loads read-only without starting Pi.
- Mutation requires ownership and an idle/settled process where applicable.
- Handoff waits for RPC settlement, stops the RPC owner, then launches interactive Pi. It never starts both against the same session.
- The native timeline remains read-only during interactive ownership.
- Interactive exit precedes RPC restart and full reconciliation.
- “Take ownership” means the user asserts external Pi is closed; Noujiro never searches for or kills arbitrary Pi processes.
- Unexpected session-file changes while owned pause mutations and offer read-only or fork.

**Errors:** ownership already claimed, external process suspected, stop timeout, interactive launch failure, session file changed, terminal exited unexpectedly, reconciliation mismatch. No error path silently starts a second writer.

**Persistence ownership:** Ownership is an in-memory process fact. It may be represented in diagnostics, but no persisted lease is authoritative across crashes or external processes. Session history remains Pi-owned.

**Security/path rules:** Handoff uses the same canonical session/cwd validation as RPC and PTY. The dedicated terminal tab is scoped to the session's Local/worktree root.

**Test seam:** A fake supervisor, catalog, and PTY adapter drives every transition, including duplicate claims, external conflict, stop timeout, interactive exit, webview reload, app close, and unexpected file change.

### 3.6 PTY terminal manager module

**Purpose and depth:** Own integrated shell terminals and exact interactive Pi fallback without confusing terminal output with semantic RPC events.

**Interface:**

- `open(root, kind)` — start the login shell or interactive Pi in a root-scoped tab.
- `write(tab, bytes)` — send terminal input; only the terminal module calls the PTY.
- `resize(tab, dimensions)` — update PTY size.
- `subscribe(tab, channel)` — stream terminal bytes and exit state.
- `close(tab, reason)` — close the process group cleanly.
- `tabs(rootScope)` — return tabs shared by sessions with the same root.

**States:** `creating | alive | resized | closing | exited | failed`. A tab can remain alive while the React webview reloads or the user changes sidebar selection. All tabs terminate on explicit app quit after the lifecycle coordinator's graceful-stop sequence.

**Ordering constraints:** New tabs start the user's login shell in the selected Local or worktree root. Handoff launch occurs only after RPC release. Terminal output is never fed into the frontend Pi reducer. A terminal operating in a root with an active agent is visibly warned.

**Errors:** shell unavailable, PTY allocation failure, invalid root, resize failure, write after close, child-process-group termination failure, interactive Pi exit, and output backpressure. Errors are tab-scoped and do not corrupt Pi RPC state.

**Persistence ownership:** PTY processes and buffers are backend-owned and volatile. Noujiro may persist tab labels/root preferences, but not terminal transcript as Pi session history.

**Security/path rules:** Roots are canonical project/worktree directories. The shell path is inherited from user Pi settings where appropriate, but arbitrary shell commands are not exposed as a React capability. macOS process groups are terminated rather than only the immediate child.

**Test seam:** Replace the OS PTY with a fake byte stream and process-group adapter. Test input/output ordering, resize, reload subscriber replacement, shared-root tabs, Ctrl-C/EOF, handoff, and cleanup.

### 3.7 Git/`gh` workspace module

**Purpose and depth:** Hide Git porcelain parsing, review snapshots, mutation serialization, hook behavior, branch/remote validation, and `gh` PR workflow behind typed host operations.

**Interface:**

- `snapshot(root)` — status, branch, upstream, changed files, staged/unstaged counts, and bounded diff metadata.
- `diff(root, path, view)` — inline or split diff, with binary/large-file states.
- `stage(root, paths)` / `unstage(root, paths)` — individual or all files.
- `revert(root, scope)` — confirmed unstaged-file or all-unstaged operation; no hunk-level operation initially.
- `commit(root, message, includeUnstaged)` — refresh state immediately before committing staged changes.
- `push(root, remote, branch)` — normal push only; no force push.
- `preparePr(root)` / `createPr(root, input)` — validate remote/default base/head, draft/normal mode, title/body, and pushed head; use installed `gh` and open the resulting URL in the browser.
- `generateText(root, kind)` — required feature invoked explicitly by the user; run a separate ephemeral no-session/no-tools Pi process for editable commit/PR text, with explicit disclosure that selected diff content goes to the configured provider.

**States:** `unavailable_git | unavailable_gh | unauthenticated_gh | clean | dirty | agent_active_read_only | mutation_ready | mutating | hook_input_required | failed | pr_ready | pr_created`.

**Ordering constraints:** Read-only status/diff may refresh while Pi runs. Stage, unstage, revert, commit, push, worktree removal, and PR creation are disabled until `agent_settled`; immediate control is abort, not concurrent mutation. Refresh Git immediately before every mutation. Respect hooks, signing, credential helpers, and user configuration. Never automatically retry commit/push or roll back staging after failure.

**Errors:** not a Git root, malformed status, binary/large diff, conflicts, hook failure, signing prompt, credential failure, branch divergence, missing `gh`, unauthenticated `gh`, remote/base/head mismatch, network failure, and interactive input required. Offer “Retry in terminal” rather than bypassing the user's configuration.

**Persistence ownership:** Git owns repository/branch/index state. `gh` owns authentication. Noujiro stores no GitHub token and no Git database. Draft text is UI state until the user confirms an operation.

**Security/path rules:** Every path is root-relative and canonicalized; Git operations are allowlisted argv calls, never shell interpolation. No force push, auto-merge, branch deletion, token storage, or arbitrary shell operation is exposed.

**Test seam:** Fake `git` and `gh` argv adapters return porcelain-v2/status, rename, conflict, binary, hook, signing, auth, and PR fixtures. Assert refresh-before-mutation and no retry/bypass behavior.

### 3.8 Worktree lifecycle module

**Purpose and depth:** Make explicit worktree sessions crash-recoverable through compensating actions while keeping Git authoritative for filesystem/branch state.

**Interface:**

- `plan(project, sessionSpec)` — compute project id, session slug/short id, target root, branch, and starting HEAD.
- `create(plan)` — record a pending operation, then create the worktree, branch, and session binding through ordered steps with compensating cleanup.
- `inspect(project)` — reconcile Noujiro records with Git worktrees and filesystem state.
- `remove(worktreeRef)` — clean-state check, confirmation, remove without force, then safely delete only the matching `noujiro/*` branch.
- `reviewOrphans(project)` — list orphaned worktrees for manual review; never prune automatically.

**States:** `planned | pending_recorded | creating_worktree | creating_session | active | dirty | clean | detached_or_missing | compensation_required | removal_pending | removed | orphaned_review`.

**Ordering constraints:** New worktree sessions start from the Local project's current `HEAD`. Store roots under `~/Library/Application Support/Noujiro/worktrees/<project-id>/<session-slug>-<short-id>` and branches as `noujiro/<session-slug>-<short-id>`. Persist a pending operation before creating Git artifacts; then create the worktree/branch and finally the Pi session binding. On failure, compensate only newly created artifacts after verifying they are clean and unreferenced. If compensation fails, the app crashes mid-operation, or an artifact is dirty, retain the pending state and surface it as `orphaned_review` on startup reconciliation. Keep worktrees across restarts, completion, and archive. Never delete a dirty worktree automatically.

**Errors:** not a Git repository, branch collision, worktree path collision, create failure, session-create failure, dirty removal, non-`noujiro/*` branch, Git branch-delete failure, missing record, and orphaned worktree. Errors retain the partial artifact state for review rather than guessing cleanup.

**Persistence ownership:** Git owns worktree and branch truth. Noujiro owns the mapping between project/session and Noujiro-created worktree plus lifecycle metadata. Session contents remain Pi-owned.

**Security/path rules:** The target root must be under the app-owned worktree root and canonicalize without escaping it. Removal uses no `--force` and only `git branch -d` for the exact generated branch.

**Test seam:** Fake Git worktree adapter and filesystem support ordered-step tests, compensating cleanup of only new clean artifacts, crash recovery from every pending step, dirty refusal, branch safety, restart reconciliation, missing/orphan display, and path containment.

### 3.9 Settings and resource coordinator module

**Purpose and depth:** Present one management surface for Extensions, Skills, Prompts, Themes, and Packages while preserving Pi's global/project scopes and ownership. It coordinates direct RPC settings, Pi manager operations, CLI package operations, reload, and restart requirements.

**Interface:**

- `read(scope)` — return an app-safe settings view and an explicit apply mode for each field.
- `set(scope, field, value)` — validate scope/trust and route to the supported Pi owner.
- `inventory(scope)` — request resource provenance/status without exposing contents or secrets.
- `install/remove/list/update(packageSpec)` — invoke the installed Pi CLI in a serialized operation.
- `reload(target)` — apply reloadable resource changes to affected settled sessions.
- `applyAfterSettled(operation)` — queue a non-interrupting change for affected sessions.
- `openSettingsFile(scope)` — open the user's file externally; no raw JSON editor in Noujiro.

**States:** `loading | ready | applying_immediately | apply_after_settled | reload_required | restart_required | cli_running | trust_required | bridge_socket_pending | bridge_reconnecting | backpressured | failed`.

**Ordering constraints:** Global resource changes affect all affected settled Noujiro sessions; project changes affect only affected settled sessions for that project. Running sessions are not interrupted for reload; queue after completion. Package install/remove/update uses the installed Pi CLI and is serialized with overlapping Pi lifecycle/resource operations. Self-update stops all owned Pi processes first. A settings write is never shown as active runtime state until Pi confirms it through supported state/reload/restart behavior.

**Pi ownership split:**

- Direct RPC owns model, thinking, queue, compaction, and retry controls where documented.
- Pi's documented managers own settings/resource persistence and package semantics.
- The installed Pi CLI owns package install/remove/list/update and exact package resolution.
- Noujiro owns only Noujiro settings, bookmarks, notification preferences, and UI preferences.

**Bridge transport:** Prefer direct documented RPC responses and documented CLI output wherever they provide the required result. When they do not, request capabilities, settings, resources, runtime tools, trust results, or a correlated bridge-operation result through the Rust-owned, owner-only, token-authenticated, versioned JSONL socket described in the bridge module. The bridge must use documented Pi managers and extension contexts to produce the result; it must never read private fields, write session entries, parse private files as a manager substitute, or encode fake JSON in widgets. A socket handshake or result failure leaves the field unavailable/degraded and never reports a false inventory.

**Errors:** unknown field, invalid scope, untrusted project, package CLI failure, missing resource, manager write failure, running-session conflict, bridge mismatch, socket handshake failure, socket disconnect, backpressure, malformed/oversized result, reload failure, restart required, and unknown structured result. Package operation stdout/stderr is sanitized and user-visible.

**Persistence ownership:** Pi's global `~/.pi/agent/settings.json`, project `.pi/settings.json`, package metadata, resource paths, trust decisions, and auth remain Pi-owned. Noujiro never edits installed package files directly. App settings are separate.

**Security/path rules:** Project-scoped mutation requires explicit trust handling. No API keys, auth file contents, resource source contents, or arbitrary package paths are shown by default. Package commands use structured argv and user-selected trust scope.

**Test seam:** In-memory settings/resource adapters, fake Pi CLI, fake bridge manager/context, fake socket protocol, and fake session registry. Test scope routing, immediate/reload/restart labels, trust, serialization, update-after-settled, direct-RPC preference, structured socket correlation, reconnect/failure/backpressure/size limits, and no-private-interface/session-entry behavior.

### 3.10 App update, lifecycle, and notifications module

**Purpose and depth:** Own macOS lifecycle policy, background operation continuity, self-update sequencing, menu-bar projection, and privacy-safe notifications.

**Interface:**

- `requestPiUpdate(policy)` — offer update after tasks finish, abort tasks and update, or cancel.
- `closeWindow()` — hide the main window while leaving app, agents, and terminals alive.
- `requestQuit()` — if active work exists, offer cancel or quit-and-stop-everything.
- `notify(sessionRef, status)` — notify only background completion, failure, or extension input need.
- `menuBarSnapshot()` — running/completed/failed counts and reopen/quit actions.
- `refreshAfterUpdate()` — re-read executable/version, renegotiate capabilities, and leave RPC lazy.

**States:** App `foreground | background_alive | quitting_prompt | stopping | terminated`. Update `idle | pending_tasks | stopping_agents | updating | verifying | failed | retry_terminal`. Session notification `suppressed_focused | queued | delivered`.

**Ordering constraints:** Closing the window does not stop agents or PTYs. `Cmd+Q` is explicit quit. Quit aborts agents, waits briefly for settlement, then terminates remaining Pi and PTY processes. Update never runs while an owned process is active; the user chooses whether to wait or abort. After successful self-update, re-read path/version, renegotiate capabilities, refresh compatibility, and restart RPC lazily without replaying prompts. Failed update offers retry in terminal.

**Errors:** active-task refusal, stop timeout, executable replacement failure, version probe failure, capability regression, notification permission denial, menu-bar initialization failure. No prompt/response/tool/diff content appears in notification text.

**Persistence ownership:** App owns lifecycle and notification preferences plus local diagnostics. Pi session files remain normally persisted by Pi. A relaunch does not automatically restart previously running agents because completion may be uncertain.

**Security/path rules:** Self-update runs the selected executable as structured `<pi-path> update --self`, not through a shell. Notification payloads contain only project/session name and status. Browser opening is handled through the narrow opener capability.

**Test seam:** Fake supervisor, PTY, update process, macOS notification, and menu-bar adapters. Test window close versus quit, update choices, graceful stop, failed update, focused-session suppression, and background completion.

### 3.11 Frontend state reducer module

**Purpose and depth:** Convert typed backend snapshots/events and user intents into a stable renderer state for the strict visual workspace. React components render projections; they do not own Pi lifecycle, ownership, or persistence.

**Interface:**

- `dispatch(event)` — reduce a typed domain event or snapshot.
- `intent(action)` — emit a typed Tauri command intent; no direct process/filesystem operation.
- `select(view)` — derive sidebar, timeline, tree, terminal, review, settings, and lifecycle projections.
- `resetSession(sessionRef, snapshot)` — replace stale streaming state after reconciliation.

**State domains:** app lifecycle; Pi compatibility; projects; sessions; per-session owner state; timeline entries; streaming blocks; tool executions keyed by `toolCallId`; extension UI pending requests; tree/leaf; queue; model/thinking/stats; PTY tabs; Git/review; worktrees; settings/resource operation; notifications; diagnostics.

**Reducer invariants:**

- Key live state by canonical session reference, not only visible sidebar index.
- Key tools by `toolCallId` and pending dialogs by extension request id.
- Accept deltas only for the current owner/session and ignore late events after replacement unless reconciliation explicitly adopts them.
- Replace partial tool snapshots rather than append them as deltas.
- Treat `agent_settled` as idle.
- Never optimistically commit tree leaf, session identity, Git state, or settings active state without a backend acknowledgement/reconciliation snapshot.
- Preserve read-only mode visibly when ownership or external change is unresolved.
- Keep the native design state independent from Pi's terminal theme.

**Errors:** stale event, unknown session, malformed event, command rejection, lost response, backend unavailable, unsupported capability, and reconciliation failure. Every error has a visible state and a recovery intent; no reducer silently drops a user-visible failure.

**Persistence ownership:** Renderer state is memory. Backend-owned app settings and catalog data are reloaded through commands. Pi transcript/state is reloaded through RPC/catalog. UI preferences may be persisted by the app settings owner, never by arbitrary React local storage if the value affects backend policy.

**Test seam:** Pure reducer tests with ordered and adversarial event sequences, late events, dropped deltas, reconnect snapshots, multi-session background events, dialog cancellation, tree failure, and Git mutation rejection. Visual tests use the projections at the `DESIGN.md` baseline states.

## 4. Tauri command/channel seam

### 4.1 Command classes

The Tauri command seam should expose typed domain operations, grouped conceptually as:

- Pi discovery/compatibility and session start/stop/commands.
- Catalog project/session inspection and explicit archive/trash operations.
- Ownership/handoff requests.
- PTY tab lifecycle and terminal input/resize.
- Git/review/worktree operations.
- Settings/resource operations and CLI operation status.
- App update/lifecycle/notification preferences.

Each command accepts owned serializable values and returns a typed result or typed error. Async I/O is backend-owned and must not block the Tauri main thread. Commands are registered explicitly in the Tauri handler. React receives no raw Rust state object or generic `run(command, args)` escape hatch.

### 4.2 Channel shape

A Tauri `Channel<DomainEvent>` is the high-frequency ordered stream from Rust to React. It carries normalized Pi events, snapshots, PTY output, Git operation progress, worktree progress, settings operation progress, lifecycle changes, and extension UI requests. Each event includes its domain, session/root reference where relevant, and a monotonic backend sequence for subscriber reconciliation.

The channel is not the authority for persistence. A reconnecting subscriber first receives a snapshot/reconciliation result, then live events. Fire-and-forget Tauri events may be used for low-frequency app lifecycle notifications, but the channel is the canonical stream for ordered session and progress data. Structured bridge results cross this Rust-to-React seam only after Rust validates the private socket protocol; the socket path, token, raw connection, and raw bridge records never cross Tauri.

### 4.3 Capability and permission seam

The current capability file grants only core and opener. Future plugin permissions are added only when a concrete module needs them and after current Tauri v2 documentation review. The Rust application commands remain narrow and registered explicitly. The renderer's CSP must be restrictive before packaged release; `security.csp: null` is a scaffold state, not an architecture decision.

## 5. Cross-module data flows

### 5.1 Start or resume a session

1. React selects a project/session from the catalog. The catalog returns canonical cwd, session path, availability, archive state, and ownership state.
2. History is loaded read-only from Pi session data; no process starts merely because the row is selected.
3. On prompt or explicit resume, discovery verifies the selected executable and negotiated capabilities.
4. Ownership checks for a Noujiro owner, likely external activity, and unexpected file changes. The user chooses read-only, fork, take ownership, or cancel when required.
5. If capability negotiation requires structured bridge data, the supervisor creates the owner-only per-process bridge socket and random token before spawning; it then starts the selected installed Pi with `--mode rpc`, selected cwd, normal environment, selected session options, bundled bridge path, and any private socket environment. It does not pass `--approve` silently.
6. The supervisor performs the socket/version handshake when that seam is enabled, plus `get_state`, full/cursor `get_entries`, `get_tree`, and `get_commands`; only then does the reducer mark the session ready. Direct RPC remains the only agent/message transport.
7. A failure leaves the session read-only or `startup_failed` and offers retry/fork/terminal recovery. It never retries a prompt automatically.

### 5.2 Prompt and streaming

1. The composer submits a typed prompt with optional images and explicit `streamingBehavior` when the session is running.
2. Ownership verifies RPC ownership. The supervisor assigns a request id and writes exactly one LF-delimited JSON record.
3. The child returns an acceptance response; asynchronous events stream independently.
4. The supervisor parses events, keeps stderr separate, and normalizes them into channel events.
5. The reducer creates/updates message blocks, thinking, tool calls, accumulated tool progress, queue state, retry, and compaction state. Extension dialogs become pending reducer state and their typed response is written through the supervisor.
6. `agent_end` updates low-level completion; `agent_settled` releases the idle invariant and triggers Git/resource/notification eligibility.
7. If a delta or response is lost, the supervisor queries state and `get_entries({ since })`; it never replays an uncertain prompt.

### 5.3 Tree navigation

1. The reducer renders the tree from direct RPC `get_tree`; it does not change `leafId` optimistically.
2. The user selects a target and optional summary/custom-instruction/label policy.
3. Ownership requires the session to be settled. The supervisor invokes the registered `noujiro-navigate-tree` command through the documented RPC extension-command path.
4. The supervisor invokes the command through the documented RPC extension-command path. If the operation requires a correlated structured result, `noujiro-bridge` returns it over the negotiated owner-only socket; otherwise direct documented RPC/state remains preferred.
5. The supervisor requests `get_state`, `get_entries`, and `get_tree`; the reducer adopts the new leaf only from the validated bridge result and reconciled state.
6. Missing bridge/socket support, cancellation, unknown target, disconnect, or invalid result leaves the old view authoritative and shows an error. Noujiro never writes tree entries directly.

### 5.4 Terminal handoff

1. The user requests “Open current session in Pi terminal.”
2. Ownership waits for `agent_settled`, then stops the RPC owner and verifies process exit.
3. The PTY manager opens interactive Pi in a dedicated terminal tab for the same canonical session/root.
4. The reducer marks the native timeline read-only and the handoff state interactive-owned. No RPC process is started concurrently.
5. Interactive Pi persists through its normal behavior. The catalog may observe file changes but does not mutate them.
6. On terminal exit, ownership starts a fresh RPC process lazily, reconciles state/entries/tree, and returns the native timeline to the appropriate state. If reconciliation fails, remain read-only.

### 5.5 Git commit and pull request

1. After `agent_settled`, the Git module obtains a fresh typed snapshot and the reducer enables review mutations.
2. The user reviews inline/split diff, stages/unstages files, and confirms revert actions. Read-only refresh can continue during Pi work.
3. Commit preparation refreshes again, validates branch/index state, preserves hooks/signing, and accepts editable text. The product includes an explicit Pi-powered generation action that runs as a separate ephemeral no-session/no-tools process and never writes the coding session.
4. The Git module invokes installed `git` with structured argv. Hook/signing/credential input moves to terminal recovery rather than bypass.
5. Push validates remote/upstream and invokes normal push only. Failure is shown without automatic retry or staging rollback.
6. PR preparation validates `gh`, authentication, remote, base, head, and pushed state. The user chooses draft/normal and confirms title/body.
7. `gh` creates the PR; the reducer receives the URL and offers open-in-browser. No token enters Noujiro persistence.

### 5.6 Resource reload

1. Settings/resource coordinator validates scope, trust, resource owner, and whether the requested field is immediate, apply-after-settled, reload-required, restart-required, or unsupported.
2. Package install/remove/update is serialized through the selected Pi CLI; installed files are never edited directly.
3. For a supported Pi manager/bridge mutation, the coordinator waits for affected sessions to settle or queues the operation.
4. `noujiro-reload` invokes documented `ctx.reload()`; its handler is terminal. The supervisor receives any required correlated structured result over the negotiated socket, then reconciles state, commands, resources as publicly observable, and entries/tree after reload.
5. Global changes reload all affected settled sessions; project changes reload only affected project sessions.
6. If the socket handshake, result, size limit, backpressure, or reconnect policy fails, the coordinator marks the affected field or operation unavailable/degraded and does not report a false inventory. Direct RPC and supported CLI paths remain usable.

### 5.7 Pi self-update

1. Lifecycle asks the supervisor and PTY manager for active work. If any is active, the user chooses after tasks finish, abort tasks and update, or cancel.
2. After explicit confirmation, all Noujiro-owned RPC and interactive Pi processes stop gracefully. PTYs not running Pi may follow the quit/update policy; no Pi executable is replaced while active.
3. The update process runs the selected executable with structured arguments equivalent to `<pi-path> update --self`, with indeterminate progress and streamed sanitized status.
4. On success, discovery re-reads canonical path/version and capability-negotiates direct RPC and bridge/socket support; every later Pi process receives a new socket path and token.
5. The catalog remains intact. RPC processes restart lazily and no prompt is replayed.
6. On failure, the selected installation remains the user's responsibility; the UI shows the error and offers retry in terminal.

## 6. Persistence ownership

| Data | Owner | Rules |
|---|---|---|
| Pi executable selection/version observation | Noujiro discovery module | Never silently switch after selection |
| Pi auth, API keys, models, global settings | Pi | Noujiro uses documented Pi behavior; never logs or duplicates secrets |
| Project settings/resources/trust | Pi | Project trust is explicit; no raw manager replacement |
| Pi sessions, entries, tree, names, compaction, messages | Pi | Read-only catalog; one writer; no direct JSONL mutation |
| Project bookmarks and relocation state | Noujiro catalog | Removing bookmark is non-destructive |
| Archive flags and UI filters | Noujiro catalog | Archive never edits Pi JSONL |
| Live owner/PID/RPC request state | Noujiro supervisor/ownership | Volatile advisory process fact, not a durable lock |
| PTY processes and terminal output | Noujiro PTY manager | Survive webview reload; terminate on quit |
| Git repository/index/branches/worktrees | Git | Noujiro only calls typed operations |
| Noujiro-created worktree mapping | Noujiro worktree module | Reconciled against Git; orphaned items need review |
| GitHub credentials | `gh` and its configured credential helpers | Never stored by Noujiro |
| App/UI/notification preferences | Noujiro lifecycle/settings owner | Separate from Pi settings |
| Diagnostics | Noujiro app data | Local, sanitized, explicit export only |

## 7. Security and path policy

- Canonicalize every project, worktree, session, settings, executable, and file path before use.
- A project root must be a real directory selected by the user or already bookmarked; a worktree root must remain under the app-owned worktree directory.
- A session path must be inside a documented/configured Pi session root or be explicitly selected by the user. It is not enough that a string ends in `.jsonl`.
- Define and test symlink behavior. Root containment is evaluated after canonicalization, and a symlink cannot escape an approved root.
- Read-only catalog access may inspect documented session fields only. It may not repair partial files or mutate them.
- Child processes receive structured argv. Do not concatenate shell commands and do not expose an arbitrary spawn command.
- Git and `gh` operations are an allowlist of subcommands and arguments. Shell recovery is a terminal action, not a generic React capability.
- The bridge is privileged local code. Load only the bundled versioned file into owned RPC processes and negotiate its capabilities.
- The conditional bridge socket lives only in an owner-only runtime directory/socket, uses a fresh random per-process token from private child environment, accepts only the negotiated version, and is removed with its owned Pi process.
- Direct documented Pi RPC remains the only agent/message transport; bridge socket records are bounded, correlated structured data only and are exposed to React only as sanitized typed Rust results.
- Do not silently trust projects, pass `--approve`, answer extension confirmations, or persist trust choices.
- Use a restrictive CSP, narrow Tauri capabilities, and no browser HTTP server as a desktop authority seam.
- Sanitize stderr/stdout before diagnostics. Exclude prompts, responses, diff contents, tool arguments, API keys, environment variables, auth data, and credential contents from normal logs.
- Notification payloads contain only project/session name and status.
- Pi's project trust is not a sandbox. Pi tools and extensions have the user's local authority; the UI must make that distinction visible.

## 8. Test seams and acceptance boundaries

| Seam | What can be replaced | Required assertions |
|---|---|---|
| Discovery adapter | PATH, login shell, executable probe, capability probe | Selection order, no silent switch, version/capability failure |
| RPC child adapter | Duplex byte stream/process handle plus bridge socket | Strict LF JSONL, direct-RPC-only agent/message transport, bridge correlation, event ordering, size limits/backpressure, same-process reconnect, settlement, stop |
| Catalog filesystem | Session root/filesystem | Read-only indexing, canonical matching, malformed/moved files, archive/trash ownership |
| Bridge host | Fake extension host and Rust socket | Documented Pi interfaces only, no private internals, no session transport entries, owner-only path/token, versioned correlation, size limits/backpressure, reconnect/failure cleanup |
| Ownership collaborators | Fake supervisor/catalog/PTY | One writer, handoff ordering, conflict choices, no arbitrary external kill |
| PTY adapter | Fake PTY/process group | Tabs survive renderer reload, resize/input, handoff, clean termination |
| Git/gh executors | Fake argv/stdout/stderr | Refresh-before-mutation, hooks/auth failures, no force/bypass/retry |
| Worktree Git/filesystem | Fake Git and filesystem | Ordered creation, compensating cleanup, crash recovery, dirty refusal, branch/path safety, orphan review |
| Settings/resource owners | Fake Pi CLI/manager/bridge/socket | Scope, trust, serialization, reload/restart labels, direct-RPC preference, correlated structured results, reconnect/failure/backpressure/size limits |
| Lifecycle adapters | Fake update/process/notification/menu-bar | Explicit update choices, stop ordering, safe notification content |
| Frontend reducer | Pure event sequences | Late/dropped events, cursor replacement, background sessions, visible errors |
| Visual renderer | Fixed-size screenshot harness | `DESIGN.md` geometry/tokens and all required visual regression states |

End-to-end acceptance must verify the real seams together: installed-Pi discovery, one owned RPC child, strict JSONL, direct RPC agent/message transport, owner-only bridge socket handshake and token rejection, structured bridge correlation and limits/backpressure, session cursor reconciliation, extension dialog handling, tree navigation, PTY handoff, worktree creation/removal, Git/PR flow, resource reload, self-update, socket cleanup, and app quit. A unit test that bypasses ownership or the Tauri seam is not evidence of end-to-end correctness.

## 9. Phased implementation sequence

This sequence matches the delivery boundary in `docs/PRODUCT.md`. Each phase must work end-to-end before the next begins, and no phase should display fake future controls.

### Phase 1 — Pi process supervisor, RPC, session timeline, and composer

Build the discovery/capability foundation, Rust supervisor, strict JSONL adapter, Tauri command/channel seam, ownership for Noujiro-started processes, direct RPC controls, extension UI primitives, reducer, timeline, and composer. Establish CSP/capability policy as needed for the real seam.

### Phase 2 — Projects, session catalog, tree/fork/clone, and concurrency

Add manually added projects, read-only catalog/indexing, archive/trash policy, session selection/read-only mode, cursor reconciliation, tree rendering, bridge navigation where supported, fork/clone, multiple background sessions, and external-writer conflict handling.

### Phase 3 — Worktrees and integrated terminal

Add crash-recoverable worktree lifecycle with compensating cleanup, Local versus Worktree session mode, PTY tabs owned by Rust, terminal persistence across webview reload, exact interactive Pi fallback, and RPC/interactive handoff.

### Phase 4 — Review, diff, Git, commit, push, and pull requests

Add path-safe review/file views, diff rendering, typed Git operations, commit/revert/stage/unstage/push, generated text as an isolated ephemeral Pi operation, `gh` PR creation, and terminal recovery for interactive hooks/auth.

### Phase 5 — Settings, extensions, skills, prompts, themes, and packages

Add the unified resource surface, Pi-owned settings/package manager coordination, installed CLI package lifecycle, scoped resource changes, trust UI, reload/restart semantics, and the conditional Rust-only structured bridge socket with version negotiation, correlation, limits, backpressure, reconnect, and failure handling. Direct RPC remains preferred and the only agent/message transport; the bridge still uses documented Pi interfaces and never session entries or private internals.

### Phase 6 — Menu-bar lifecycle, diagnostics, compatibility hardening, and strict visual regression

Add background lifecycle, menu-bar counts/actions, notifications, Pi self-update, diagnostics export, independently upgraded Pi compatibility tests, failure hardening, packaged macOS tests, CSP/capability review, and the complete `DESIGN.md` visual regression suite.

## 10. Risks that are not silently resolved

1. **Conditional structured bridge transport:** Documented Pi RPC remains the preferred and only agent/message transport, but it cannot return every required structured bridge result. The approved Rust-only Unix socket adds a private seam whose risks are owner-path permissions, token exposure, protocol/version drift, malformed or oversized records, backpressure, disconnects, reconnect identity, and process-lifecycle cleanup. Mitigate with a fresh per-process token, versioned correlated JSONL, bounded queues/records, fail-closed errors, no automatic replay of unknown operations, and tests at the socket seam. The bridge still uses only documented Pi interfaces and never private internals or session entries.
2. **Attach and cross-process ownership:** Pi has no documented attach protocol or session writer lock. Noujiro can enforce its own ownership but cannot prove that an arbitrary external process is not writing. The safe behavior is read-only, fork, or explicit user assertion.
3. **TUI-only extension surfaces:** `custom()`, custom editors, headers, footers, themes, and terminal controls are not generically serializable through RPC. Full behavior remains PTY-only; native parity is an upstream concern.
4. **Independent Pi upgrades:** Capability negotiation must fail closed for missing commands/events and label untested versions. Version numbers alone are insufficient.
5. **Installed CLI environment:** GUI-launched macOS PATH, Node version managers, shell configuration, and user-selected executable permissions require packaged-app testing.

These are architecture risks with explicit failure behavior, not hidden implementation tasks.

## 11. Remaining user decisions

None are currently required by the approved product decisions. The product record states that no known product decisions remain. The conditional structured bridge socket, its limits, lifecycle, failure behavior, and direct-RPC preference are approved architecture, not implementation choices to reopen silently.

If a future product revision requires arbitrary TUI extension parity or attach to an already-running external Pi, that revision must explicitly choose an upstream protocol change or change the product boundary; this document does not choose one on the user's behalf.

## 12. Source notes

- Product behavior, ownership, lifecycle, worktrees, Git/PR rules, privacy, and phase order: `docs/PRODUCT.md`.
- Installed-Pi RPC recommendation, JSONL framing, lifecycle, channel seam, reconnect, trust, and current scaffold: `docs/pi-gui-integration-research.md`.
- Capability classifications, bridge contract, session/catalog rules, package/resource ownership, and upstream requests: `docs/pi-feature-parity.md`.
- Comparative module patterns, catalog/supervisor/PTY/worktree seams, security, and rejected SDK/HTTP/private-internals approaches: `docs/public-pi-gui-research.md`.
- Native visual geometry, density, pane states, review/Git surfaces, terminal, settings, and visual regression authority: `DESIGN.md`.
- Tauri v2 command, capability, channel, async, and `lib.rs` constraints: the repository Tauri skill and current scaffold files under `src-tauri/`.
