# Noujiro product decisions

**Status:** Product clarification and consistency review complete; awaiting explicit user approval. Do not begin implementation until the user confirms this phase is closed.

This document records approved product behavior. Research evidence and implementation constraints live in:

- `docs/pi-gui-integration-research.md`
- `docs/pi-feature-parity.md`
- `docs/public-pi-gui-research.md`
- `DESIGN.md`
- `docs/references/`

## Product definition

Noujiro is a macOS-native Tauri + React desktop client for the user's existing Pi installation. It is not a fork, replacement agent, or separate Pi runtime.

Noujiro targets broad Pi feature parity through a native interface, including projects, sessions, tree navigation, fork, clone, compaction, models, thinking, queues, tools, extensions, skills, prompts, themes, packages, settings, terminal access, file review, Git, and GitHub pull requests.

Terminal-only Pi capabilities do not need native duplicates. They remain available through Noujiro's integrated terminal.

## Runtime and Pi ownership

- Launch the user's installed Pi executable in RPC mode for native sessions.
- Reuse the user's Pi configuration, credentials, models, sessions, extensions, skills, prompts, themes, packages, and project context.
- Each live session has exactly one owning Pi process.
- Multiple sessions may run concurrently in the background, each with its own Pi process.
- Selecting a sidebar session changes the visible session without stopping other running sessions.
- Noujiro must not attach a second Pi writer to a live session file.
- Single-writer protection against external Pi processes is best-effort because Pi exposes no cross-process ownership lock; Noujiro guarantees ownership only for processes it starts.
- Selecting a session loads history without immediately starting a Pi process; start RPC lazily when the user sends a message or explicitly resumes.
- For an existing session not already owned by Noujiro, offer **Open read-only**, **Fork session**, **Take ownership**, or **Cancel** before mutation.
- **Take ownership** is a user assertion that external Pi is closed; Noujiro does not search for or kill arbitrary Pi processes.
- If a session file changes unexpectedly while Noujiro owns it, pause mutations and offer read-only mode or a fork.

## Noujiro bridge extension

Noujiro ships one versioned extension named `noujiro-bridge` inside the app bundle and loads it only in Noujiro-owned processes:

```text
pi -e <noujiro-app-resource>/noujiro-bridge.ts --mode rpc
```

- Do not install it into user or project Pi configuration.
- Prefix its commands with `noujiro-`.
- Use it only for documented Pi operations missing from RPC, such as tree navigation, reload, settings/resource inventory, runtime tool controls, and trust operations.
- Prefer direct Pi RPC whenever it can express the operation and result.
- Where RPC cannot return required structured bridge data, allow a private versioned JSONL Unix-domain socket between Rust and `noujiro-bridge`.
- Create the socket in a user-private runtime directory with owner-only permissions and a random per-process authentication token passed only to the owned Pi process.
- Never expose the socket to React, write bridge transport data into Pi sessions, or use private Pi internals; fail closed when the socket or bridge is incompatible.
- Keep one extension until a concrete technical responsibility warrants splitting it. Any additional Noujiro extension must use the `noujiro-<name>` prefix.

## Pi discovery and compatibility

Discover Pi in this order:

1. Previously saved explicit path.
2. Noujiro's process `PATH`.
3. The user's login shell via `/bin/zsh -lic 'command -v pi'`.
4. Manual executable selection.

- Canonicalize the selected path, run `pi --version`, save it in Noujiro settings, and display path/version in Settings.
- Never silently switch installations after selection. If the path disappears, ask the user to locate Pi again.
- Treat installed Pi `0.80.6` as the initial tested baseline.
- Negotiate RPC and `noujiro-bridge` capabilities rather than relying only on version numbers.
- Disable only features whose required capability is missing and warn clearly for untested versions.
- Allow newer Pi versions when required capability checks pass.
- Never fall back to a bundled Pi or SDK; retain terminal access when native integration is incompatible.
- Provide an **Update** control that runs the selected executable as `<pi-path> update --self` in a backend process with indeterminate progress and streamed status.
- Stop all Noujiro-owned RPC and interactive Pi processes before self-update. If work is active, offer **Update after tasks finish**, **Abort tasks and update**, or **Cancel**; never abort implicitly.
- After success, re-read path/version, rerun capability negotiation, refresh compatibility, and restart RPC lazily without replaying prompts.
- On update failure, show the error and offer **Retry in terminal**.

## Settings and resource management

Use one management surface with tabs:

```text
Extensions | Skills | Prompts | Themes | Packages
```

- Distinguish global and project scopes.
- Use Pi managers through `noujiro-bridge`; do not edit installed package files directly.
- Run package install, remove, and update through the installed Pi CLI.
- Apply direct RPC settings immediately where supported.
- Label other changes as **Apply and reload** or **Restart required**.
- Global resource changes reload all affected settled Noujiro sessions; project changes reload only affected settled project sessions.
- If a session is running, support **Apply after task completes** instead of interrupting it.
- Pi themes affect terminal Pi only and never override Noujiro's strict native design.
- Provide an advanced **Open settings file** action, but no raw JSON editor inside Noujiro.

