# Noujiro / Pi feature-parity research

**Date:** 2026-07-10  
**Pi examined:** installed `@earendil-works/pi-coding-agent` **0.80.6**  
**Product boundary:** Noujiro is a Tauri + React native GUI. It must drive the user's installed Pi executable with `pi --mode rpc`, reuse the user's existing configuration and sessions, and must not fork or reimplement Pi.

This is a research and scope document only. It proposes no app implementation.

## Visual product contract

`DESIGN.md` and every image under `docs/references/` are the strict visual authority. The screenshots depict another harness, so Noujiro copies their geometry, density, hierarchy, pane behavior, and interaction styling—not their Codex-specific product semantics.

Required semantic adaptation:

- Sidebar projects contain the sessions indexed for each Pi working directory.
- “Plugins” becomes Pi **Extensions**; the management surface must also cover skills, prompts, themes, and packages without pretending they are the same resource type.
- Chat renders Pi messages, thinking, tool calls/results, queues, retries, compaction, and extension UI rather than terminal frames.
- Settings expose Pi models, thinking, delivery, compaction, retry, trust, tools, resources, executable/version, session storage, and keybindings; Codex-only settings are not copied.
- Tree, fork, clone, session switching, resource management, and any terminal/review panes use the reference interaction language and exact `DESIGN.md` tokens.
- Reference-only capabilities that Pi does not provide are not silently invented. They require a separate Noujiro product decision.

## Executive conclusion

Noujiro can provide a native GUI equivalent for most Pi behavior without pretending that RPC is the interactive TUI protocol:

- **RPC is sufficient for the agent loop and most session/model controls.** It has prompting, streaming, steering, follow-ups, abort, model/thinking control, compaction, bash, state, messages, statistics, session switching, fork, clone, entries, tree inspection, export-to-HTML, naming, command discovery, and an extension-UI sub-protocol. [R1]
- **`get_tree` is read-only.** It returns the tree and `leafId`; it does not move the active leaf. `/tree` navigation is implemented by `ExtensionCommandContext.navigateTree()`, not by an RPC command. [R1][E1][E2]
- **RPC built-in TUI commands do not execute.** `get_commands` contains extension commands, prompt templates, and skills only. The RPC documentation explicitly says built-ins such as `/settings` and `/hotkeys` are interactive-mode-only and would not execute if sent via `prompt`. [R1][E1]
- **A small Noujiro bridge extension is the right compatibility seam** for tree navigation, reload, runtime tool/resource introspection, settings, scoped models, and persistent trust. It should call Pi's documented/exported APIs rather than parse or reproduce Pi's internal behavior.
- **Package installation/removal/list/update belongs to the installed CLI**, invoked as a separately owned, serialized operation. `pi config` is a TUI selector; use the bridge for resource toggles or a PTY for the exact Pi selector. [P1][PC1]
- **Session indexing can be native and read-only.** The documented JSONL header, `id`/`parentId` tree, `session_info`, and `SessionManager.list/listAll` capabilities support a project/session manager. Session mutation must remain with the one Pi owner process. [S1][S2]
- **There is no documented attach protocol or session-file writer lock.** Noujiro must not attach to an arbitrary running Pi process or allow two active writers for one session. Existing-process attach and generic native rendering of arbitrary TUI extension components remain unavailable without upstream protocol changes; PTY is only a full Pi-terminal fallback. [S2][E1][T1]

## Classification legend

Each row has one primary delivery classification:

| Code | Meaning | Parity claim |
|---|---|---|
| **DRPC** | Direct RPC command/response/event or documented RPC extension-UI protocol. | Pi owns behavior; Noujiro renders the result. |
| **NATIVE** | Native GUI equivalent built from documented Pi data or installed Pi CLI behavior. | Equivalent workflow, not a claim that a TUI command executed over RPC. |
| **BRIDGE** | Achievable through a small Noujiro extension loaded into the installed Pi. | The extension calls Pi's exported/documented APIs and reports structured results through RPC-visible messages/UI requests. |
| **PTY** | Exact Pi interactive behavior through `pi` in an external terminal or PTY. | Full Pi TUI fallback, not native React parity. |
| **UPSTREAM** | Not available to Noujiro's native RPC GUI without a Pi protocol/API change. | Do not mark complete. A PTY may still cover the user workflow separately. |

A row marked `BRIDGE + PTY` means the bridge can provide the native path for the bounded operation, while PTY remains the exact fallback for behavior that is inherently TUI-specific.

## Evidence-backed feature matrix

### Agent loop, startup, and editor input

