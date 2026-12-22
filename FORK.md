# About this fork

This repository is a fork of [DIYgod/pinky](https://github.com/DIYgod/pinky),
a Go desktop app that lets AI agents operate a real iPhone or Android phone
over MCP, with the person watching, approving risky steps and taking over.
All credit for the design and the original implementation belongs to the
upstream author and contributors. Licensed under Apache-2.0; see [LICENSE](LICENSE).

This fork was created as a full mirror (all branches and tags) and then
adjusted so that a build made here points at **this** repository instead of
upstream. The changes below are deliberate; they are not upstream bugs.

## What was changed for the fork

- **Update feed.** `internal/update/feed.go` `Repo` and the Android companion's
  `UpdateRules` / `UpdateCheck` now use `OctaLight/pinky`, so the app checks
  this repository's releases for updates.
- **Feedback issues.** `internal/telemetry/issue.go` `IssueRepo` now opens
  feedback issues on `OctaLight/pinky`.
- **Release tooling.** `scripts/release.sh`, `scripts/publish.sh`,
  `scripts/companion-key.sh` and `scripts/release/main.go` default to the
  `OctaLight/pinky` releases repo and the `OctaLight/homebrew-tap` tap.
  All are still overridable with `RELEASES_REPO` / `TAP_REPO` / `REPO`.
- **In-app links and MCP manifest.** Help/documentation links in `ui/` and the
  MCP extension manifest in `internal/agents/bundle.go` now point here.
- **Telemetry is off by default.** `internal/telemetry.Endpoint` is empty, so
  this fork sends no usage or crash reports to the upstream backend. To run
  your own backend, set it with `-ldflags` or `PINKY_TELEMETRY_URL`.
- **Documentation.** Download links in all five README translations, the
  release and telemetry docs, `CLAUDE.md`, `AGENTS.md` and this file reflect
  the fork. Test fixtures that embed the repo path were updated to match.

## What was intentionally left unchanged

- **Go module path** `github.com/DIYgod/pinky` in `go.mod` and all import
  statements. Changing it would rewrite ~1,960 imports and the `go install`
  path for no functional gain; a module path is an identifier, not a URL.
  Do not "fix" these to OctaLight.
- **Upstream attribution** in developer notes (`docs/notes/`), the DESIGN
  byline, the `go-ios` fork replacement in `go.mod`, and the app's copyright
  string. Apache-2.0 requires keeping upstream copyright notices.
- **Apple signing identity** (Team ID `492J8Q67PF` in
  `internal/update/install_darwin.go` and `RELEASE_SIGN` in the `Makefile`).
  This is a security trust root: macOS updates are verified against the
  Developer ID that signs the official binaries. Replacing it with a made-up
  value would break update verification, and this fork has no signing
  certificate of its own. If you publish signed macOS/iOS builds under your
  own Apple team, change these together with the release workflow secrets.
- **Upstream telemetry backend** (`worker/`) is left as the reference
  implementation for anyone who wants to host their own.
- **The single large CHANGELOG** (`CHANGELOG.md` / `CHANGELOG.zh-CN.md`, one
  section per release) is kept as one file: `scripts/release notes` and the
  in-app "What's new" feed parse it by heading. Splitting it would break both.

## Releases in this fork

Releases are built by [.github/workflows/release.yml](.github/workflows/release.yml)
and need secrets this fork sets itself:

- **Android companion (set).** `COMPANION_KEYSTORE` and
  `COMPANION_KEYSTORE_PASSWORD` hold a release key generated for this fork
  (alias `pinky-companion`, RSA 4096, certificate SHA-256
  `E7:75:F1:4D:5B:29:F6:E6:B2:E7:8B:F1:36:FF:F1:A0:A3:FA:C3:F4:D8:7A:C6:D0:A6:6B:7E:A7:10:3C:DE:B7`).
  Keep a backup: every later APK must be signed with it to update this
  fork's Pinky for Android in place. An APK signed with this key cannot
  update the upstream app; Pinky replaces it, which clears the app's data
  on the phone (docs/RELEASING.md).
- **macOS (not set).** `MACOS_CERTIFICATE`, `MACOS_CERTIFICATE_PASSWORD`, a
  notarization credential (`NOTARY_API_KEY`, `NOTARY_API_KEY_ID`,
  `NOTARY_API_ISSUER`, or `APPLE_ID`, `APPLE_TEAM_ID`, `APPLE_APP_PASSWORD`)
  and the repository variable `MACOS_SIGN_IDENTITY` are still needed. The
  macOS job fails without them, so the workflow publishes nothing. They must
  come with your own Apple Developer ID, and the Team ID in
  `internal/update/install_darwin.go` and `RELEASE_SIGN` in the `Makefile`
  have to change with it; macOS updates are only accepted from the team that
  signed the installed app.

Until those are set, the release workflow cannot publish: its publish job
runs only after the macOS job passes, so a tag push builds and checks the
Android, Windows and Linux packages but attaches nothing. The Android,
Windows and Linux files of v2026.1222.4 were attached to that release by
hand from its workflow run's artifacts, and its `latest.json` lists those
three platforms; it has no macOS build.
