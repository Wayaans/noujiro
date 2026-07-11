# Pi GUI integration research

**Date:** 2026-07-10  
**Pi examined:** installed `@earendil-works/pi-coding-agent` 0.80.6  
**Scope:** Tauri v2 + React desktop GUI which must use the user's installed Pi configuration and sessions.

## Context and conclusion

Noujiro is currently a small Tauri v2/React/Vite desktop shell: Rust only exposes `greet`, the capability grants `core:default` and `opener:default`, and neither the Rust nor JavaScript package currently includes the Tauri shell/process plugin. `src-tauri/tauri.conf.json` also has `security.csp: null`. The visual specification in `DESIGN.md` describes a native chat/review workspace, not an embedded terminal.

**Recommendation: use a Rust-owned child process running the installed `pi --mode rpc`, with a typed Tauri channel from Rust to React and Tauri commands from React to Rust.** Do not make a PTY the primary transport and do not embed the SDK in the first implementation.

This gives the GUI structured agent/tool/session events while preserving Pi's normal resource discovery: launch the user's `pi` with the selected project as `cwd`, inherit the normal environment, and do not pass `--no-session`, `--no-extensions`, or `--no-context-files` unless the user explicitly requests it. RPC is process-isolated, language-agnostic, and specifically documented for custom UIs. The tradeoff is that RPC is not an attach protocol and has a documented gap for TUI-only extension UI.

A local smoke test confirmed the installed executable resolves to `/Users/wayanary/.nvm/versions/node/v24.18.0/bin/pi`, reports version `0.80.6`, and returns a valid correlated `get_state` response over RPC.

## What “reuse installed Pi” means

There are two separate compatibility goals:

1. **Reuse configuration and data:** `~/.pi/agent/settings.json`, `auth.json`, models, extensions, skills, prompts, context files, and session files. RPC and SDK can both do this when their `agentDir`/environment/cwd are left at the normal defaults.
2. **Reuse the exact installed Pi executable/version:** only spawning the installed `pi` CLI guarantees this. An SDK dependency bundled into Noujiro is its own Pi code version, even if it reads the same `~/.pi/agent` data.

The recommendation optimizes for both. A bundled Pi sidecar would be more reproducible, but would not be the user's installed Pi and could load or write data with different semantics.

## Option comparison

| Option | Configuration/session reuse | Streaming and UI fit | Lifecycle and platform cost | Main limitations |
|---|---|---|---|---|
| **PTY-wrapped interactive Pi** | Excellent if launched with the same `cwd`, environment, and `pi` executable. Full TUI, commands, extensions, and session picker remain Pi-native. | Poor for a native React UI: output is ANSI terminal frames, not semantic messages. Requires an ANSI terminal emulator in the webview and maps terminal input, resize, clipboard, mouse, and IME. | High. Unix PTY and Windows ConPTY differ; resize/signals/process-tree cleanup are platform-specific. | No Pi attach API. Cannot discover a process and take over its existing stdin/stdout. TUI output must be parsed or merely displayed as a terminal. |
| **Spawn installed `pi --mode rpc`** | Excellent when launched normally. Supports `--session`, `--session-dir`, normal settings/resources, and session commands. | Best MVP fit. Strict LF-delimited JSONL gives responses, lifecycle events, token deltas, tool progress, state, messages, trees, and extension UI requests. | Moderate. Plain stdin/stdout works on macOS, Linux, and Windows; still need executable discovery, process-tree termination, and Pi's Windows Bash prerequisite. | No daemon/socket/attach protocol. TUI-only extension methods are degraded or no-ops; RPC does not expose the interactive session picker. |
| **Embed Pi SDK** | Can use `AuthStorage.create()`, `DefaultResourceLoader`, `SessionManager`, and the default `~/.pi/agent` data. | Strong semantic API and typed `AgentSession` events/state; no JSONL parser. Still needs a Node runtime/sidecar because Tauri Rust/React cannot directly import a Node package. GUI extension UI binding is application work. | High architectural cost. Must ship or locate Node and a compatible SDK, then create a second bridge to Tauri. Version can diverge from the installed CLI. | Not direct Rust embedding; no automatic reuse of the exact installed CLI code; more responsibility for runtime setup, extension bindings, session replacement, and compatibility. |