| Pi feature | Classification | Evidence and boundary |
|---|---|---|
| Initial prompt, text streaming, assistant/thinking/tool-call deltas | **DRPC** | `prompt` accepts text/images; events include `message_update`, `message_end`, tool execution events, `agent_end`, and `agent_settled`. `agent_settled`, not merely `agent_end`, is the stable idle boundary because retry, compaction recovery, or queued continuations may follow. [R1] |
| Steering and follow-up queue | **DRPC** | `steer`, `follow_up`, `set_steering_mode`, `set_follow_up_mode`, `queue_update`, and the documented `streamingBehavior` semantics cover Enter/Alt-Enter-style delivery. [R1][U1] |
| Abort agent work, retry, bash, and bash abort | **DRPC** | `abort`, `abort_retry`, `set_auto_retry`, `bash`, and `abort_bash` are RPC commands. The direct RPC `bash` result is recorded into Pi context for the next prompt. [R1] |
| Native composer, multiline editing, undo/delete/cursor behavior | **NATIVE** | React can provide a native editor and send the resulting prompt/images through `prompt`, `steer`, or `follow_up`. Exact Pi TUI key behavior is documented in `keybindings.md`; it is not an RPC editor API. [K1][U1] |
| Pi `@` file reference and path completion | **NATIVE + PTY** | Noujiro may provide a file picker/attachment UI and construct documented image/text inputs. Exact Pi editor completion and `@` interaction remain available in external Pi. The RPC `prompt` contract only accepts message text and images; it does not expose the TUI completion provider. [R1][U1] |
| Images pasted or dragged into a prompt | **NATIVE** | RPC `prompt`, `steer`, and `follow_up` accept `ImageContent`; the GUI can map clipboard/drop input to that documented payload. [R1] |
| `!command` / `!!command` editor shortcuts | **NATIVE** | The native GUI can expose explicit “run bash” and “run without context” actions using RPC `bash` and `excludeFromContext`. Exact typed-prefix parsing is an interactive editor feature, not a required RPC behavior. [R1][U1] |
| Ctrl+G external editor | **NATIVE + PTY** | Native React can offer a multiline editor. Exact configured `externalEditor`, `$VISUAL`, `$EDITOR`, or Pi fallback behavior is a PTY/external-editor path. [U1][K1][S3] |
| Clipboard copy of last assistant answer | **NATIVE** | Use RPC `get_last_assistant_text` and the OS clipboard. The RPC supplies the text; the clipboard action is GUI-owned. [R1][U1] |
| Startup header: cwd, loaded context, prompts, skills, extensions | **NATIVE + BRIDGE** | `get_commands` exposes invokable extension/prompt/skill commands and source metadata. The bridge may report loaded resource/source metadata; the GUI must not infer ownership from command names or path parsing. The TUI startup header itself is not an RPC surface. [R1][E1][E2] |
| Startup options: cwd, installed executable, provider/model, name, session, session-dir, no-session | **NATIVE** | Start the installed executable with structured argv and selected `cwd`; use documented CLI options `--provider`, `--model`, `--name`, `--session`, `--session-dir`, and `--no-session`. Preserve the user's environment/config by default. [U1][S3][A1] |
| Continue recent (`-c`) | **NATIVE** | Explicitly start a new owned RPC process with `--continue`; do not guess that an existing process can be attached. [U1][S2] |
| Pi version check and executable selection | **NATIVE** | Resolve the user's installed executable and probe `--version` before starting. Package metadata confirms the installed version is 0.80.6 and the official repository is `https://github.com/earendil-works/pi.git`. [A1] |
| Windows shell prerequisite | **NATIVE** | Pi requires Bash on Windows and documents Git Bash, `bash.exe` on PATH, or `shellPath`. Surface this before starting rather than silently changing the user's shell. [W1] |

### Interactive commands and keybindings

