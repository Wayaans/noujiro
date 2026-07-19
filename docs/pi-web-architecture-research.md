# PI WEB architecture research for Noujiro

**Issue:** [Wayaans/noujiro#7](https://github.com/Wayaans/noujiro/issues/7)  
**Research target:** [jmfederico/pi-web](https://github.com/jmfederico/pi-web) at immutable commit [`d5650aef5bc75649bfc8e5cbf5633352dd4381a6`](https://github.com/jmfederico/pi-web/tree/d5650aef5bc75649bfc8e5cbf5633352dd4381a6)  
**Noujiro boundary:** installed Pi `0.80.10`, local-only Tauri/macOS, existing product decisions in [`docs/PRODUCT.md`](PRODUCT.md), and the native visual contract in [`DESIGN.md`](../DESIGN.md).  
**Date:** 2026-07-19

This is planning research only. It does not change Noujiro architecture in code and does not propose copying PI WEB wholesale.

## Executive decision

PI WEB is a useful reference for **persistent session ownership, semantic event projection, session indexing, independent PTYs, project/workspace separation, resource provenance, and reconnect-safe browser state**. Its central runtime choice is not suitable for Noujiro: PI WEB keeps the Pi SDK in a long-running Node session daemon. The inspected package declares Pi `0.80.8` as its peer range, while Noujiro must run the user's exact installed Pi `0.80.10`.

Noujiro should therefore:

- **Reuse** PI WEB's one-runtime-per-session registry, single-flight opening, session/project/workspace vocabulary, event reducer boundary, join-time stream snapshot, PTY separation, path-safe Git/file boundary, and explicit resource/plugin separation.
- **Improve** those ideas behind a Rust-owned supervisor that launches the installed `pi --mode rpc`, uses the documented RPC/event protocol, keeps one owner per session file, and exposes only typed Tauri commands/channels to React.
- **Reject** PI WEB's embedded SDK runtime, HTTP/WebSocket server as the local authority boundary, multi-machine federation, arbitrary browser-triggered shell authority, direct live-session-file mutation, and any assumption that PI WEB supplies commit/push/PR workflows.

The important distinction is **reuse the ownership and state patterns, not the transport or runtime**.

## What was inspected

The target commit is the current `origin/main` fetched during this research. Its package identifies a Node/Fastify web UI for persistent Pi sessions and declares Pi `0.80.8` in both development and peer dependencies ([`package.json`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L56-L120)). The server is split into:

```text
browser
  │ HTTP + WebSocket
  ▼
PI WEB web/API process
  │ local Unix socket or optional TCP
  ▼
sessiond
  │ in-process Pi SDK AgentSession runtimes
  ├─ Pi SessionManager / settings / resources
  └─ node-pty terminals
```

The web process registers session, terminal, project, Git, package, plugin, and machine routes; session and terminal state live in `sessiond` ([`app.ts`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L188-L238)). `sessiond` constructs one `PiSessionService`, shared event hub, auth runtime, and terminal service, then listens on a local socket by default or configured TCP host/port ([`sessiond.ts`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L27-L120)).

## 1. Runtime ownership

### PI WEB's design

`PiSessionService` owns an in-memory `active` map keyed by Pi session id and a `pendingSessionOpens` map to coalesce concurrent opens ([`piSessionService.ts`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L638-L718)). A session runtime is created through Pi's SDK `createAgentSessionRuntime` and `createAgentSessionFromServices`, with Pi's `agentDir`, model runtime, resource loader, tools, and session manager supplied by the daemon ([`piSessionService.ts`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L515-L574)). Closing the daemon aborts and disposes every active runtime ([`piSessionService.ts`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L770-L797)).

This gives PI WEB persistence across browser disconnects: the browser is a client of `sessiond`, not the owner of the agent turn. It also allows several active sessions in one daemon. A pending-open key includes canonical cwd and session id, preventing duplicate construction for the same session ([`piSessionService.ts`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L1908-L1990)).

### What Noujiro should reuse

- Keep a **backend-owned runtime registry**, not agent objects in React.
- Deduplicate concurrent session opens and make replacement/disposal explicit.
- Keep the agent alive when the webview disappears; reconnect by querying authoritative state and persisted entries.
- Allow multiple sessions only when each has an explicit, distinct owner.

### What Noujiro should improve

The owner should be a Rust supervisor around the **installed** executable:

```text
Tauri Rust PiSupervisor
  └─ one owned `pi --mode rpc` child per live session
       ├─ stdin: documented JSONL commands
       ├─ stdout: responses/events
       └─ stderr: diagnostics
```

This preserves PI WEB's ownership boundary while avoiding a second, versioned Pi runtime. Probe and display the selected executable's version; the observed local baseline is `0.80.10`. Negotiate RPC/bridge capabilities instead of assuming that a package version alone is sufficient.

### What Noujiro should reject

Do not embed PI WEB's `@earendil-works/pi-coding-agent` runtime as Noujiro's first implementation. PI WEB explicitly states that its configured companion CLI does not replace its bundled SDK runtime ([`docs/config.md`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L188-L207)); its peer range is also `>=0.80.8 <0.81`, not the user's exact installed executable. Embedding would reuse data but not guarantee the same code, CLI behavior, or independently upgraded `0.80.10` semantics.

## 2. Sessions and events

### Session discovery and identity

PI WEB delegates session storage to Pi's `SessionManager`, but adds a settings-aware gateway. It resolves session storage from environment, project settings, or Pi's default store, lists configured directories, filters by canonical cwd, and supports all-session enumeration across the default store ([`piSessionManagerGateway.ts`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L1-L151)). The browser-facing list combines Pi session metadata with a separate PI WEB archive store ([`piSessionService.ts`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L799-L824)).

This is a good identity model:

- project/workspace identity comes from a canonical working directory;
- session identity comes from Pi's id and file path;
- display name, timestamps, first message, and counts are derived metadata;
- PI WEB archive state is host metadata, not a second transcript database.

### Runtime opening and lazy state

Reading a session opens a runtime when needed. `getActive` first returns an existing owner, then opens an archived copy or resolves the session through `SessionManager` before creating a runtime ([`piSessionService.ts`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L1923-L1990)). The `create` path binds extensions, binds event handlers, registers the active runtime, recovers tracked subsession links, and publishes status ([`piSessionService.ts`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L1992-L2099)).

Noujiro should retain the product decision that selecting a session can show history without starting a live Pi process. Start the owned RPC process lazily on send or explicit resume, then reconcile `get_state`, `get_entries`, and `get_tree` before rendering live state.

### Event projection

The daemon subscribes to the SDK session and translates Pi events into a smaller browser union: assistant text/thinking deltas, tool start/update/end, agent start/end, message end, and a generic fallback ([`piSessionService.ts`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L2162-L2182), [`piSessionService.ts`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L2971-L3074)). It also publishes status/activity, shell events, errors, and notification mutations through the same session event hub.

The hub separates session sockets from global sockets and stamps each session event with a monotonically increasing sequence number ([`sessionEventHub.ts`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L1-L81)). A joining browser gets an atomic-ish stream snapshot: the current event sequence and any in-flight `streamingMessage`, so it can discard already-reflected events ([`piSessionService.ts`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L1220-L1244)).

### Reuse / improve / reject

**Reuse:**

- normalize raw Pi events once at the backend boundary;
- key transient tool/stream state by session, tool-call id, and event sequence;
- use a join-time partial plus watermark to avoid duplicated streaming text;
- keep session-specific events separate from global activity/notification events;
- treat persisted session state as the recovery authority rather than trusting a dropped stream.

**Improve:**

- use Pi RPC's documented structured event payloads and durable `get_entries({ since })` cursor rather than inventing a parallel SDK event contract;
- treat `agent_settled`, not merely `agent_end`, as the idle boundary for Git/resource mutations;
- carry full tool arguments/results, images, errors, compaction, retry, queue, and extension UI data instead of reducing unknown events to a generic label;
- make Rust own process state and React own only presentation state.

**Reject:**

- do not let React mutate Pi session JSONL to navigate, repair, attach, or switch a live branch;
- do not call opening a JSONL file in a new process “attach” to another Pi owner;
- do not copy PI WEB's `detach-parent` implementation as a general pattern: it rewrites the live session header with `writeFile` ([`piSessionService.ts`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L1648-L1662), [`piSessionService.ts`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L2866-L2879)). Noujiro's product boundary keeps Pi as the session-file owner and uses RPC or the versioned bridge for mutations.

## 3. Terminal ownership

PI WEB treats terminals as a separate host service. `TerminalService` spawns `node-pty` shells under a workspace cwd, stores terminal records in a daemon map, tracks exit state, and publishes lifecycle events ([`terminalService.ts`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L1-L44), [`terminalService.ts`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L187-L234)). It keeps the last 200,000 characters for replay, supports attach/detach, input, resize, Ctrl-C cancellation, and continuation after a command exits ([`terminalService.ts`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L100-L183), [`terminalService.ts`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L265-L276)). The WebSocket route carries raw terminal output and accepts input/resize messages ([`terminalRoutes.ts`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L104-L178)).

PI WEB also exposes a command-run abstraction: a requested command is wrapped in a shell script, run in a PTY, and tracked as queued/running/succeeded/failed. This is useful for its trusted server model but is a broad authority surface ([`terminalService.ts`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L56-L98)).

**Noujiro should reuse:** a separate integrated terminal service, backend PTY ownership, resize and replay, explicit terminal lifecycle, and session-independent terminal tabs.

**Noujiro should improve:** use a Rust PTY backend with macOS process-group cleanup, typed Tauri commands/channels, workspace-root validation, terminal ownership across webview reload, bounded replay, and no arbitrary shell command endpoint exposed to React. The native terminal is the fallback for terminal-only Pi behavior, not the Pi RPC transport.

**Noujiro should reject:** parsing terminal frames as the native chat protocol, embedding interactive Pi as the primary chat surface, or allowing a generic browser command route. PTY preserves TUI behavior; it does not provide semantic agent events or a safe attach protocol.

## 4. Projects and workspaces

PI WEB stores user-added projects through `ProjectService`. Adding a project expands the user path, optionally creates it, canonicalizes it with `realpath`, checks that it is a directory, and persists it in a `ProjectStore` ([`projectService.ts`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L1-L31)). A `WorkspaceService` turns a Git project into its discovered worktrees, uses deterministic ids, labels branches/detached worktrees, and falls back to the project directory for non-Git repositories ([`workspaceService.ts`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L1-L44)).

**Reuse:**

- retain the Project → Workspace → Session vocabulary;
- use canonical paths and explicit project bookmarks;
- treat a worktree as an isolated workspace rather than a second project;
- derive Pi session grouping from session cwd, not from a duplicate transcript database.

**Improve for Noujiro:** apply the already-approved product rules: manual bookmarks, one local running session per project by default, explicit worktree creation/cleanup, crash-recoverable worktree operations, and a clear read-only/fork/take-ownership choice when another owner may exist. PI WEB discovers worktrees, but it does not establish Noujiro's stronger worktree lifecycle or ownership policy.

**Reject:** making a web server's project id the authority for Pi identity, or silently allowing concurrent local sessions to edit one working tree. Noujiro's canonical project cwd, session path, and live owner registry must remain distinct concepts.

## 5. Resources, packages, and extension surfaces

### Pi packages and runtime resources

PI WEB uses Pi's `DefaultPackageManager` and `SettingsManager` for package discovery and mutations. It serializes install/remove/update operations with a promise queue, flushes settings after each mutation, and returns configured package source/scope/filter/path metadata ([`piPackageService.ts`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L1-L143)). This is the right ownership rule: package resolution, installation, and persistence belong to Pi's manager.

PI WEB's browser plugin service is intentionally a different resource type. It discovers bundled, checkout, local-data, and Pi-package-backed plugin roots; reads `piWeb.plugins` metadata; validates plugin ids and relative modules; and serves only assets contained inside the plugin root ([`piWebPluginService.ts`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L103-L207), [`piWebPluginService.ts`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L213-L257)). Enablement is a manifest/config decision; it does not install or update Pi packages ([`docs/config.md`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L14-L16), [`docs/config.md`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L227-L240)).

### Extension UI

When creating a session, PI WEB binds extensions in `mode: "rpc"`, supplies an error callback, and wraps the UI context. Its wrapper deliberately overrides only `notify`; other UI methods delegate to Pi's headless defaults so unsupported dialog behavior cancels safely rather than hanging ([`piSessionService.ts`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L2100-L2154)). Extension load errors become session errors/activity, and notifications are scoped to a session and persisted in a daemon-lifetime notification store ([`piSessionService.ts`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L2120-L2159)).

### Noujiro decision

**Reuse:**

- separate Pi runtime resources from host/browser resources;
- show source, scope, enabled/filtered state, and apply/reload status;
- serialize package mutations and flush through Pi's own manager/CLI;
- use a per-session extension UI state store and explicit extension errors;
- preserve a visible unsupported state rather than silently pretending TUI UI is native.

**Improve:**

- Noujiro's native UI should support the Pi RPC-compatible `select`, `confirm`, `input`, editor, notification, status, widget, title, and composer-prefill protocol where installed Pi `0.80.10` advertises it;
- use the versioned bundled `noujiro-bridge` only for documented operations missing from RPC, with capability negotiation and sanitized results;
- run package install/remove/update through the selected installed Pi CLI, serialize against active session/resource lifecycle, and stop before self-update;
- keep Noujiro's strict native theme separate from Pi TUI themes.

**Reject:**

- do not embed PI WEB's browser-plugin loader as Noujiro's extension model;
- do not edit installed package files or skill frontmatter directly;
- do not let a browser resource manifest become Pi's runtime resource authority;
- do not copy PI WEB's “delegate unsupported UI to headless defaults” without a user-visible Noujiro error. A silently cancelled `select` or `confirm` can change agent behavior; the native GUI should either answer a supported request or fail visibly and safely.

## 6. Git and review

PI WEB's Git implementation is deliberately read-only in this commit. Status runs `git status --porcelain=v2 --branch --untracked-files=all -z`; diff uses `--no-ext-diff --color=never`, supports staged diffs, and synthesizes an untracked-file diff with `git diff --no-index` ([`gitService.ts`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L1-L37)). It parses branch/upstream/ahead/behind and file states, caps output at 2 MiB, truncates stderr to 64 KiB, and kills a command after ten seconds ([`gitService.ts`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L38-L112)). The route resolves the project/workspace before invoking Git ([`gitRoutes.ts`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L1-L25)).

**Reuse:** robust structured status/diff reads, workspace-root resolution, porcelain v2 with NUL-safe paths, output limits, and no-ext-diff behavior. These patterns fit DESIGN.md's review panes.

**Improve:** Noujiro must add the approved host-owned mutations separately: stage/unstage, file-level revert, commit, push, and GitHub PR creation through installed `git`/`gh`, with fresh status before each mutation, agent-settled serialization, confirmation, branch/upstream validation, hooks/signing preserved, and explicit retry-in-terminal failures.

**Reject:** claiming PI WEB teaches commit, push, revert, or PR semantics. This commit exposes no such Git mutation routes; those are Noujiro product work, not architecture to copy. Git must not be a Pi extension bridge or arbitrary shell command.

## 7. Remote access and security boundary

PI WEB is intentionally remote-first. Its public docs describe a browser cockpit connected to a persistent runtime on a server, workstation, or dev box, normally reached through a private network, SSH tunnel, VPN, or authenticated reverse proxy ([`remote-first.html`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6/docs/remote-first.html#L112-L199), [`README.md`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L87-L105)). The web edge defaults to `127.0.0.1` but can be configured; the session daemon defaults to a local Unix socket and can use TCP ([`index.ts`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6/src/server/index.ts#L1-L7), [`sessiond.ts`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6/src/server/sessiond.ts#L91-L120)).

It also supports a fleet model: a gateway stores remote machine base URLs plus bearer tokens/headers, performs HTTP requests with timeouts and blocked-header filtering, and proxies selected WebSocket routes ([`machineService.ts`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L27-L120), [`machineClient.ts`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L49-L198), [`machineProxyRoutes.ts`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L23-L150)). Its WebSocket bridge forwards both directions and closes the opposite side on disconnect/error ([`webSocketBridge.ts`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L1-L31)).

PI WEB documents a trusted-user/server assumption and says it is not a sandbox, permission system, or multi-tenant platform ([`README.md`](https://github.com/jmfederico/pi-web/blob/d5650aef5bc75649bfc8e5cbf5633352dd4381a6#L165-L171)). That is appropriate for its deployment model, but not for Noujiro's local Tauri authority boundary.

**Reuse:** the conceptual separation between runtime host and presentation client, explicit health/capability reporting, clean stream bridging, and persistence independent of the browser.

**Reject for the current Noujiro scope:** remote machines, fleet selection, bearer-token registries, HTTP session APIs, reverse-proxy deployment, and remote browser access. Noujiro is local-only macOS. A Tauri window should call narrow Rust commands and channels, not a localhost HTTP server whose routes are the security boundary. Do not carry PI WEB's trusted-server assumption into a desktop app that can reach local credentials, repositories, terminals, and Pi extensions.

## 8. Noujiro architecture resulting from this research

```text
Tauri React renderer
  │ typed invoke + Tauri Channel<PiEvent>
  ▼
Rust host capabilities
  ├─ PiSupervisor: installed `pi --mode rpc`, one owner/session
  ├─ read-only session/project index
  ├─ noujiro-bridge socket/extension seam where RPC is missing
  ├─ PTY terminal service
  ├─ path-safe files/diff service
  └─ typed Git/`gh` service
       │
       └─ user's Pi config, auth, resources, and session files
```

Recommended ownership rules:

1. Pi owns agent execution, Pi messages, tools, session entries/tree, model/auth/resource resolution, and Pi package semantics.
2. Rust owns child-process lifecycle, RPC framing/correlation, one-owner enforcement, PTY/file/Git capabilities, path validation, and Tauri channels.
3. React owns transcript, review, terminal, settings, and extension-dialog presentation; it receives sanitized structured data only.
4. The native session index is read-only. A live session is mutated through RPC or the versioned bridge, never by rewriting JSONL.
5. `agent_settled` gates Git/resource/worktree mutations; a lost request is reconciled from state/entries rather than blindly retried.
6. Unsupported arbitrary TUI components remain an explicit unsupported boundary. The integrated terminal is the exact interactive fallback.

## 9. Scope classification

| PI WEB pattern | Noujiro decision | Reason |
|---|---|---|
| Long-lived session daemon owns active runtimes | **Reuse concept, improve transport** | Preserve browser-independent ownership, but use installed Pi RPC in Rust. |
| SDK `active` map and pending-open deduplication | **Reuse** | Good one-owner/single-flight lifecycle pattern. |
| SDK `0.80.8` peer runtime | **Reject** | Noujiro must run installed Pi `0.80.10`, not a second Pi runtime. |
| SessionManager-based list/cwd/path identity | **Reuse** | Matches Pi's data model and PRODUCT.md. |
| Per-session event hub, sequence watermark, stream snapshot | **Reuse and adapt** | Pair with RPC events and durable entry cursor. |
| Direct live session-header rewrite for detach | **Reject** | Pi remains the session-file owner. |
| `node-pty` separate terminal service | **Reuse concept, reimplement in Rust** | Native terminal is distinct from agent transport. |
| Arbitrary shell command-run API | **Reject as renderer capability** | Use typed approved host operations or the terminal. |
| Project bookmarks and worktree discovery | **Reuse concept, strengthen lifecycle** | PRODUCT.md requires explicit worktree ownership/cleanup. |
| Pi `DefaultPackageManager` for package mutation | **Reuse ownership, invoke installed CLI/bridge** | Do not duplicate npm/git/package semantics. |
| Browser-side PI WEB plugin manifest/assets | **Reject as Noujiro runtime model** | Noujiro needs Pi resources plus a versioned native bridge, not browser plugins. |
| Read-only Git status/diff | **Reuse implementation lessons** | Fits review; add approved mutations in a separate host service. |
| HTTP/WebSocket session daemon edge | **Reject as local authority** | Tauri IPC is narrower and avoids a local privileged web server. |
| Remote machine federation | **Reject** | Explicit local-only macOS scope. |

## 10. Final recommendation

Issue 7 is resolved as a **selective architecture reference**. PI WEB demonstrates how to keep persistent Pi work independent from a UI, how to reconcile streamed events, and how to separate projects, workspaces, sessions, terminals, resources, and host Git. Noujiro should carry those boundaries into the already-approved Rust/Tauri design.

It should not copy PI WEB's embedded SDK, server/fleet deployment, or broad trusted HTTP surface. Under installed Pi `0.80.10`, the compatibility contract is the installed CLI's RPC mode plus a small `noujiro-bridge` for narrowly defined documented gaps. The local-only Tauri/macOS boundary is an improvement, not a limitation: Rust replaces the web server as the authority boundary, while React remains a typed native presentation client.

No code implementation is part of this resolution.

## Source index

All PI WEB implementation links in this document are pinned to commit [`d5650aef5bc75649bfc8e5cbf5633352dd4381a6`](https://github.com/jmfederico/pi-web/commit/d5650aef5bc75649bfc8e5cbf5633352dd4381a6). The Noujiro constraints are recorded in:

- [`docs/PRODUCT.md`](PRODUCT.md)
- [`docs/pi-feature-parity.md`](pi-feature-parity.md)
- [`docs/pi-gui-integration-research.md`](pi-gui-integration-research.md)
- [`DESIGN.md`](../DESIGN.md)

The inspected Pi executable reports `0.80.10`; this document does not treat PI WEB's `0.80.8` SDK peer range as Noujiro's runtime contract.
