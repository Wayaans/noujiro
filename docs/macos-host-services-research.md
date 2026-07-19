# macOS host-services research

**Issue:** [#10 Establish native macOS host-service constraints](https://github.com/Wayaans/noujiro/issues/10)  
**Scope:** planning research only; macOS desktop, local host services, and the user's installed Pi. Cross-platform and remote designs are intentionally excluded.

## Decision summary

Use a **Rust-owned supervisor** for one selected installed `pi --mode rpc` child per Noujiro-owned session. Keep its stdin/stdout/stderr and lifecycle handles in Rust. React receives typed commands and a resubscribable stream; it never receives a process handle, arbitrary shell command, or raw session-file writer.

Use a separate Rust-owned PTY service for integrated terminal tabs or an explicit interactive-Pi handoff. PTYs are not the native agent transport. Close the main window by hiding it; keep supervisors and PTYs alive. Treat `Cmd+Q`, an explicit tray Quit action, and other application-exit requests as the only quit path, with the product's stop-everything confirmation before final exit.

The Tauri notification plugin proves macOS notification delivery and permission handling, but its documented interactive Actions API is mobile-only. Notification click-to-session routing therefore needs a small macOS UserNotifications delegate/plugin proof-of-concept; it must not be inferred from `sendNotification` alone.

## 1. Installed Pi JSONL child

Pi's current RPC contract is the right boundary: JSON commands arrive on stdin, responses and asynchronous agent events leave on stdout, records are LF-delimited JSONL, request IDs correlate responses, and events do not carry request IDs. `get_entries({ since })` uses stable entry IDs as a recovery cursor, while `agent_settled` means no retry, compaction retry, or queued continuation remains. [Pi RPC documentation](https://github.com/earendil-works/pi/blob/3da591ab74ab9ab407e72ed882600b2c851fae21/packages/coding-agent/docs/rpc.md#protocol-overview) · [RPC implementation](https://github.com/earendil-works/pi/blob/3da591ab74ab9ab407e72ed882600b2c851fae21/packages/coding-agent/src/modes/rpc/rpc-mode.ts#L50-L67) · [RPC types](https://github.com/earendil-works/pi/blob/3da591ab74ab9ab407e72ed882600b2c851fae21/packages/coding-agent/src/modes/rpc/rpc-types.ts#L1-L18)

**Minimal proven shape:**

- Resolve and save an explicit executable path; otherwise discover it from the GUI process PATH, then use `/bin/zsh -lic 'command -v pi'`, then ask the user to select it.
- Probe the selected absolute path with `--version`; display path and version and do not silently switch installations.
- Spawn with structured argv, selected project `cwd`, inherited user environment, and separate stdout/stderr pipes. Never concatenate a shell command to launch Pi.
- Read stdout incrementally, split only on LF, parse complete JSON objects, correlate responses, and preserve stderr as diagnostics rather than protocol data.
- Keep one Rust owner per session path. On reconnect, query state and replay from the durable Pi entry cursor; never replay an uncertain prompt automatically.

Tokio's current `Command` API supports piped stdio, `current_dir`, inherited environment by default, and Unix `process_group(0)`. Its `Child` documentation warns that dropping a child normally does not stop it and that exited Unix children must be reaped. [Tokio `Command`](https://docs.rs/tokio/latest/tokio/process/struct.Command.html) · [Tokio `Child` caveats](https://docs.rs/tokio/latest/tokio/process/struct.Child.html#caveats)

A Tauri shell plugin is not needed for this boundary. Its default permissions include broad execute/spawn/kill/stdin-write capabilities, whereas a typed Rust application command can expose only `pi_start`, `pi_send`, `pi_abort`, `pi_snapshot`, `pi_subscribe`, and `pi_quit`-style operations. [Tauri shell permissions](https://v2.tauri.app/plugin/shell/#permissions) · [Tauri async commands and channels](https://v2.tauri.app/develop/calling-rust/#channels)

## 2. Long-lived PTYs and process groups

Use `portable-pty` only for the integrated terminal or interactive Pi. Its current Rust API supplies `PtySystem::openpty`, a master reader/writer, `MasterPty::resize`, `MasterPty::process_group_leader`, and child `try_wait`/`wait`/`ChildKiller` handles. The Rust owner must retain those handles while the window is hidden or the webview is reloaded. [portable-pty `PtySystem`](https://docs.rs/portable-pty/latest/portable_pty/trait.PtySystem.html) · [portable-pty `MasterPty`](https://docs.rs/portable-pty/latest/portable_pty/trait.MasterPty.html) · [portable-pty `Child`](https://docs.rs/portable-pty/latest/portable_pty/trait.Child.html) · [portable-pty `ChildKiller`](https://docs.rs/portable-pty/latest/portable_pty/trait.ChildKiller.html)

For every Pi child and PTY child, establish a dedicated Unix process group at spawn (`tokio::process::Command::process_group(0)` for pipe-based children; verify the PTY backend's group leader for PTYs). On graceful quit, abort/close stdin, wait briefly, reap, then signal the owned process group and escalate only if needed. `nix::killpg` is the direct group-signal primitive; `portable-pty`'s child killer alone is not proof that descendants are terminated. [Tokio `process_group`](https://docs.rs/tokio/latest/tokio/process/struct.Command.html#method.process_group) · [`nix::killpg`](https://docs.rs/nix/latest/nix/sys/signal/fn.killpg.html) · [`nix::setsid`](https://docs.rs/nix/latest/nix/unistd/fn.setsid.html) · [portable-pty Unix group handling](https://github.com/wezterm/wezterm/blob/76b606ec597a3c0263fa60321548637451c0a547/pty/src/unix.rs#L190-L220)

This gives Noujiro ownership of the process trees it starts; it does not justify finding and killing arbitrary external Pi or shell processes.

## 3. Webview reload and resubscription

Tauri documents that frontend event listeners are unregistered on page reload, and that callers should use the returned `unlisten` function when a component leaves scope. A Tauri `Channel` is also a callback-backed IPC object tied to the invoking webview; the current Rust source drops its callback when the channel is dropped. Therefore neither a channel nor a frontend listener is a durable host subscription. [Tauri event listeners](https://v2.tauri.app/develop/calling-frontend/#listening-to-events) · [Tauri channels](https://v2.tauri.app/develop/calling-frontend/#channels) · [Tauri `Channel` source](https://github.com/tauri-apps/tauri/blob/3f62c70d6b9a9eeeb7c302b010c858405a1bb761/crates/tauri/src/ipc/channel.rs#L48-L85)

**Proven pattern:** Rust owns the event hub, current session state, and a bounded/recoverable event history. On each React mount or reload, invoke a typed `subscribe` command that returns a snapshot plus the last durable cursor and registers a new Tauri `Channel<PiEvent>`. The frontend reduces the snapshot, requests replay from its cursor, then consumes live events. Dropping the webview subscriber must not stop Pi or its PTY. Tauri recommends channels for streamed data; low-rate menu/lifecycle events may use Tauri events, but they still require snapshot/reconciliation after resubscription. [Tauri channel recommendation](https://v2.tauri.app/develop/calling-rust/#channels)

## 4. Close versus quit

Tauri distinguishes a window `CloseRequested` event from application `ExitRequested`. `CloseRequestApi::prevent_close()` prevents only the window close; `ExitRequestApi::prevent_exit()` prevents application exit. Tauri also exposes `Window::hide()` and an explicit `AppHandle::exit()` path. [Tauri `WindowEvent`](https://docs.rs/tauri/latest/tauri/enum.WindowEvent.html) · [`CloseRequestApi`](https://docs.rs/tauri/latest/tauri/struct.CloseRequestApi.html) · [`ExitRequestApi`](https://docs.rs/tauri/latest/tauri/struct.ExitRequestApi.html) · [Tauri application source](https://github.com/tauri-apps/tauri/blob/3f62c70d6b9a9eeeb7c302b010c858405a1bb761/crates/tauri/src/app.rs#L79-L105)

Implement the macOS product behavior as follows:

- Main-window close: prevent the close, hide the window, and retain Pi/PTY owners.
- Dock/tray reopen: show and focus the main window; Tauri exposes macOS `RunEvent::Reopen` with whether any window was visible. [Tauri `RunEvent`](https://docs.rs/tauri/latest/tauri/enum.RunEvent.html) · [Apple `NSApplicationDelegate`](https://developer.apple.com/documentation/appkit/nsapplicationdelegate)
- `Cmd+Q` or an accepted Quit action: intercept the exit request, prompt when work is active, gracefully stop owned groups, then call the final exit path. Do not call `AppHandle::exit()` before confirmation: Tauri documents that `prevent_exit` is ignored for programmatic exit.
- Do not use window close as a process shutdown signal.

Apple's application delegate model separately distinguishes window closing from application termination; the Tauri events above are the supported host-level mapping for this behavior. [Apple `applicationShouldTerminate(_:)`](https://developer.apple.com/documentation/appkit/nsapplicationdelegate/applicationshouldterminate%28_%3A%29) · [Apple `windowShouldClose(_:)`](https://developer.apple.com/documentation/appkit/nswindowdelegate/windowshouldclose%28_%3A%29)

## 5. Menu bar

Use Tauri's desktop `tray-icon` feature and `TrayIconBuilder` for the macOS status-item menu. The documented API supports tray menu events, tray clicks, and showing/focusing a Tauri window; the menu handler may update running/completed/failed counts and route actions to Rust-owned state. [Tauri system tray](https://v2.tauri.app/learn/system-tray/) · [Tauri current tray source](https://github.com/tauri-apps/tauri/tree/3f62c70d6b9a9eeeb7c302b010c858405a1bb761/crates/tauri/src/tray)

Keep the tray/menu item as a host control, not a second process supervisor. Its Quit action must enter the same confirmation and shutdown state machine as `Cmd+Q`; its Reopen action must only reveal/focus the existing window. Apple's status-item primitive confirms that this is a system status-bar item, not a second application window. [Apple `NSStatusItem`](https://developer.apple.com/documentation/appkit/nsstatusitem)

## 6. Notifications

The current Tauri notification plugin supports macOS. Its documented setup requires plugin registration, `notification:default` in the capability, and an explicit `isPermissionGranted`/`requestPermission` check before `sendNotification`. [Tauri notification guide](https://v2.tauri.app/plugin/notification/) · [official plugin README](https://github.com/tauri-apps/plugins-workspace/blob/v2/plugins/notification/README.md#usage) · [Apple User Notifications](https://developer.apple.com/documentation/usernotifications)

Use notifications only for project/session name plus status (complete, failed, or needs input). Keep the routing token and pending-session state in Rust; do not put prompts, responses, tool arguments, or diffs in the notification.

**Constraint:** the plugin README documents interactive notification Actions as mobile-only and does not document a macOS click-response callback. `sendNotification` therefore proves delivery, not “click opens this session.” The minimal options are:

1. **Preferred, to prove before implementation:** add a narrow macOS native notification delegate/plugin around `UNUserNotificationCenter` and translate the notification response into a Rust session token, then show/focus the window and select that session.
2. **Fallback:** send status-only notifications and have a normal app reopen show the pending-completions view, without claiming direct notification-to-session routing.

The first option is a macOS-native proof-of-concept requirement, not a reason to expose notification internals or arbitrary callbacks to React. [Apple `UNUserNotificationCenter` authorization](https://developer.apple.com/documentation/usernotifications/unusernotificationcenter/requestauthorization%28options%3Acompletionhandler%3A%29)

## 7. GUI PATH and environment discovery

A GUI-launched process has only the environment it was launched with. Rust/Tokio `Command` inherits the current environment and working directory by default and searches PATH only for a non-absolute program name. Launching the selected absolute path is therefore more diagnosable than relying on a GUI PATH lookup at run time. [Tokio `Command::new`](https://docs.rs/tokio/latest/tokio/process/struct.Command.html#method.new) · [Rust Unix `CommandExt`](https://doc.rust-lang.org/std/os/unix/process/trait.CommandExt.html) · [Apple `ProcessInfo.environment`](https://developer.apple.com/documentation/foundation/processinfo/environment)

Use this bounded macOS sequence:

1. Previously saved explicit path.
2. The current process PATH, using a non-shell executable lookup.
3. `/bin/zsh -lic 'command -v pi'` as a login-shell diagnostic/fallback. Capture only the resolved path; do not launch Pi through that shell.
4. A user-selected executable path.

A zsh login shell reads its login startup files, so this fallback may execute user configuration, be slow, or produce diagnostics; it must be visible and cancellable rather than silently trusted. [zsh invocation and login shells](https://zsh.sourceforge.io/Doc/Release/Invocation.html)

After selection, run `<pi-path> --version`, save the canonical path/version, and retain the GUI environment plus the user's Pi-related environment variables. If a Node/npm shim cannot find its interpreter under that environment, report the exact path and missing executable and ask the user to choose a usable Pi installation; do not silently graft an unrelated PATH or bundled Pi.

## 8. Narrow Tauri capabilities

Tauri capabilities define which permissions a window/webview may use; runtime authority checks the origin, capability, and scopes before invoking a command. Scopes are granular and application commands must enforce their own scope semantics. Capabilities are an IPC ACL, not a macOS sandbox for Rust-owned processes. [Tauri capabilities](https://v2.tauri.app/security/capabilities/) · [Tauri runtime authority](https://v2.tauri.app/security/runtime-authority/) · [Tauri command scopes](https://v2.tauri.app/security/scope/)

Minimal planned capability surface for the main window:

- Keep `core:default` and only the already-needed opener permission.
- Add `notification:default` only if the notification plugin is adopted, after adding its explicit permission and permission prompt flow.
- Do **not** add `shell:allow-execute`, `shell:allow-spawn`, `shell:allow-kill`, or `shell:allow-stdin-write`; the Rust supervisor owns fixed Pi/PTY operations instead.
- Do not add broad filesystem access for the process supervisor. Validate project/session roots and all paths inside typed Rust commands.
- Expose typed, session-scoped commands only; reject arbitrary executable paths, arbitrary argv, arbitrary cwd, and raw child stdin/stdout from React.

## Implementation boundary after this research

This issue establishes constraints only. Later implementation work should first prove: one installed Pi RPC child with strict JSONL and group cleanup; one long-lived macOS PTY with resize/reload/quit behavior; renderer resubscription with snapshot-plus-cursor recovery; close versus quit; tray counts and reopen; notification permission/delivery; PATH fallback diagnostics; and the narrow capability file. It must not modify issue 6, add cross-platform behavior, or create a remote transport.

## Sources inspected

- [Issue 10](https://github.com/Wayaans/noujiro/issues/10), [`docs/PRODUCT.md`](./PRODUCT.md), [`docs/pi-gui-integration-research.md`](./pi-gui-integration-research.md), [`docs/public-pi-gui-research.md`](./public-pi-gui-research.md)
- [Pi source at inspected current commit](https://github.com/earendil-works/pi/tree/3da591ab74ab9ab407e72ed882600b2c851fae21)
- [Tauri source at inspected current commit](https://github.com/tauri-apps/tauri/tree/3f62c70d6b9a9eeeb7c302b010c858405a1bb761)
- [portable-pty source at inspected current commit](https://github.com/wezterm/wezterm/tree/76b606ec597a3c0263fa60321548637451c0a547/pty)
- [nix source at inspected current commit](https://github.com/nix-rust/nix/tree/fb799660ccde39c22aed6f653b70e35b35bdcfe8)
- [Apple AppKit](https://developer.apple.com/documentation/appkit), [Apple UserNotifications](https://developer.apple.com/documentation/usernotifications), [zsh manual](https://zsh.sourceforge.io/Doc/Release/Invocation.html)