| Interactive command/action | Classification | Evidence and boundary |
|---|---|---|
| `/login` and API-key setup | **BRIDGE** | The bridge can use the installed `ModelRegistry`/`AuthStorage` APIs and RPC extension UI for a bounded API-key form, without owning credential resolution. Credentials live in `~/.pi/agent/auth.json`; Pi's documented priority is runtime override, auth file, OAuth token, environment, then fallback. Do not expose secret values to React. [P1][A2][M1] |
| `/login` built-in OAuth/subscription flow | **PTY** | OAuth is interactive and Pi's built-in flow owns provider-specific browser/device callbacks. The documented RPC protocol has no login command. Use external Pi for exact built-in OAuth until a tested bridge can invoke the provider callbacks without reproducing them. [R1][P2][A2] |
| `/logout` | **BRIDGE** | A small bridge can call the installed `AuthStorage.logout()` for a selected provider and report status, or use PTY for the exact built-in selector. Auth storage uses file locking for multi-process credential updates. [A2][P3] |
| `/model`, Ctrl+L, model cycle | **DRPC** | `set_model`, `cycle_model`, and `get_available_models` are direct RPC commands. Pi validates configured auth before selecting a model. [R1][A2] |
| Thinking level and Shift+Tab | **DRPC** | `set_thinking_level` and `cycle_thinking_level` are direct RPC commands; supported levels are model-dependent and clamped by Pi. [R1][E1] |
| `/scoped-models` and enabled model cycle list | **BRIDGE** | The RPC protocol can cycle/list models but has no scoped-models save command. The installed `SettingsManager` exposes `getEnabledModels`/`setEnabledModels`; the bridge can use that documented setting and reload/restart as required. [R1][SM1][E2] |
| `/settings` common settings UI | **BRIDGE** | Built-in `/settings` is TUI-only. The installed `SettingsManager` exposes typed settings and persistence; use it from a bridge rather than raw JSON mutation. Settings are global `~/.pi/agent/settings.json` plus project `.pi/settings.json`, with project override and trust rules. [R1][SM1][E1] |
| `/settings` values with immediate RPC state | **DRPC + BRIDGE** | Model, thinking, queue modes, auto-compaction, and auto-retry have RPC commands. Theme, editor, trust, resource paths, retry details, and other settings require the bridge or a new process. Do not report a file write as active runtime state until Pi has reloaded/restarted. [R1][SM1] |
| `/resume` current-project picker | **NATIVE** | There is no RPC session-list command. Build a read-only picker from documented session storage/headers or a later helper using `SessionManager.list(cwd)`, then start a new RPC owner with `--session <path>`. This is an equivalent picker, not an invocation of Pi's TUI selector. [S1][S2][U1] |
| `/resume` all-project picker | **NATIVE** | Use the documented `SessionManager.listAll()` model or a read-only index of the documented sessions root and JSONL metadata. The selected session must be opened by a new Pi owner process. [S1][SD1] |
| `/new` | **DRPC** | `new_session` directly creates a fresh session and supports optional `parentSession`. [R1] |
| `/name` / Ctrl+R rename | **DRPC** | `set_session_name` is direct RPC; `session_info` entries persist names. [R1][S2] |
| `/session` | **DRPC** | Compose `get_state` and `get_session_stats`; both expose session id/file/name and usage information. [R1] |
| `/tree` display/search/filter/labels | **DRPC + NATIVE** | `get_tree` supplies the full tree, children, resolved labels, label timestamps, and `leafId`. Noujiro can render search/filter/fold/label UI natively using documented tree data. [R1][S1][S2] |
| **`/tree` navigation to a target entry** | **BRIDGE** | **Critical gap:** RPC has `get_tree` but no `navigate_tree` command. `prompt` cannot invoke `/tree` because built-in TUI commands do not execute in RPC. A loaded extension command must call `ExtensionCommandContext.navigateTree(targetId, options)`, including summarize/custom-instructions/label options. The bridge should return the new leaf and any editor text through RPC-visible state/messages, then Noujiro refreshes `get_entries`/`get_tree`. [R1][E1][E2][AS1] |
| `/tree` branch summarization | **BRIDGE** | `navigateTree` exposes `summarize`, `customInstructions`, `replaceInstructions`, and `label`; branch-summary events/entries are documented. [E1][C1][AS1] |
| `/fork` user-message selector | **DRPC** | `get_fork_messages` returns selectable user entry IDs; `fork(entryId)` creates a new session and returns the source text/cancellation. [R1] |
| `/clone` | **DRPC** | `clone` is a direct RPC command that duplicates the current active branch into a new session. [R1][S2] |
| `/compact` | **DRPC** | `compact` accepts optional instructions and returns `CompactionResult`; auto-compaction can be toggled directly. [R1][C1] |
| `/export` HTML | **DRPC** | `export_html` returns the output path and accepts an optional path. [R1] |
| `/export` JSONL branch | **NATIVE** | RPC does not expose `export_jsonl`, but the documented session header, entries, tree, active `leafId`, and JSONL format permit a read-only GUI export of the selected branch. It must preserve the documented header/entry shapes and must not mutate the live file. [R1][S2][AS2] |
| `/import <file>` | **PTY** | No RPC import command is documented. Do not emulate import by blindly copying JSONL or writing a live session. Use Pi's exact interactive import until an upstream import RPC or a narrowly tested bridge operation exists. [U1][S2] |
| `/copy` | **NATIVE** | See clipboard row above: `get_last_assistant_text` plus native clipboard. [R1] |
| `/share` | **PTY** | The documented share operation uploads a private GitHub gist and has no RPC command or package-manager API. Use external Pi for exact behavior; do not silently substitute a different sharing service. [S1][U1] |
| `/reload` | **BRIDGE** | Built-in `/reload` is TUI-only. A bridge command can call `ExtensionCommandContext.reload()`, which reloads extensions, skills, prompts, themes, and context files and emits shutdown/start/resource-discovery events. Treat the command as terminal after `await reload()`. [R1][E1][E2] |
| `/trust` persistent decision | **BRIDGE** | RPC never shows Pi's trust prompt. The installed `ProjectTrustStore` exposes get/set operations, and the bridge can persist the user's explicit decision; restart/reload is required for it to affect already-resolved resources. [U1][SEC1][TM1] |
| `--approve` / `--no-approve` one-run trust | **NATIVE** | Start the owned RPC process with the explicit documented flag chosen by the user. Never silently pass `--approve`. In RPC mode `defaultProjectTrust: "ask"` does not show a prompt; it ignores project resources unless trust is already saved or overridden. [U1][SEC1] |
| `/hotkeys` | **NATIVE** | Render a GUI keymap from documented defaults and the user's `~/.pi/agent/keybindings.json`; applying the file requires the documented `/reload` bridge or a restart. [K1][E1] |
| `/changelog` | **NATIVE** | Display the installed package's `CHANGELOG.md`; exact Pi TUI command remains a PTY fallback. [A1][U1] |
| `/quit` | **NATIVE** | Noujiro's supervisor owns shutdown: abort/wait for settled/exit, then terminate only if necessary. There is no RPC `quit` command; do not leave a second writer running. [R1][S2] |

