# macOS distribution and updater research

## Scope and conclusion

Issue [#11](https://github.com/Wayaans/noujiro/issues/11) asks for the smallest release contract for Noujiro's macOS-only, direct-distribution product. This is planning research, not an implementation plan for issue [#6](https://github.com/Wayaans/noujiro/issues/6).

The minimum viable contract is:

- Build one Tauri universal target, `universal-apple-darwin`, containing `arm64` and `x86_64` slices.
- Distribute a Developer ID-signed and Apple-notarized DMG through a **published, non-draft, non-prerelease** GitHub Release.
- Generate Tauri's signed updater archive (`.app.tar.gz`) and its `.sig`, and publish the generated `latest.json` in that same stable release.
- Let the Tauri updater check the stable feed automatically, but do not download or install until the user approves an explicit “Download and install” action. Relaunch is a separate user-visible choice.
- Keep Apple code-signing/notarization credentials and the Tauri updater private key separate, private, and CI-only.

This preserves the product decisions already recorded in `docs/PRODUCT.md`: macOS only, stable GitHub Releases, no silent updates, and explicit installation approval.

## Existing repository constraints

The current Tauri configuration has the stable application identifier `com.wayanary.noujiro`, no updater configuration, and `security.csp: null` ([`src-tauri/tauri.conf.json`](../src-tauri/tauri.conf.json)). The integration research recommends a Rust-owned process boundary and warns that CSP must be configured before shipping ([`docs/pi-gui-integration-research.md`](pi-gui-integration-research.md)). Therefore this ticket should establish release constraints only; it should not add updater code, capabilities, workflows, or secrets.

## Exact release requirements

### 1. Universal binary

Use Tauri's virtual target:

```sh
pnpm tauri build --target universal-apple-darwin
```

Tauri builds the `aarch64-apple-darwin` and `x86_64-apple-darwin` binaries and merges them with `lipo`; both Rust targets must be installed on the macOS CI runner. The behavior is implemented in the official Tauri CLI ([build source](https://github.com/tauri-apps/tauri/blob/dev/crates/tauri-cli/src/interface/rust/desktop.rs#L162-L198), [CLI changelog](https://github.com/tauri-apps/tauri/blob/dev/crates/tauri-cli/CHANGELOG.md)). The official Tauri Action also provides a universal-macOS workflow example ([example](https://github.com/tauri-apps/tauri-action/blob/dev/examples/publish-to-auto-release-universal-macos-app-with-signing-certificate.yml)).

The universal acceptance condition is not merely a universal main executable. Apple says to make all compiled code universal, including app extensions, plug-ins, frameworks, libraries, tools, daemons, and launch agents; a universal macOS app contains executable code for both architectures ([Apple, “Building a universal macOS binary”](https://developer.apple.com/documentation/apple-silicon/building-a-universal-macos-binary)). Any future bundled helper or sidecar must therefore have both slices or be removed from the universal release.

Release verification must inspect the actual executable inside the bundle, for example:

```sh
lipo -archs /Applications/Noujiro.app/Contents/MacOS/noujiro
```

The result must include `arm64 x86_64`. Repeat the check for every bundled executable. The app must be tested on one Apple-silicon Mac and one Intel Mac; Rosetta success on Apple silicon is not evidence that the native arm64 slice works.

### 2. Apple identity, signing, hardened runtime, and notarization

For direct distribution, use an Apple **Developer ID Application** certificate, not an Apple Distribution certificate (the latter is for App Store distribution). Tauri's current macOS signing guide specifies the certificate choice and the `Developer ID Application` signing identity ([Tauri macOS signing](https://v2.tauri.app/distribute/sign/macos/)). A paid Apple Developer account is required for notarization; an ad-hoc signature is not sufficient for this product.

The release gate is:

1. Sign the app and every nested executable with the Developer ID Application identity.
2. Use the hardened runtime and a secure timestamp. Apple lists valid code signatures, a Developer ID application certificate, hardened runtime, and a secure timestamp as notarization prerequisites ([Apple notarization](https://developer.apple.com/documentation/security/notarizing_macos_software_before_distribution)).
3. Submit the app-bearing distribution to Apple's notary service using `notarytool`-compatible credentials.
4. Staple the returned ticket to the distributable DMG (and validate the bundled app). Apple explains that the ticket may be stapled or found online by Gatekeeper, and that notarization is an automated malware/code-signing check, not App Review ([Apple notarization](https://developer.apple.com/documentation/security/notarizing_macos_software_before_distribution)).
5. Publish only after notarization succeeds. A notarization failure is a failed release, not a reason to ship an unsigned fallback.

The updater archive contains the signed app bundle, while the separate `.sig` is Tauri's updater signature. Validate the installed app after an update on a clean Mac; do not treat a valid Tauri updater signature as a substitute for Apple's Developer ID signature or notarization.

### 3. Direct-release artifacts and updater feed

A successful universal `tauri build` must produce and publish these release assets:

| Asset | Purpose | Required |
| --- | --- | --- |
| `Noujiro_<version>_universal.dmg` (name may follow Tauri's generated naming) | Human-facing direct installation | Yes |
| `noujiro.app.tar.gz` (generated updater archive) | Tauri macOS update payload | Yes |
| `noujiro.app.tar.gz.sig` | Tauri updater signature for that exact archive | Yes |
| `latest.json` | Stable static updater manifest | Yes |
| Release notes | User-visible change and update notes | Yes |

Tauri v2's updater requires `bundle.createUpdaterArtifacts: true`; on macOS that creates an `.app.tar.gz` and matching `.sig`. The updater configuration requires the literal public key content, HTTPS endpoint(s), and a static manifest with a SemVer version, platform URL, and signature content ([Tauri updater](https://v2.tauri.app/plugin/updater/)). The signature field is the contents of the `.sig`, not a URL.

Use this stable endpoint:

```text
https://github.com/Wayaans/noujiro/releases/latest/download/latest.json
```

GitHub Releases package deployable software around a Git tag and expose release assets for download ([GitHub, “About releases”](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases)). The release must be published, not a draft, and `prerelease: false`; no beta or other prerelease may become the `latest` update source.

Use the Tauri Action's updater JSON generation rather than hand-editing signatures. For a universal macOS artifact, the action maps the single universal archive/signature to both `darwin-aarch64` and `darwin-x86_64` entries unless native artifacts are present ([Tauri Action manifest generation](https://github.com/tauri-apps/tauri-action/blob/dev/src/upload-version-json.ts#L101-L139)). Verify the published JSON contains both keys, both URLs resolve to the universal `.app.tar.gz`, and both signatures equal the published `.sig` before making the release public.

Do not use an architecture-specific feed for this universal product. At runtime Tauri's updater selects the native `darwin-aarch64` or `darwin-x86_64` key; the universal archive is valid for both. A custom `darwin-universal` target is unnecessary for the minimum release and would require custom runtime target handling. Tauri documents custom targets for cases where a separate universal key is intentionally needed ([custom updater targets](https://v2.tauri.app/plugin/updater/#custom-target)).

### 4. Automatic checks, approval, installation, and relaunch

The product behavior should be:

1. After the app is ready, check the stable HTTPS `latest.json` once per launch. Keep a manual “Check for updates” action for retry. Do not check prerelease feeds.
2. If there is no update, do nothing visible beyond normal status. Network, HTTP, malformed-manifest, unsupported-version, and signature errors must be non-destructive and offer retry or the release page.
3. If an update exists, show its version, release notes, and current version. Do not automatically download, install, or relaunch.
4. Require an explicit user action such as **Download and install** before calling Tauri's download/install API. The updater verifies the downloaded bytes against the configured Tauri public key before installation ([Tauri updater download and install](https://v2.tauri.app/plugin/updater/#checking-for-updates)). A dismissal or cancellation must leave the current installation unchanged.
5. After a successful install, tell the user that relaunch is required and offer **Relaunch now** or **Later**. Tauri documents that immediate restart is optional ([Tauri updater restart behavior](https://v2.tauri.app/plugin/updater/#checking-for-updates)). Do not report the new version as active until the app has relaunched and re-read its version.

Tauri's default version comparison accepts only a newer SemVer. Do not add a downgrade comparator for the stable product. Emergency rollback means publishing a higher fixed version; reverting to an older version requires an intentional manual reinstall. Tauri exposes a custom comparator for downgrades, but that is an escape hatch, not a safe default ([Tauri updater version comparison](https://v2.tauri.app/plugin/updater/#allowing-downgrades)).

### 5. Tauri capabilities and CSP

If the frontend uses the official JavaScript updater bindings, the main-window capability must grant only the updater operations needed by the flow:

```json
{
  "permissions": [
    "core:default",
    "updater:default",
    "process:allow-restart"
  ]
}
```

`updater:default` grants check, download, install, and download-and-install in the official plugin permission set; `process:allow-restart` is the narrow permission needed by the JavaScript `relaunch()` path. Tauri denies potentially dangerous plugin commands by default and requires capability entries ([updater permissions](https://v2.tauri.app/plugin/updater/#permissions), [process permissions](https://v2.tauri.app/plugin/process/#permissions), [capabilities](https://v2.tauri.app/security/capabilities/)). Do not grant shell, arbitrary filesystem, or arbitrary process execution merely to support updates. If the final design wraps the updater entirely in Rust commands, keep the same user-approval boundary and expose only those allowlisted application commands rather than widening the renderer capability.

Replace the current `csp: null` before a release. Use a restrictive production CSP with bundled assets as the default and Tauri IPC as the connection source; do not load remote scripts or a remote UI. The updater's HTTP request is made by the Rust updater plugin, not by `fetch` in the webview, so GitHub need not be added as a browser `connect-src` host. Tauri states that CSP is inactive when unset and recommends allowing only trusted hosts ([Tauri CSP](https://v2.tauri.app/security/csp/)). Capabilities limit frontend-to-host authority but do not replace code-signing, notarization, or review of Rust code ([Tauri capabilities](https://v2.tauri.app/security/capabilities/)).

### 6. CI secrets and release permissions

The release workflow should run on a version tag or an explicitly controlled release trigger on `macos-latest`, install both Rust macOS targets, build the universal target, sign, notarize, generate updater artifacts, and upload one stable GitHub Release. The official Tauri GitHub pipeline example grants `contents: write` and passes `GITHUB_TOKEN` to `tauri-action` ([Tauri GitHub pipeline](https://v2.tauri.app/distribute/pipelines/github/)). GitHub confirms that releases require write access and are based on tags ([GitHub releases](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases)).

Store these as protected GitHub Actions repository or environment secrets; never commit them or place them in `.env` files:

| Secret/environment value | Used for |
| --- | --- |
| `APPLE_CERTIFICATE` | Base64-encoded Developer ID Application `.p12` |
| `APPLE_CERTIFICATE_PASSWORD` | Password for that `.p12` |
| `KEYCHAIN_PASSWORD` | Temporary CI keychain |
| `APPLE_SIGNING_IDENTITY` | The Developer ID Application identity imported into that keychain |
| `APPLE_API_ISSUER` | App Store Connect API issuer |
| `APPLE_API_KEY` | App Store Connect API key ID |
| `APPLE_API_KEY_PATH` | Path to the downloaded App Store Connect private key during the job |
| `TAURI_SIGNING_PRIVATE_KEY` | Tauri updater signing private key or its path |
| `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` | Optional password for that updater key |

Tauri documents both the certificate/keychain variables and the App Store Connect notarization variables ([Tauri macOS CI signing and notarization](https://v2.tauri.app/distribute/sign/macos/)). The alternative Apple-ID route uses `APPLE_ID`, an app-specific `APPLE_PASSWORD`, and `APPLE_TEAM_ID`; use one notarization credential scheme, preferably the App Store Connect API key, rather than storing both. GitHub's current guidance says repository secrets require write access and can also be scoped to an environment ([GitHub Actions secrets](https://docs.github.com/en/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions)).

`GITHUB_TOKEN` is the workflow-provided token used for release upload; grant only `contents: write` at the job/workflow level. Protect the stable environment/tag and require a human release decision before publishing. The Tauri updater private key is unrelated to all Apple identities: Tauri generates it with `tauri signer generate`, embeds only its public half in the app, and warns that losing the private half prevents updates for already-installed users ([Tauri updater keys](https://v2.tauri.app/plugin/updater/#signing-updates)).

## Failure, relaunch, and rollback limits

- **Before installation:** TLS failure, non-2xx feed response, malformed JSON, missing platform entry, bad SemVer, unavailable asset, or invalid Tauri signature must abort without touching the installed app.
- **During installation:** a verified archive is not a transactional rollback guarantee. On macOS the current app is moved aside, the new app is extracted, and the new bundle is moved into place; the official updater implementation does not promise an application-level rollback protocol ([macOS updater implementation](https://github.com/tauri-apps/plugins-workspace/blob/v2/plugins/updater/src/updater.rs#L1209-L1312)). Treat an install error as a visible failed update and provide the stable release/manual reinstall path; do not claim automatic rollback.
- **After installation:** the process may still be running until the user relaunches. A relaunch failure leaves the user needing an explicit retry or manual relaunch; the UI must not silently start another installer.
- **Version recovery:** the normal comparator rejects older versions. Publish a higher patch release for a rollback fix, or document manual installation of an older stable DMG. Do not silently downgrade.
- **Key recovery:** losing the Tauri updater private key prevents new signed updates from being accepted by already-installed apps. Back it up in an access-controlled secret store; key rotation is a migration decision, not a routine release step.
- **Apple recovery:** a valid Tauri `.sig` cannot repair an invalid Developer ID signature, missing hardened runtime, failed notarization, or Gatekeeper rejection. Stop publication and fix the artifact.

## Clean-Mac acceptance gate

A release is acceptable only after both of these paths pass on a clean user account or freshly reset Mac with no previous Noujiro installation, no developer certificate, and Gatekeeper quarantine preserved:

### Direct installation

- Apple-silicon Mac: download the published stable DMG in a browser, open it, copy Noujiro to `/Applications`, and launch it without a “damaged,” unidentified, or failed-notarization release path.
- Intel Mac: repeat the same test and confirm the native x86_64 slice is selected.
- Confirm the app and nested code with `codesign --verify --deep --strict`, Gatekeeper with `spctl --assess`, the ticket with `xcrun stapler validate`, and the executable slices with `lipo -archs`.
- Confirm the app reaches its normal first-run state. A missing user-installed Pi may show the documented Pi setup state; it must not prevent the signed app itself from launching.

### Update installation

- Install the previous stable version from the same release channel on each architecture, launch it, and let the automatic check discover the new stable version.
- Confirm the manifest has `darwin-aarch64` and `darwin-x86_64`, both point to the universal archive, and the archive verifies with the embedded updater public key.
- Reject the approval prompt and verify that the version and app bundle are unchanged.
- Approve **Download and install**, observe progress, choose relaunch, and confirm the new version and both native slices after restart.
- Repeat with the network unavailable, a failed check, and a cancelled download; each must leave the old installation runnable.
- Confirm that the GitHub Release exposes the DMG, updater archive, `.sig`, `latest.json`, and notes as ordinary published release assets, not only transient Actions artifacts.

## Source index

- [Issue #11](https://github.com/Wayaans/noujiro/issues/11) and [issue #6](https://github.com/Wayaans/noujiro/issues/6)
- [Tauri v2 updater](https://v2.tauri.app/plugin/updater/)
- [Tauri macOS code signing and notarization](https://v2.tauri.app/distribute/sign/macos/)
- [Tauri GitHub Actions distribution](https://v2.tauri.app/distribute/pipelines/github/)
- [Tauri capabilities](https://v2.tauri.app/security/capabilities/) and [CSP](https://v2.tauri.app/security/csp/)
- [Tauri universal target implementation](https://github.com/tauri-apps/tauri/blob/dev/crates/tauri-cli/src/interface/rust/desktop.rs#L162-L198)
- [Tauri Action universal macOS example](https://github.com/tauri-apps/tauri-action/blob/dev/examples/publish-to-auto-release-universal-macos-app-with-signing-certificate.yml)
- [Tauri Action updater-manifest generation](https://github.com/tauri-apps/tauri-action/blob/dev/src/upload-version-json.ts#L101-L139)
- [Tauri updater macOS installer implementation](https://github.com/tauri-apps/plugins-workspace/blob/v2/plugins/updater/src/updater.rs#L1209-L1312)
- [Apple: Building a universal macOS binary](https://developer.apple.com/documentation/apple-silicon/building-a-universal-macos-binary)
- [Apple: Notarizing macOS software before distribution](https://developer.apple.com/documentation/security/notarizing_macos_software_before_distribution)
- [GitHub: About releases](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases)
- [GitHub: Using secrets in GitHub Actions](https://docs.github.com/en/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions)
