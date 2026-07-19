# Minimum macOS version research for Issue #20

## Sources reviewed

- Project guidance: `AGENTS.md` (task constraints and no issue 6 edits), `docs/PRODUCT.md`
- Host and distribution research:
  - [Issue #10](https://github.com/Wayaans/noujiro/issues/10)
  - [macOS host-services research (issue #10)](https://github.com/Wayaans/noujiro/blob/research/macos-host-services/docs/macos-host-services-research.md)
  - [Issue #11](https://github.com/Wayaans/noujiro/issues/11)
  - [macOS distribution/updater research (issue #11)](https://github.com/Wayaans/noujiro/blob/research/macos-distribution-updater/docs/macos-distribution-updater-research.md)
- Official Tauri / dependency docs:
  - Tauri platform versions: [README (platform table)](https://github.com/tauri-apps/tauri/blob/dev/README.md#platforms) and macOS prerequisite context in [prerequisites](https://v2.tauri.app/start/prerequisites/)
  - WebView stack: [Tauri architecture page links to WRY/WKWebView](https://github.com/tauri-apps/tauri/blob/dev/README.md#features)
  - Updater release flow and permissions: [Tauri updater docs](https://v2.tauri.app/plugin/updater/) and release artifact guidance in [distribution docs](https://v2.tauri.app/distribute/sign/macos/)
  - Notifications: [Tauri notification plugin](https://v2.tauri.app/plugin/notification/)
  - Notification foundation: [Apple UserNotifications docs](https://developer.apple.com/documentation/usernotifications)
  - macOS universal binaries: [Apple universal binary guidance](https://developer.apple.com/documentation/apple-silicon/building-a-universal-macos-binary) and Tauri universal build guidance in [Tauri updater research note](https://github.com/Wayaans/noujiro/blob/research/macos-distribution-updater/docs/macos-distribution-updater-research.md)
  - Process ownership/cleanup primitives: [tokio::process::Command](https://docs.rs/tokio/latest/tokio/process/struct.Command.html), [tokio::process::Child](https://docs.rs/tokio/latest/tokio/process/struct.Child.html), [portable-pty](https://docs.rs/portable-pty/latest/portable_pty/index.html), [nix::killpg](https://docs.rs/nix/latest/nix/sys/signal/fn.killpg.html)
  - GitHub CLI packaging (external CLI baseline evidence): [gh install docs](https://github.com/cli/cli/blob/trunk/docs/install_macos.md)
- Apple signing/notarization: [Apple notarization guidance](https://developer.apple.com/documentation/security/notarizing_macos_software_before_distribution)

## Component constraints relevant to minimum OS

| Foundation | Constraint used for macOS minimum
|---|---|
| Tauri runtime + webview (WKWebView) | Tauri v2 project currently declares macOS 10.15+ as supported; macOS architecture build is still via WKWebView on macOS, so this is the baseline app/runtime floor.
| Universal Intel + Apple Silicon shipping | Requires building and shipping `universal-apple-darwin` with both `x86_64` and `arm64` slices. Apple’s universal binary guidance requires all executable code in the bundle to include required architectures.
| Updater | Tauri updater is an app-level feature layered on the same app target; no lower macOS floor than the app runtime was found, and release flow depends on stable releases + published `latest.json`.
| Notifications | Tauri notification plugin is supported on macOS with explicit permission path; no lower Tauri-macos floor than base runtime was identified beyond runtime support.
| Process groups + PTY | `tokio::process::Command::process_group` and `portable-pty` APIs are available on Unix/macOS; they do not introduce a stricter published minimum than macOS runtime support.
| External subprocesses (`git`, `gh`) | Both are host-installed executables with binary distribution for `amd64` and `arm64` (evidence in `gh` install docs); they add no published standalone macOS floor stronger than Tauri’s baseline in this repo context.
| Code signing / notarization | Developer ID Application signing + hardened runtime + notarization are required for distribution but do not lower/raise the runtime floor relative to base app support in this planning scope.

## Hard minimum determination

Two practical floors exist:

1. **Platform baseline from stack:** **macOS 10.15** (Tauri-supported minimum).
2. **Universal Intel+Apple Silicon reality:** Apple Silicon hardware for Apple-branded Macs begins with **macOS 11.0** (Arm architecture), so a single universal policy cannot be *genuinely* claimed for versions before 11 on both architectures.

### 1.0 hard minimum recommendation

- **Recommend hard minimum for Noujiro 1.0 release package: `macOS 11.0` (Intel and Apple Silicon).
- This keeps a single explicit support statement, aligns with universal support intent, and avoids ambiguity for release gating and updater/notification QA.
- If we want Intel-only legacy support below 11, it must be documented as an exception (Intel-only minimum 10.15, Apple Silicon 11+) and increases support complexity.

## Recommended support/test policy (for 1.0)

- **Supported OS:** `macOS 11.0+` for universal package users.
- **Release acceptance targets:** test clean install, launch, and updater check flow on:
  - at least one Intel Mac (minimum accepted version) and
  - one Apple Silicon Mac (minimum accepted version).
- **Release/installer smoke tests:** verify signature, gatekeeper/notary state, and `latest.json` feed behavior on both architectures.
- **Subprocess policy:** fail fast with actionable messaging when `git` or `gh` is missing/unauthenticated, but do not invent additional minimum OS requirements from these binaries.

## Decision for the follow-up ticket

Issue #20 should record one policy decision for later release planning:

- **Choice:** either
  1. keep a unified public floor of **11.0+** (recommended for 1.0), or
  2. keep **10.15+ (Intel)** + **11.0+ (Apple Silicon)** as a split support policy.

For now, this research resolves to choice **1** as the responsible default for a universal 1.0 release.

- `Hard constraint to ship against:` Tauri runtime support and Apple Silicon architecture availability
- `Policy decision if split support preferred:` explicitly decide later whether 10.15 legacy Intel support is worth extra matrix and support complexity.