### PTY-wrapping interactive Pi

The interactive mode is a terminal application. Pi's TUI components render strings constrained to terminal width and consume terminal key input; custom extension UI is likewise a TUI component. A PTY wrapper therefore preserves the most Pi behavior with the least Pi-specific adaptation, but it produces a terminal surface, not a React model of the conversation.

A PTY implementation needs:

- a Unix PTY and a Windows ConPTY/terminal backend;
- ANSI/OSC parsing, alternate-screen behavior, cursor state, colors, hyperlinks, and terminal resize;
- correct handling of Ctrl-C, EOF, signals, child process groups, shell descendants, and shutdown;
- keyboard, clipboard, mouse, image, and IME behavior in the webview.

It is reasonable as an **“open Pi terminal” fallback**. It is not a good transport for the `DESIGN.md` chat timeline, tool rows, diff panes, settings, or native extension dialogs. Pi's TUI documentation even describes output in terminal-cell terms, which confirms that a PTY is preserving a terminal rather than exposing a GUI API ([TUI docs](file:///Users/wayanary/.nvm/versions/node/v24.18.0/lib/node_modules/@earendil-works/pi-coding-agent/docs/tui.md), [official TUI source](https://github.com/earendil-works/pi/tree/main/packages/tui)).

### Installed CLI in RPC mode