### Tools, resources, and customization

| Pi feature | Classification | Evidence and boundary |
|---|---|---|
| Built-in tools (`read`, `bash`, `edit`, `write`, `grep`, `find`, `ls`) | **DRPC** | Pi executes them in the owned RPC process; tool lifecycle events carry names, arguments, progress, results, and errors. RPC `bash` is also directly callable. [R1][U1] |
| Tool output, diffs, images, errors, and expansion | **NATIVE** | React renders the documented event/result payloads and owns expansion state. Pi's TUI renderers are terminal components and are not a React protocol. [R1][T1] |
| Tool enable/disable at runtime | **BRIDGE** | The extension API exposes `getActiveTools`, `getAllTools`, and `setActiveTools`, including built-in and dynamic tools. A bridge can expose a structured tool selector; changes apply on the next agent turn. [E2][AS3] |
| Tool allow/deny at startup | **NATIVE** | Start the installed CLI with documented `--tools`, `--exclude-tools`, `--no-builtin-tools`, or `--no-tools`. [U1] |
| Custom extension tools and commands | **DRPC + BRIDGE** | RPC streams custom tool events and `get_commands` exposes extension commands. A GUI can invoke extension commands through `prompt`; a bridge is needed when the GUI needs structured custom-tool inventory or controls. [R1][E1][E2] |
| Arbitrary extension `ctx.ui.select/confirm/input/editor` | **DRPC** | RPC has a documented request/response sub-protocol. Dialog requests block Pi until Noujiro replies with the matching request id. [R1] |
| Extension notifications/status/widgets/title/editor prefill | **DRPC** | These are fire-and-forget RPC extension UI requests and map directly to toast/status/widget/title/composer state. [R1] |
| Arbitrary extension `ctx.ui.custom()` TUI component | **PTY** for full behavior; **UPSTREAM** for native serialization | In RPC, `custom()` returns `undefined`; direct TUI component factories, footer/header/editor components, themes, and terminal controls are degraded/no-op. A generic React representation cannot be derived from the documented RPC protocol. [R1][E1][T1] |
| Extension custom editor/footer/header/terminal input | **PTY** for exact behavior; **UPSTREAM** for native parity | The extension API is terminal-cell/TUI-oriented. Native Noujiro can provide its own composer/footer, but cannot claim to render an arbitrary installed extension's TUI component without an upstream component protocol. [E1][T1] |
| Skills discovery/invocation | **DRPC + NATIVE** | `get_commands` reports `skill` commands; `prompt` expands `/skill:name`. A native resource view can read documented locations and source metadata, but Pi remains the loader/executor. [R1][SK1][E1] |
| Prompt-template discovery/invocation | **DRPC + NATIVE** | `get_commands` reports prompt commands; `prompt` expands them. Native GUI may list documented prompt locations but must send invocation to Pi rather than expand Markdown itself. [R1][PT1] |
| Theme discovery/selection | **BRIDGE + NATIVE** | Theme files and package locations are documented. RPC's extension UI explicitly degrades `getAllThemes`, `getTheme`, and `setTheme`; use a bridge to persist Pi's theme setting/reload, while Noujiro may use its own native visual theme. Exact Pi TUI theme rendering is PTY-only. [R1][TH1][SM1] |
| Keybinding management | **NATIVE + BRIDGE** | The documented JSON schema/default IDs can be displayed/edited natively; bridge `/reload` applies them in the Pi process. [K1][E1] |
| Context files / system prompt resources | **BRIDGE + NATIVE** | Resource reload and `resources_discover` are extension surfaces. The GUI may show paths/status; it must not invent a second resource loader. [E1][RL1] |

### Packages and resource enable/disable

| Operation | Classification | Exact supported path and limitation |
|---|---|---|
| `pi install <source>` | **NATIVE** | Run the installed Pi CLI with a structured argv. Sources include npm, git/URL, and local paths; `-l` writes project settings. This preserves Pi's package resolution/install behavior. Serialize against the active Pi process and ask for trust for project scope. [P1][PC1][U1] |
| `pi remove` / `pi uninstall` | **NATIVE** | Invoke the installed CLI; `uninstall` is the documented alias for `remove`. Do not delete package directories directly. [P1][PC1] |
| `pi list` | **NATIVE** | Invoke the installed CLI or use the documented package manager's configured-package model for a read-only view. `list` reports configured packages, not a promise that every resource is enabled. [P1][PM1][PC1] |
| `pi update --extensions` / `--all` | **NATIVE** | Invoke Pi's CLI. `--extensions` updates packages; `--all` updates Pi and packages; pinned npm versions/git refs are not moved automatically. [P1][PC1] |
| `pi update --self` / Pi CLI update | **NATIVE, serialized** | Stop or quiesce the owned RPC process before updating the executable. Never replace the executable while it is the active owner. [P1][PC1][A1] |
| Package trust and project-local install | **NATIVE** | Package commands use Pi's project trust flow; `--approve`/`--no-approve` are per-command overrides, while `pi update` never prompts. Surface the chosen trust scope. [U1][P1] |
| `pi config` exact TUI selector | **PTY** | `pi config` is documented as an interactive selector with Tab between global and project-local modes. It is not an RPC command. [P1][PC1] |
| Enable/disable package extensions, skills, prompts, themes | **BRIDGE** | Use the installed `DefaultPackageManager.resolve()`/`ResolvedResource.enabled` model and `SettingsManager` package/filter setters, or invoke the exact selector via PTY. Package filters are documented: omitted type loads all, `[]` loads none, `!pattern` excludes, `+path` force-includes, `-path` force-excludes; project entries can override/delta global entries. The bridge must change settings through Pi's own manager, not edit installed package files. [P1][PM1][SM1] |
| Enable/disable top-level local resource paths | **BRIDGE** | `SettingsManager` exposes typed extension/skill/prompt/theme path setters. Trust applies to project-local resources; report whether a resource is user, project, package, or temporary. [SM1][SEC1] |
| “Manage packages” without reimplementing Pi | **NATIVE + BRIDGE** | CLI owns install/remove/update/list; the bridge owns live resource status/toggles/reload; Pi owns discovery, filters, dependency install, trust, and execution. Noujiro must not implement npm/git resolution, package manifests, deduplication, or dependency installation. [P1][PM1][RL1] |