## Extension UI compatibility

- Support only extension interfaces documented as fully RPC-compatible: select, confirm, input, multiline editor, notifications, status, string widgets, title changes, and composer prefill.
- Do not emulate or force support for `ctx.ui.custom()`, custom TUI editors, headers, footers, terminal components, or other RPC-degraded interfaces.
- Do not claim compatibility for unsupported or unknown TUI-only behavior.
- Show extension errors clearly rather than silently ignoring them.

## Project trust

- `noujiro-bridge` participates in Pi's documented `project_trust` event.
- When trust is unresolved, show Pi's available native trust choices, including one-run, persistent project, offered parent-folder, and saved untrusted decisions.
- Never silently pass `--approve` or persist a trust choice without explicit user selection.
- Explain that project trust controls project resources and extensions but is not a sandbox.
- Restart or reload Pi after changing an already resolved trust decision.

## Projects and sessions- Users add projects manually by selecting folders.
- Noujiro stores project bookmarks in its own app data.
- For each added project, discover existing Pi sessions whose canonical `cwd` matches the project or a managed worktree.
- Derive session display information from Pi session files; do not create a second transcript database.
- Global search covers sessions belonging to added projects only.
- Removing a project bookmark never deletes its folder, sessions, or worktrees.
- Missing or moved project folders remain visible as unavailable until relocated or removed.
- Refresh the catalog when external Pi activity changes session files.
- Archive is Noujiro-only metadata that hides a session without modifying its Pi JSONL file; archived sessions can be restored and are searched only when the Archived filter is enabled.
- Delete is separate, confirmed, and allowed only after stopping a running session; move the session file to macOS Trash rather than deleting permanently.
- Deleting a session does not remove its worktree or branch, which use a separate reviewed cleanup flow.

## Session concurrency and worktrees

- New sessions default to **Local**, using the project's existing working directory.
- **Worktree** is an explicit optional mode and must be fully functional.
- Allow only one running Local session per project by default to prevent simultaneous edits in one working tree.
- Additional concurrent sessions can use isolated Git worktrees.
- Group worktree sessions beneath their source project.
- Never delete a dirty worktree automatically.
- Worktree removal requires a clean-state check and explicit confirmation.
- Store Noujiro-created worktrees under `~/Library/Application Support/Noujiro/worktrees/<project-id>/<session-slug>-<short-id>`.
- Name branches `noujiro/<session-slug>-<short-id>` and start from the Local project's current `HEAD`.
- Create worktree and session through a crash-recoverable compensating workflow, not an atomic transaction. Record the pending operation, create artifacts in order, and on failure remove only newly created clean artifacts. If cleanup fails or any artifact is dirty, retain it as an orphan for manual review.
- Keep worktrees across app restarts, session completion, and session archive.
- Remove worktrees without `--force`; delete only `noujiro/*` branches and only through safe `git branch -d`.
- Do not automatically prune orphaned worktrees; show them for manual review.

## Integrated terminal

- Terminal tabs are scoped to a Local project root or a worktree root.
- Sessions sharing a root may use the same terminal tabs.
- New tabs start the user's login shell in that root.
- Terminals remain alive across sidebar session changes and webview reloads because the backend owns their PTYs.
- Quitting Noujiro terminates terminal processes cleanly.
- The terminal panel opens at the bottom by default and is resizable.

### Interactive Pi handoff

RPC Pi and interactive Pi must never write the same session concurrently.

For **Open current session in Pi terminal**:

1. Wait for the RPC agent to settle.
2. Stop the RPC owner.
3. Launch interactive Pi for that session in a dedicated terminal tab.
4. Keep the native timeline read-only and refresh it from persisted session entries.
5. When interactive Pi exits, restart RPC and reconcile state, entries, and tree.

## macOS notifications

- Notify when a background session completes, fails, or needs extension input.
- Do not notify for the focused session by default.
- Notification text contains only project/session name and status.
- Clicking a notification opens the relevant session.
- Provide global and per-project notification settings.
- Never include prompts, responses, tool arguments, or diff content.

## macOS app lifecycle
- Closing the main window keeps Noujiro, running agents, and terminal processes alive in the background.
- Provide a menu-bar item showing running, completed, and failed session counts, with actions to reopen or quit.
- `Cmd+Q` explicitly quits the application.
- If agents or terminals are active, quitting offers **Cancel** or **Quit and stop everything**.
- **Quit and stop everything** gracefully aborts agents, waits briefly, then terminates remaining Pi and PTY processes.
- Session files remain persisted normally.
- Relaunching Noujiro does not automatically restart previously running agents because command completion may be uncertain.

## File review and Git

Review, diff, Git, GitHub pull-request, and terminal workflows are fully functional host features, separate from the Pi RPC transport.

- Use the user's installed `git` CLI.
- Use the user's installed `gh` CLI for GitHub pull requests.
- Reuse existing Git and GitHub authentication.
- Never store GitHub tokens in Noujiro.
- If `gh` is missing or unauthenticated, provide setup guidance and let the user resolve it in the integrated terminal.
- Expose typed Git operations from the backend; do not expose arbitrary shell execution to React.