Pi documents RPC as headless operation over JSON commands on stdin, JSON responses on stdout, and streamed agent events on stdout. Commands include prompting, steering, follow-ups, abort, model/thinking control, compaction, session switching, branching, state, messages, entries, tree, stats, and command discovery ([RPC docs](file:///Users/wayanary/.nvm/versions/node/v24.18.0/lib/node_modules/@earendil-works/pi-coding-agent/docs/rpc.md), [official `rpc-mode.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/modes/rpc/rpc-mode.ts), [official RPC types](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/modes/rpc/rpc-types.ts)).

Important protocol facts:

- Framing is **strict JSONL with LF only**. Split only on `\n`; strip an optional trailing `\r`. Do not use Node `readline`, which also treats Unicode line separators inside JSON strings as delimiters.
- Responses have `type: "response"` and can correlate with a caller-supplied `id`. Events have no request id and arrive asynchronously.
- `message_update` provides `text_delta`, thinking deltas, and tool-call deltas. Tool execution updates are correlated by `toolCallId`; their partial results are accumulated snapshots, not deltas.
- `agent_end` is not always the final state: retry, compaction recovery, or queued messages may follow. `agent_settled` is the useful “no automatic continuation remains” boundary.
- Extension dialog requests (`select`, `confirm`, `input`, `editor`) block Pi until the GUI sends the matching `extension_ui_response`. Notifications, status, widgets, title changes, and editor text are fire-and-forget.

The installed package also exports a typed `RpcClient`, but its implementation is designed for a Node client that spawns a process. Noujiro should implement the same small protocol in Rust rather than add Node merely to use that helper ([installed declaration](file:///Users/wayanary/.nvm/versions/node/v24.18.0/lib/node_modules/@earendil-works/pi-coding-agent/dist/modes/rpc/rpc-client.d.ts), [official `rpc-client.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/modes/rpc/rpc-client.ts)).

### SDK embedding

The SDK's `createAgentSession()` supplies a direct `AgentSession` with `prompt`, `steer`, `followUp`, `subscribe`, state, session identity, model controls, compaction, abort, and dispose. `createAgentSessionRuntime()` adds replacement of the active session for new/resume/fork/clone/import. SDK events are already semantic ([SDK docs](file:///Users/wayanary/.nvm/versions/node/v24.18.0/lib/node_modules/@earendil-works/pi-coding-agent/docs/sdk.md), [official `agent-session.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/agent-session.ts), [official SDK source](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/sdk.ts)).

The SDK can reuse the user's data by using the default `AuthStorage`, `ModelRegistry`, `DefaultResourceLoader`, `agentDir`, and `SessionManager.create/open/continueRecent`. It does not, however, make TypeScript run inside the Tauri Rust process or the browser. Noujiro would need a Node helper/sidecar, then a custom Node-to-Tauri protocol. If the helper imports a pinned npm dependency, it can be newer or older than the user's global `pi`; if it dynamically imports the global package, installation layout and Node-version assumptions become fragile.

SDK embedding becomes attractive later if Noujiro needs direct access to every internal state transition, custom tools, or a controlled runtime with a stable Pi dependency. It is not simpler than RPC for this repository's current Rust-only backend.

## Recommended architecture

```text
React state/reducer
       │  invoke commands + Tauri Channel<PiEvent>
       ▼
Rust PiSupervisor (one owned RPC child per active workspace/session)
       │  stdin: command JSONL
       │  stdout: event/response JSONL; stderr: diagnostics
       ▼
installed `pi --mode rpc` (cwd = selected project, normal env/config)
       │
       ├─ ~/.pi/agent: settings, auth, models, global resources, sessions
       └─ project resources: .pi, .agents/skills, AGENTS.md/CLAUDE.md
```

### Process discovery and lifecycle

1. Resolve `pi` without assuming the GUI's PATH equals the user's shell PATH. On macOS/Linux, check an explicit user-selected executable and PATH lookup; on Windows, account for npm `.cmd` shims and use the configured Bash requirement. Probe the resolved executable with `pi --version` before starting a session. Display the resolved path and version in settings.
2. Start with argv, never by concatenating a shell command. Set the selected workspace as `cwd`, inherit the environment by default, and preserve `PI_CODING_AGENT_DIR`, `PI_CODING_AGENT_SESSION_DIR`, `shellPath`, and other user settings. Pass `--session <path|id>` when the user selected a session; use `--continue` only for an explicit “continue recent” action. Do not silently pass `--approve`.
3. Track `Starting → Ready → Running → Idle → Exited`, PID, executable/version, cwd, session id/file, and the last entry cursor. After startup, send `get_state`, `get_entries`, and `get_commands` before rendering the workspace.
4. Keep one owner for a live Pi process. On app close, send `abort`, wait for `agent_settled`/process exit, then terminate the process tree if necessary. On unexpected exit, retain the session identity and offer restart/reconnect rather than automatically starting a second writer against the same file.
5. The process supervisor should be Rust-owned and should not expose arbitrary process spawning to React. Tauri's shell plugin is an official alternative for asynchronous stdout/stdin and sidecar processes, but a user-installed, path-discovered executable is better controlled in a narrowly scoped Rust supervisor than in a general webview shell capability ([Tauri sidecar](https://v2.tauri.app/develop/sidecar), [Tauri shell plugin](https://v2.tauri.app/plugin/shell)).

### JSONL reader and state model

Use an incremental UTF-8 byte decoder and an LF buffer. Parse one complete JSON object at a time; keep protocol stdout separate from stderr and never log diagnostics to stdout. Correlate responses by request id and route extension UI responses by extension request id. Add a maximum line/payload policy at the bridge boundary, but do not truncate Pi protocol records silently.

React should reduce events into semantic records rather than render raw JSON:

- message blocks and streaming text/thinking deltas;
- tool calls and tool progress keyed by `toolCallId`;
- turn/agent/settled/retry/compaction states;
- session metadata, usage, model, thinking level, queue state;
- extension notifications/status/widgets/editor prefill;
- errors and process diagnostics.

For recovery, use the RPC `get_entries` cursor. Pi documents entry ids as durable cursors: `get_entries({ since })` returns entries after the last known id, including after a client restart. On reconnect, first query state and entries, then resume live events. If the cursor is unknown, perform a full reload from the selected session rather than guessing. The GUI must tolerate a dropped streaming delta because the persisted entry/final message is authoritative.

### Tauri IPC

Use an `invoke` command for request/response operations (`pi_start`, `pi_prompt`, `pi_steer`, `pi_follow_up`, `pi_abort`, `pi_switch_session`, `pi_get_state`, `pi_stop`). Pass a Tauri `Channel<PiEvent>` to `pi_start` or `pi_subscribe` for ordered structured streaming. Tauri documents channels specifically for structured progress streaming; its events are one-way fire-and-forget messages better suited to lifecycle notifications ([calling Rust](https://v2.tauri.app/develop/calling-rust), [calling frontend with channels](https://v2.tauri.app/develop/calling-frontend), [IPC concepts](https://v2.tauri.app/concept/inter-process-communication)).

Registered application commands are available to app windows by default in Tauri v2. If Noujiro needs per-window command ACL, restrict them with Tauri's `AppManifest::commands`; plugin permissions belong in capabilities only for plugins actually used. A Rust-owned supervisor does not require exposing the shell plugin to React. React should never receive a raw child stdin/stdout handle, an arbitrary executable path, or an unrestricted “run command” command.

### Extension UI in a React GUI

Map RPC extension requests as follows:

| RPC request | React behavior |
|---|---|
| `select` | modal list; return selected string or cancellation |
| `confirm` | confirmation modal; return boolean |
| `input` | single-line form modal |
| `editor` | multiline editor modal |
| `notify` | toast/activity notification |
| `setStatus` | extension status row keyed by `statusKey` |
| `setWidget` | transcript/sidebar widget keyed by `widgetKey` |
| `setTitle` | optionally update the document/window title |
| `set_editor_text` | prefill the composer, visibly marked as extension-provided |

RPC deliberately degrades TUI-only methods: `custom()` returns `undefined`; custom TUI components, footer/header/editor components, themes, and terminal-only controls are unavailable or no-ops. A GUI must show a clear unsupported-extension result rather than leave the agent waiting. Extensions run with full local user permissions, so their requests should be treated as trusted code behavior, not as harmless UI data ([extensions docs](file:///Users/wayanary/.nvm/versions/node/v24.18.0/lib/node_modules/@earendil-works/pi-coding-agent/docs/extensions.md), [RPC extension UI](file:///Users/wayanary/.nvm/versions/node/v24.18.0/lib/node_modules/@earendil-works/pi-coding-agent/docs/rpc.md#extension-ui-protocol)).

### Sessions and attaching

Pi sessions are append-only JSONL trees under `~/.pi/agent/sessions/`, organized by working directory. Entries carry `id`/`parentId`; Pi exposes `get_entries`, `get_tree`, `switch_session`, `fork`, and `clone` in RPC. The documented session manager also supports listing and opening sessions ([sessions docs](file:///Users/wayanary/.nvm/versions/node/v24.18.0/lib/node_modules/@earendil-works/pi-coding-agent/docs/sessions.md), [session format](file:///Users/wayanary/.nvm/versions/node/v24.18.0/lib/node_modules/@earendil-works/pi-coding-agent/docs/session-format.md), [official `session-manager.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/session-manager.ts)).

RPC has no session-list command and no process/socket attach command. For a GUI session picker, use one of these deliberately bounded approaches:

- MVP: let the user choose a workspace and “continue recent”, or select a known session path through a file dialog.
- Native picker: implement a read-only indexer for the documented session root and JSONL header/session-info fields, then pass the selected path to a newly started RPC process.
- SDK helper: use `SessionManager.list/listAll` in a later Node sidecar if avoiding a duplicate parser is worth the extra runtime.

**Attaching to an already-running Pi is not supported by any of the three choices by default.** A PTY wrapper can attach only to a PTY that Noujiro already owns or to a terminal multiplexer with a separate attach protocol; process discovery alone cannot recover stdin/stdout. RPC is stdin/stdout and has no listener or PID handoff. The SDK can inspect/open a session file in a new runtime, but cannot join another process's in-memory `AgentSession`.

Opening the same session file in a new Pi process is “resume in a new owner,” not attach. Do not allow two active writers to the same session until concurrent-writer behavior has been tested and explicitly designed. The safe MVP behavior is to detect a likely running Pi for the selected session/workspace, warn, and ask the user to quit it or open a fork/new session.

## Trust, security, and privacy

Pi explicitly has no built-in sandbox. Built-in tools and extensions can read/write files, execute shell commands, access credentials, and start processes with the Pi user's permissions. Project trust only controls loading project-local settings/resources; it is not a tool sandbox ([security docs](file:///Users/wayanary/.nvm/versions/node/v24.18.0/lib/node_modules/@earendil-works/pi-coding-agent/docs/security.md), [official trust manager](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/trust-manager.ts)).

RPC is non-interactive: it cannot display Pi's normal trust prompt. With no saved decision, `defaultProjectTrust: "ask"`/`"never"` ignores protected project resources; `--approve` or `--no-approve` is an explicit per-run override. The GUI should surface this state before starting, offer an explicit trust choice, and avoid silently using `--approve`.

Tauri-specific requirements:

- Replace the repository's current `csp: null` with a restrictive CSP before shipping; Tauri says CSP is active only when configured and should allow only trusted hosts ([Tauri CSP](https://v2.tauri.app/security/csp)).
- Keep capabilities narrow. Tauri v2's ACL/capability files control which windows can call plugin/application operations ([capabilities](https://v2.tauri.app/reference/acl/capability), [permissions](https://v2.tauri.app/security/permissions)).
- Do not expose auth file contents, API keys, full extension paths, or arbitrary filesystem paths to React unless needed.
- Treat extension UI, extension commands, and model-generated tool calls as privileged activity. The GUI should preserve Pi's auditability: show tool names, arguments, errors, and approval requests; never auto-confirm extension dialogs by default.
- Add process-boundary validation: selected cwd must be a real directory, session paths must be constrained to known/user-approved locations, and all child arguments must be structured.

## Reconnect and failure behavior

A disconnect can mean a Tauri webview reload, a broken pipe, a crashed Pi process, or a provider/network failure. The supervisor should distinguish these states:

1. Keep the child alive when only the webview subscriber disappears.
2. On a new subscriber, send `get_state` and `get_entries` from the durable cursor before resuming live delivery.
3. If the child exited, show stderr/version/exit status and offer restart using the same session or fork; never replay a prompt automatically unless the user confirms.
4. If a request response is lost, mark it unknown rather than retrying commands that may have been accepted. Reconcile with state/entries.
5. On a protocol parse error, stop accepting further records, preserve the raw diagnostic in logs, and restart only after user-visible failure handling.
6. On a lost extension dialog, cancel it if possible or terminate/restart the affected process; otherwise Pi can remain blocked waiting for its response.

## Cross-platform support

RPC avoids most PTY complexity and should be the common desktop path. The remaining platform issues are real:

- Pi requires a Bash shell on Windows; the installed Pi settings may specify `shellPath`, otherwise Pi checks Git Bash and `bash.exe` on PATH ([Windows docs](file:///Users/wayanary/.nvm/versions/node/v24.18.0/lib/node_modules/@earendil-works/pi-coding-agent/docs/windows.md)).
- GUI-launched macOS apps often have a shorter PATH than a terminal. Node version managers and npm global shims make explicit executable selection important.
- Windows process termination and `.cmd`/shell resolution differ from Unix. Test prompt, abort, child shell, and shutdown—not just startup.
- Tauri sidecars require a target-triple-suffixed binary for every architecture. That is useful for a bundled helper, but bundling Pi would conflict with the requirement to use the user's installed Pi ([Tauri sidecar target binaries](https://v2.tauri.app/develop/sidecar)).
- This design is for desktop. A mobile Tauri target should not assume a local Node/npm-installed `pi` or a normal home-directory session store.

## MVP

1. Add a Rust `PiSupervisor` and a small typed `PiEvent`/request model; locate and version-check the installed `pi` with an explicit path override.
2. Spawn one `pi --mode rpc` child with selected `cwd`, inherited Pi environment, and a selected session/continue mode. Implement strict JSONL framing, stderr capture, request correlation, graceful stop, and process-state reporting.
3. Add Tauri commands plus a Tauri channel. Render text, thinking, tool execution, errors, compaction/retry, model, queue, and settled states in the React reducer.
4. Implement prompt, steer, follow-up, abort, state, stats, and reconnect via `get_entries` cursors.
5. Implement “continue recent” and “open session path”; add a read-only session index only if the first UI requires a full picker.
6. Implement RPC extension dialogs and notifications. Show a useful unsupported notice for `custom()`/TUI-only UI.
7. Add explicit project-trust and dangerous-tool UX, configure CSP and capabilities, and test macOS, Linux, and Windows with the user's normal settings/extensions.
8. Add an optional “Open in external terminal” action rather than embedding a PTY in the native GUI.

## Risks and open questions

### Risks

- Pi updates may add RPC commands/events or alter extension UI behavior; pin and test against a supported version range while still launching the installed executable.
- No RPC session picker or attach protocol means session discovery and already-running Pi require product decisions.
- Concurrent processes writing one session may corrupt, race, or create confusing branches; enforce single ownership until verified.
- A user extension can block on UI or perform arbitrary local work; GUI lifecycle and trust prompts must account for it.
- Large tool outputs, image payloads, and high-frequency deltas can pressure the Tauri channel and React render loop.
- Installed executable discovery, Node version managers, npm shims, and Windows Bash cause support failures that a bundled sidecar would avoid.

### Open questions

1. Must Noujiro show every session across every project on day one, or is “continue recent/open path” sufficient for MVP?
2. Should an already-running Pi be refused, offered as read-only history, or supported through an explicit Noujiro-launched broker in a later release?
3. Which RPC extension UI surface is required for the first extension set, and what should happen when an extension calls `custom()`?
4. Should the GUI honor the user's saved project trust decision only, or offer a one-run trust decision with an audit trail?
5. Is the product desktop-only, and which Windows Bash distributions are supported?
6. What Pi version range is acceptable when the user's global install upgrades independently of Noujiro?
7. Is a future bundled Node/SDK helper acceptable for richer session indexing or direct SDK control, despite not being the exact installed CLI?

## Sources

### Pi: installed official package and official repository

- Installed package metadata: `/Users/wayanary/.nvm/versions/node/v24.18.0/lib/node_modules/@earendil-works/pi-coding-agent/package.json` (0.80.6; repository `https://github.com/earendil-works/pi.git`).
- [Pi official repository](https://github.com/earendil-works/pi)
- [RPC docs](file:///Users/wayanary/.nvm/versions/node/v24.18.0/lib/node_modules/@earendil-works/pi-coding-agent/docs/rpc.md) · [SDK docs](file:///Users/wayanary/.nvm/versions/node/v24.18.0/lib/node_modules/@earendil-works/pi-coding-agent/docs/sdk.md)
- [Extensions docs](file:///Users/wayanary/.nvm/versions/node/v24.18.0/lib/node_modules/@earendil-works/pi-coding-agent/docs/extensions.md) · [Security docs](file:///Users/wayanary/.nvm/versions/node/v24.18.0/lib/node_modules/@earendil-works/pi-coding-agent/docs/security.md)
- [Sessions docs](file:///Users/wayanary/.nvm/versions/node/v24.18.0/lib/node_modules/@earendil-works/pi-coding-agent/docs/sessions.md) · [Session format](file:///Users/wayanary/.nvm/versions/node/v24.18.0/lib/node_modules/@earendil-works/pi-coding-agent/docs/session-format.md) · [Settings](file:///Users/wayanary/.nvm/versions/node/v24.18.0/lib/node_modules/@earendil-works/pi-coding-agent/docs/settings.md)
- [Official RPC mode source](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/modes/rpc/rpc-mode.ts) · [RPC client source](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/modes/rpc/rpc-client.ts)
- [Official AgentSession source](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/agent-session.ts) · [SessionManager source](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/session-manager.ts) · [Trust manager source](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/trust-manager.ts)

### Tauri v2 official sources

- [Calling Rust commands](https://v2.tauri.app/develop/calling-rust)
- [Calling the frontend and channels](https://v2.tauri.app/develop/calling-frontend)
- [Inter-process communication concepts](https://v2.tauri.app/concept/inter-process-communication)
- [Shell plugin](https://v2.tauri.app/plugin/shell) · [Sidecars](https://v2.tauri.app/develop/sidecar)
- [Permissions](https://v2.tauri.app/security/permissions) · [Capabilities](https://v2.tauri.app/reference/acl/capability) · [CSP](https://v2.tauri.app/security/csp)

### Repository context inspected

- `DESIGN.md`: native dark React workspace with chat, tools, review/diff, terminal, settings, and skills states.
- `src-tauri/src/lib.rs`: only `greet`; no process supervisor.
- `src-tauri/Cargo.toml`: Tauri 2 and opener only; no shell/process plugin.
- `src-tauri/capabilities/default.json`: `core:default` and `opener:default` only.
- `src-tauri/tauri.conf.json`: desktop window; CSP currently `null`.
- `package.json`: React 19, Vite, Tauri 2, and no Node Pi SDK dependency.