### Sessions and projects

| Capability | Classification | Evidence and boundary |
|---|---|---|
| Read current state/messages/entries/tree | **DRPC** | RPC exposes `get_state`, `get_messages`, `get_entries`, and `get_tree`. `get_entries({ since })` provides a durable entry-id cursor across GUI restarts; an unknown cursor is an error and requires a full reload. [R1] |
| Session stats/cost/context | **DRPC** | `get_session_stats` returns aggregate message/tool/token/cost/context usage. [R1][AS2] |
| New, switch, fork, clone | **DRPC** | RPC has `new_session`, `switch_session`, `fork`, and `clone`; extension hooks can cancel session replacement/fork. [R1][E1] |
| Branch navigation after bridge | **BRIDGE** | The bridge calls `navigateTree`; then Noujiro reconciles with `get_state`, `get_entries`, and `get_tree`. Never change `leafId` by editing JSONL. [E2][AS1][S2] |
| Export/read-only history | **NATIVE + DRPC** | RPC is authoritative for the active stream. Native indexing reads documented JSONL metadata; HTML export uses RPC. [R1][S2] |
| Delete sessions | **NATIVE** | Pi documents deletion of `.jsonl` files and interactive `/resume` deletion (trash when available), but RPC has no delete command. Noujiro should offer a confirmed, ownership-checked delete using the documented session root, or use the Pi picker in PTY. Never delete an active owner's file. [S1][U1] |
| Project list | **NATIVE** | Pi organizes sessions by working directory; the session header records `cwd`, and `SessionManager.listAll()` is documented. Noujiro can index project directories from session headers without inventing a Pi project database. [S1][S2] |
| Project/session identity | **NATIVE** | Primary identity is canonical `cwd`; session identity is header `id`/file path; display identity is the latest `session_info.name`; parent lineage is `parentSession`. [S2] |
| One active owner per session file | **NATIVE supervisor policy** | Pi's documented `SessionManager` is append-only and uses synchronous append/rewrite operations, but no session lock/lease is documented. Noujiro must enforce one child process per session path and refuse/warn on a second writer. [S2][AS4] |
| Multiple projects at once | **NATIVE supervisor policy** | Separate Pi processes are acceptable only when their session files are distinct and each has one owner. Shared global settings/auth/package writes still need serialized operations; Pi provides file locking for auth and settings, not a documented session lock. [P3][AS4][SM1] |
| Attach to an already-running Pi | **UPSTREAM** | RPC is stdin/stdout for the process Noujiro starts; it has no listener, broker, PID handoff, or attach command. Opening the same file in a new process is resume, not attach. A PTY can only be attached when Noujiro owns or has an external terminal/multiplexer attach protocol. [R1][S2] |

## Project/session manager model

The project manager should be a **read-only index plus an explicit Pi-process owner registry**, not a second session runtime.

### Stored identities

1. **Project:** canonicalized Pi working directory (`SessionHeader.cwd`). A project may have no saved session yet; it can still be launchable.
2. **Session:** session file path plus header `id`. The default layout is `~/.pi/agent/sessions/--<encoded-cwd>--/<timestamp>_<uuid>.jsonl`; a configured `sessionDir`, `PI_CODING_AGENT_SESSION_DIR`, or `--session-dir` changes the root. [S2][SM1]
3. **Display metadata:** latest `session_info.name`, file timestamps, message count, first message, and `parentSession` where available. These are documented `SessionInfo`/session-entry fields, not a new Noujiro schema. [S2]
4. **Live owner:** in-memory record `{ sessionPath, cwd, pid, executable, version, state, lastEntryId }`. It is a process lease owned by Noujiro, not persisted as authoritative Pi data.

### Read and mutation rules