### Approved Git actions

- View inline and split diffs by file.
- Stage and unstage individual files.
- Stage and unstage all files.
- Revert an individual unstaged file after confirmation.
- Revert all unstaged changes after stronger confirmation.
- Commit staged changes, with an option to include unstaged changes.
- Push normally.
- Create draft or normal GitHub pull requests and open them in the browser.
- Do not add hunk-level staging/reverting initially.
- Do not expose force-push in the GUI.

### Git serialization and failures

- Read-only Git status and diff may refresh while Pi runs.
- Disable stage, unstage, revert, commit, push, worktree removal, and PR creation until the session reaches `agent_settled`; offer **Abort Pi task** when immediate control is needed.
- Warn when a terminal operates in a workspace with an active agent.
- Refresh Git state immediately before every mutation.
- Respect Git hooks, commit signing, configuration, and credential helpers.
- Never bypass hooks with `--no-verify` or silently disable signing.
- If an operation requires interactive terminal input, stop and offer **Retry in terminal**.
- Show sanitized stdout/stderr and resulting Git state.
- Do not automatically roll back staging after a failed commit and never retry commit or push automatically.

### Pull-request selection

- Default PR head to the current branch and base to the remote default branch.
- Show editable remote, base, and head selectors.
- Use `gh` for authenticated repository/fork identity and validate that the head branch is pushed.
- Support draft and normal PRs, then show the resulting URL with **Open in browser**.
- Never auto-merge, force-push, or delete branches.

### Generated commit and PR text

- Provide Pi-powered generation for commit messages and pull-request title/body.
- Run the user's installed Pi as a separate ephemeral, no-session, no-tools process.
- Do not add generation prompts or results to the active coding session.
- Show generated text for editing before any Git action.
- Never automatically commit, push, or create a pull request after generation.
- Bound input for very large diffs.

## Privacy and diagnostics

- Noujiro has no telemetry by default.
- Index sessions only for manually added projects.
- Store project bookmarks, archive state, and UI preferences, but do not duplicate transcripts.
- Keep diagnostics local under Noujiro app data.
- Exclude prompts, responses, diffs, API keys, environment variables, and credential contents from normal logs.
- Diagnostic export is explicit, previewable, and redactable.
- Notifications show session name and status, not message content, by default.
- Before Pi-powered commit/PR generation, disclose that selected diff content is sent through the user's configured model provider.
- Noujiro never uploads sessions itself; terminal Pi features retain Pi's own behavior.

## Delivery boundary

Implement Noujiro in tested end-to-end phases without displaying fake future controls:

1. Pi process supervisor, RPC, session timeline, and composer.
2. Projects, session catalog, tree/fork/clone, and concurrency.
3. Worktrees and integrated terminal.
4. Review, diff, Git, commit, push, and pull requests.
5. Settings, extensions, skills, prompts, themes, and packages.
6. Menu-bar lifecycle, diagnostics, compatibility hardening, and strict visual regression.

Each phase must work end-to-end before the next begins. Noujiro reaches `1.0` only after all approved product behavior is complete.

## Platform

The initial product targets macOS only. Windows and Linux behavior is out of scope until explicitly added.

## Visual contract

`DESIGN.md` and every image under `docs/references/` are the strict visual authority.

The screenshots show another harness. Noujiro adopts their geometry, density, hierarchy, panes, and interaction styling while replacing Codex-specific concepts and settings with Pi concepts.

Examples:

- Global navigation is **New session**, **Search**, **Extensions**, project/session groups, and **Archived**; omit the reference's unsupported Scheduled feature.
- Sidebar projects contain Pi sessions.
- Plugins become Extensions.
- Resource management also covers skills, prompt templates, themes, and packages.
- Replace the reference account footer with a flexible Pi runtime footer showing actual Pi version/status and the Update control while preserving reference geometry.
- The runtime menu flexes around available Pi/provider/session state and contains executable compatibility, providers/authentication, models, active-session usage, Settings, Open Pi terminal, Changelog, Update Pi, and Quit Noujiro; do not invent account/plan/billing data.
- Settings expose Pi and Noujiro behavior rather than Codex-only options.
- Transcript rows render Pi messages, thinking, tools, queues, retries, compaction, and extension UI.

## Public implementation references

Adapt concepts, not code wholesale:

- From `minghinmatthewlam/pi-gui`: session catalog shape, one-owner supervision, worktree lifecycle, terminal ownership, extension UI state, and typed host/renderer boundaries.
- From `agegr/pi-web`: session indexing, reconnect reconciliation, path-safe file access, and package/resource inventory.
- From Pi Code Gui: installed-Pi discovery lessons only.

Do not adopt their embedded SDK runtime, Electron/HTTP boundaries, private Pi internals, or direct live-session-file mutation.

## Decisions still open

No known product decisions remain. Product and architecture consistency review completed with no blockers.