- The indexer may read session headers and documented JSONL entries to display project/session lists. It must treat malformed or partially written files as unavailable, not repair them.
- The active process is authoritative for live state. On start/reconnect, query `get_state`, then `get_entries({ since })` or a full `get_entries`, then `get_tree`.
- The GUI may invoke only documented RPC mutations or bridge commands. It must not change `parentId`, `leafId`, labels, compaction entries, or messages by writing the session file.
- To switch, fork, clone, or navigate, wait for the active process to be idle/settled as required by the RPC/extension contract and reconcile by entry cursor afterward.
- Session deletion is a separate confirmed filesystem operation and is forbidden while any Noujiro owner references the file.

### Safe multi-process ownership

Pi's `AuthStorage` explicitly uses file locking for concurrent credential/token refresh, and `SettingsManager` uses file locking for settings persistence. The installed `SessionManager` declarations and implementation describe append-only files but do **not** provide a session lock or owner lease. Therefore:

1. Noujiro starts at most one RPC child for a given session path.
2. A second Noujiro window, external Pi, or recovered process is not assumed safe merely because the file exists. Warn and require the user to quit the other owner, choose a fork, or open read-only history.
3. Package/config/auth/settings operations are serialized with active Pi lifecycle where their files/resources overlap. `pi update --self` requires the Pi child to be stopped before replacing the executable.
4. If the GUI disconnects, keep the child alive where possible; on re-subscription reconcile by `get_state` plus the durable entry cursor. If the child exited, offer restart/fork and never replay an uncertain prompt automatically.
5. A lost extension dialog can leave Pi waiting. Cancel/restart with explicit user feedback rather than auto-answering a confirmation.

This is conservative because the documented protocol does not establish stronger guarantees. It can be relaxed only after a tested Pi session-lock/ownership protocol exists.

## Bridge extension contract (research proposal)

The bridge is intentionally small and Pi-facing. It should be loaded by the installed Pi from a trusted global extension path or an explicit `-e` path; it should not become a replacement agent runtime.

Candidate bridge commands:

- `noujiro-navigate-tree`: call `ctx.navigateTree()`; accept target id and documented summarization options.
- `noujiro-reload`: call `await ctx.reload(); return`.
- `noujiro-settings`: use installed `SettingsManager` typed setters/getters and flush; return a sanitized settings snapshot.
- `noujiro-scoped-models`: use `SettingsManager` enabled-model patterns.
- `noujiro-tools`: use extension API active/all tool methods.
- `noujiro-resources`: use Pi's package/resource manager and return source/scope/enabled metadata without source contents or secrets.
- `noujiro-trust`: use the installed `ProjectTrustStore` after explicit GUI confirmation; report that a restart/reload is needed.
- `noujiro-api-key-login/logout`: only for the bounded, tested credential path; keep OAuth provider-specific flow on PTY until proven safe.

RPC-visible response design should use existing extension UI requests for user interaction and custom messages/details for structured, sanitized results. It must not expose API keys, full sensitive context-file contents, or arbitrary extension internals. Every bridge operation needs a version/capability check because the user may upgrade Pi independently.

The bridge cannot make arbitrary built-in TUI commands execute through `prompt`; it registers a Noujiro-specific equivalent. This distinction must remain visible in product status and diagnostics.

## Phased scope

### Phase 0 — Capability and ownership foundation

- Detect the installed `pi`, verify version 0.80.6 (or a declared supported range), inherit the user's Pi environment, and launch with selected `cwd`.
- Implement strict LF-delimited RPC framing, response correlation, stderr separation, process states, graceful stop, and one-owner-per-session enforcement.
- Surface trust mode and never silently pass `--approve`.
- Add a read-only session/project index only after defining malformed-file and concurrent-owner behavior.

**Done means:** no unsupported TUI command is presented as RPC; no duplicate live writer is started.

### Phase 1 — Direct RPC workspace

- Prompt/images, streaming transcript, thinking, tool calls/results, bash, abort, retry, queue modes, model selection, compaction, state, messages, stats, naming, export HTML, entries/tree inspection, fork, clone, and session switching.
- Implement `get_entries` cursor reconciliation and `agent_settled` handling.
- Implement RPC extension dialogs, notifications, status, widgets, title, and editor prefill.

**Done means:** the native chat/tool/session workspace is robust without relying on TUI output.

### Phase 2 — Native editor and project/session manager

- Native composer, image/drop input, file picker/reference UX, clipboard, project list, current/all-project session browsing, open known session path, continue recent, read-only history, and safe delete.
- Render Pi's documented message/entry shapes, including compacted history, branch summaries, labels, tool calls/results, images, and usage.
- Keep exact Pi editor shortcuts/external editor available through PTY rather than claiming identical key semantics.

### Phase 3 — Bridge parity seam

- Ship the minimal bridge for tree navigation, reload, settings, scoped models, tools, sanitized resource inventory, and persistent trust.
- Add capability negotiation and explicit “bridge unavailable/version mismatch” states.
- Reconcile state/tree/entries after every session or reload operation.

**Tree acceptance test:** GUI selects a target returned by `get_tree`; bridge calls `navigateTree`; Pi emits the documented tree/session events; GUI sees the new `leafId`, branch summary/editor text as applicable, and can continue from the new branch. A GUI that only highlights a node is not `/tree` parity.

### Phase 4 — Resource and package lifecycle

- Invoke installed CLI for `install`, `remove`, `uninstall`, `list`, and update variants; show trust scope, progress, output, and failures.
- Serialize package operations with the active Pi owner; stop before self-update.
- Use bridge for live resource enable/disable and reload; offer PTY for exact `pi config`.
- Add resource provenance: user/project/package/temporary, source, path, and enabled state. Do not expose secrets or execute package code in the GUI itself.

### Phase 5 — Exact interactive fallback and parity audit

- “Open in external terminal” for OAuth login, exact `/share`, `/import`, `/config`, arbitrary TUI extension components, and any command whose native equivalent is not yet tested.
- Add `/hotkeys`, changelog, JSONL branch export, and other native equivalents only with format/version tests.
- Test independently upgraded installed Pi versions and fail closed when protocol capabilities are missing.

### Phase 6 — Upstream requests (only if product requires native parity)

Request upstream protocol additions rather than inventing private file mutations:

- RPC `navigate_tree` with the same options/results as `AgentSession.navigateTree`.
- RPC session listing/delete/import and a documented session ownership/lock or attach protocol.
- RPC auth/login/logout capability with provider-safe callbacks.
- RPC settings/package/resource inventory and mutation commands, including `pi config` semantics.
- A serialized extension UI/component protocol for arbitrary TUI custom components, custom editors, footers, headers, and themes.

Until such protocol exists, these are `UPSTREAM` for native RPC parity even when PTY can provide a full terminal fallback.

## Unresolved product decisions

1. Is native Noujiro parity required for `/login` OAuth, `/share`, and `/import`, or is the external-terminal fallback acceptable?
2. Must the first release show all projects/sessions, or are “continue recent” and “open a known session path” sufficient?
3. Should a second process be refused outright, offered read-only history, or allowed only after an upstream/session-lock design?
4. Is persistent trust management in Noujiro required, or is an explicit per-run `--approve` choice enough?
5. Which Pi version range may be installed by the user before Noujiro marks a capability unsupported?
6. Should `pi update --self` be exposed at all, given that Noujiro is controlling the active executable?
7. Are package/resource changes allowed while a project Pi process is live, or must Noujiro always stop/restart first?
8. Should Noujiro manage Pi's theme/keybindings as Pi configuration only, or should its native GUI settings intentionally diverge from Pi TUI presentation?
9. Is a small bridge extension installed globally acceptable, and how is its trust/version/update lifecycle shown to the user?
10. What is the privacy policy for `/share`, exported HTML/JSONL, extension-provided widgets, and session indexing across projects?
11. What should happen when an installed extension calls RPC-degraded `ctx.ui.custom()` or never answers an extension dialog?
12. Is desktop-only support the product boundary? Windows requires a usable Bash installation for Pi tools. 

## Source map

All local citations below are from the installed official package at `/Users/wayanary/.nvm/versions/node/v24.18.0/lib/node_modules/@earendil-works/pi-coding-agent`, whose `package.json` reports version `0.80.6` and repository `https://github.com/earendil-works/pi.git`.

| ID | Exact installed source | Official repository source |
|---|---|---|
| **A1** | `package.json` | [official Pi repository](https://github.com/earendil-works/pi) |
| **A2** | `dist/core/auth-storage.d.ts`; `docs/providers.md` “Auth File” / “Key Resolution”; `docs/custom-provider.md` “OAuthCredentials” | [`packages/coding-agent/src/core/auth-storage.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/auth-storage.ts) |
| **AS1** | `dist/core/extensions/types.d.ts`, `ExtensionCommandContext.navigateTree`; `dist/core/agent-session.d.ts`, `AgentSession.navigateTree` | [`packages/coding-agent/src/core/extensions/types.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/extensions/types.ts) · [`packages/coding-agent/src/core/agent-session.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/agent-session.ts) |
| **AS2** | `dist/core/agent-session.d.ts`, `getSessionStats`, `exportToHtml`, `exportToJsonl` | [`packages/coding-agent/src/core/agent-session.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/agent-session.ts) |
| **AS3** | `dist/core/extensions/types.d.ts`, `getAllTools`, `getActiveTools`, `setActiveTools` | [`packages/coding-agent/src/core/extensions/types.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/extensions/types.ts) |
| **AS4** | `dist/core/session-manager.js`, `_persist`/append-only implementation; `dist/core/session-manager.d.ts` session API | [`packages/coding-agent/src/core/session-manager.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/session-manager.ts) |
| **C1** | `docs/compaction.md`; `docs/extensions.md` “session_before_tree” / “session_tree” | [`packages/coding-agent/src/core/compaction/branch-summarization.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/compaction/branch-summarization.ts) |
| **E1** | `docs/extensions.md` “ExtensionCommandContext”, “ctx.navigateTree”, “ctx.reload”, “Mode Behavior”, and session event lifecycle | [`packages/coding-agent/src/core/extensions/types.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/extensions/types.ts) |
| **E2** | `dist/core/extensions/types.d.ts`, `ExtensionCommandContext`, `ExtensionAPI`, `ExtensionUIContext` | [`packages/coding-agent/src/core/extensions/types.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/extensions/types.ts) |
| **K1** | `docs/keybindings.md` | [`packages/coding-agent/src/core/keybindings.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/keybindings.ts) |
| **M1** | `docs/models.md`; `dist/core/model-registry.d.ts` | [`packages/coding-agent/src/core/model-registry.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/model-registry.ts) |
| **P1** | `docs/packages.md`; `docs/usage.md` “Package Commands” / CLI reference | [`packages/coding-agent/src/package-manager-cli.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/package-manager-cli.ts) |
| **P2** | `docs/providers.md` “Subscriptions”; `docs/quickstart.md` “Authenticate” | [`packages/coding-agent/src/modes/interactive/interactive-mode.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/modes/interactive/interactive-mode.ts) |
| **P3** | `dist/core/auth-storage.js` file-locking implementation; `dist/core/settings-manager.js` file-locking implementation | [`packages/coding-agent/src/core/auth-storage.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/auth-storage.ts) · [`packages/coding-agent/src/core/settings-manager.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/settings-manager.ts) |
| **PC1** | `dist/package-manager-cli.d.ts`; `dist/core/package-manager.d.ts` | [`packages/coding-agent/src/package-manager-cli.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/package-manager-cli.ts) · [`packages/coding-agent/src/core/package-manager.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/package-manager.ts) |
| **PM1** | `dist/core/package-manager.d.ts`, `PackageManager`, `ResolvedResource`, `ConfiguredPackage`; `docs/packages.md` “Enable and Disable Resources” | [`packages/coding-agent/src/core/package-manager.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/package-manager.ts) |
| **R1** | `docs/rpc.md`; `dist/modes/rpc/rpc-types.d.ts` | [`packages/coding-agent/src/modes/rpc/rpc-mode.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/modes/rpc/rpc-mode.ts) · [`packages/coding-agent/src/modes/rpc/rpc-types.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/modes/rpc/rpc-types.ts) |
| **RL1** | `dist/core/resource-loader.d.ts`; `docs/extensions.md` “resources_discover”; `docs/skills.md`; `docs/prompt-templates.md`; `docs/themes.md` | [`packages/coding-agent/src/core/resource-loader.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/resource-loader.ts) |
| **S1** | `docs/sessions.md` | [`packages/coding-agent/src/core/session-manager.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/session-manager.ts) |
| **S2** | `docs/session-format.md`; `dist/core/session-manager.d.ts` and `.js` | [`packages/coding-agent/src/core/session-manager.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/session-manager.ts) |
| **S3** | `docs/usage.md` “CLI Reference”; `docs/settings.md` | [`packages/coding-agent/src/cli/args.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/cli/args.ts) |
| **SD1** | `docs/sdk.md` “Session Management”; `dist/core/session-manager.d.ts`, `SessionManager.list/listAll` | [`packages/coding-agent/src/core/session-manager.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/session-manager.ts) |
| **SEC1** | `docs/security.md`; `docs/settings.md` “Project Trust” | [`packages/coding-agent/src/core/trust-manager.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/trust-manager.ts) |
| **SK1** | `docs/skills.md` | [`packages/coding-agent/src/core/skills.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/skills.ts) |
| **SM1** | `docs/settings.md`; `dist/core/settings-manager.d.ts` | [`packages/coding-agent/src/core/settings-manager.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/settings-manager.ts) |
| **T1** | `docs/tui.md`; `docs/rpc.md` “Extension UI Protocol” | [`packages/tui`](https://github.com/earendil-works/pi/tree/main/packages/tui) |
| **TH1** | `docs/themes.md`; `docs/rpc.md` “Extension UI Protocol” degraded theme methods | [`packages/coding-agent/src/modes/interactive/theme/theme.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/modes/interactive/theme/theme.ts) |
| **U1** | `docs/usage.md`; `README.md` interactive command/CLI tables | [`packages/coding-agent/src/modes/interactive/interactive-mode.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/modes/interactive/interactive-mode.ts) |
| **W1** | `docs/windows.md` | [`packages/coding-agent/docs/windows.md`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/windows.md) |
| **PT1** | `docs/prompt-templates.md` | [`packages/coding-agent/src/core/prompt-templates.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/prompt-templates.ts) |
| **TM1** | `dist/core/trust-manager.d.ts`, `ProjectTrustStore`; `dist/index.d.ts` exports | [`packages/coding-agent/src/core/trust-manager.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/trust-manager.ts) |
| **A1** | `package.json`, installed package metadata | [official Pi repository](https://github.com/earendil-works/pi) |

## Explicit non-claims

- `get_tree` is not `/tree` navigation.
- Sending `/settings`, `/tree`, `/share`, `/reload`, or another built-in TUI command through RPC `prompt` is not command execution.
- Opening a session file in a new process is not attaching to the old Pi process.
- Reading documented session JSONL is not permission to write or repair live session files.
- Running `pi install/remove/update/config` is not an RPC capability; it is an installed-CLI or TUI operation.
- A bridge extension can add Noujiro-specific commands, but it does not make arbitrary TUI extension components serializable.
- A native equivalent is not complete parity until its trust, error, version, ownership, and restart behavior are explicit.
