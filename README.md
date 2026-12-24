# T3 Code Unplugged

T3 Code with the cloud removed. This is not a fork: the repository tracks
[`pingdotgg/t3code`](https://github.com/pingdotgg/t3code) and applies a small
patch series at build time, so every release is built from an upstream tag plus
these patches.

## What a build removes

| Removed | Where |
| --- | --- |
| T3 Connect (accounts, environment links, managed tunnels, relay client) | server cloud bootstrap, CLI `t3 connect`, web/mobile cloud gates |
| Product analytics (PostHog) | `AnalyticsService` is a no-op and defaults off |
| Relay tracing (Axiom) | relay tracing config resolves to `null` |
| OpenTelemetry export (OTLP traces/metrics/logs) | `OtelEnvironment.load` reports disabled; Diagnostics export UI is gone |
| Expo OTA updates (mobile) | mobile config sets `updates.enabled: false` |

## What a build keeps

- Local and Tailscale remote access, pairing URLs, and direct/LAN connections.
- Guest links over T3 Connect or a direct LAN/tailnet address, with no account.
- Local logs, local trace files, and the Diagnostics process/resource views.
- Every provider, project, thread, and editor feature.

Local logs are intentionally kept: "no logs" here means no log, trace, or
metric shipping to a remote collector.

## Releases

Each upstream **stable** tag (`vX.Y.Z`, no `-nightly`/`-preview`/`-pr`
suffix) produces one release:

```
vX.Y.Z-unplugged.N
```

`N` starts at 1. The desktop app, CLI archive, and Android APK all carry that
version. The workflow runs on an hourly schedule, but GitHub's scheduled
workflows are best-effort and can be delayed or skipped; trigger the `Release`
workflow manually with `upstream_tag` to build a tag immediately. It skips tags
it already released.

Artifacts:

- `t3-X.Y.Z-unplugged.N-linux-x64.tar.gz` – standalone Linux CLI/server (x64)
- `t3-X.Y.Z-unplugged.N-linux-arm64.tar.gz` – standalone Linux CLI/server (arm64)
- `T3-Code-X.Y.Z-unplugged.N-x64.exe` – Windows NSIS installer
- `T3-Code-X.Y.Z-unplugged.N-arm64.dmg` – macOS installer (Apple Silicon)
- `t3code-unplugged-X.Y.Z-unplugged.N-android.apk` – Android APK
- `latest.yml` + `T3-Code-X.Y.Z-unplugged.N-x64.exe.blockmap` – Windows updater metadata
- `SHA256SUMS`

Windows builds are unsigned, so SmartScreen may warn. The macOS build is
unsigned and not notarized; macOS blocks it on first launch until you allow it
under System Settings → Privacy & Security → Open Anyway. It is built for Apple
Silicon only. Automatic updates require a signed macOS app, so the Mac build
ships no updater feed and updates by downloading the next DMG. The Android APK is
debug-signed. Windows and Linux CLI installs check this repository's releases for
updates. Mobile OTA updates are disabled; the Android app checks this
repository's newest release on launch. If Shizuku is installed, the update
prompt downloads the APK, verifies it, and installs it through Shizuku; otherwise
it offers the release download page. Its About page links to the same release.

Release notes carry the upstream stable changelog, and the desktop update prompt
shows those changes on the `latest` channel as well, not just on nightly builds.

## PR preview builds

A pull request can be installed and reviewed before it merges. The `PR preview
build` workflow builds `<the PR's upstream-base.txt>` plus the PR's patch series
and publishes the result as a prerelease, so no release is cut.

Trigger it with the `preview:build` label, or manually:

```
gh workflow run pr-preview.yml -f pr=123
gh workflow run pr-preview.yml -f pr=123 -f targets=android
```

Targets are `linux`, `windows`, `android`, `mac`, and `web` (default
`linux,windows,android`). Labels choose targets per PR: `preview:linux`,
`preview:windows`, `preview:android`, `preview:mac`, `preview:web`, or
`preview:all`. A preview label is a standing subscription: every later push to
the PR rebuilds. `windows` also builds the Linux x64 CLI, because the installer
embeds it as its WSL sidecar.

Create the labels once:

```
for label in preview:build preview:linux preview:windows preview:android preview:mac preview:web preview:all; do
  gh label create "$label" --description "Build a PR preview" 2>/dev/null || true
done
```

Like any `pull_request` workflow, a preview run uses the workflow file from the
PR, and the publish job runs with a write token. That is the same trust boundary
as merging: only people who can push a branch here can start a preview.

Each preview is a prerelease tagged `pr-<number>-preview`, and a comment on the
PR lists the direct download links. A new run replaces the previous release for
that PR; closing the PR, or removing its last preview label, deletes it.

The tag deliberately stays outside `vX.Y.Z-unplugged.*`: `Release` decides
whether a tag was already released by scanning that namespace, so a preview tag
in it would hide the real release. Versions are
`X.Y.Z-preview.YYYYMMDD.<run>`, which upstream's desktop app treats as a preview
build with no update feed, and prereleases are absent from `/releases/latest`,
so an installed app is never offered a preview as an update. Windows previews are
unsigned and the Android preview APK is debug-signed; macOS previews are unsigned
and not notarized, like the release DMG.

The `web` target is static assets, not a hosted app; the client still needs a
reachable `t3` server. Previews use the `vp` install cache, while releases keep
`cache: false` for a cold, reproducible build.

Only branches in this repository are previewed: a fork PR does not get a write
token on `pull_request`, and publishing a release needs one. Push the branch here
first.

## Patches

`patches/` is a `git apply` series against a specific upstream tag. The base
tag is recorded in `upstream-base.txt`. Applying the series to a newer tag can
fail; a patch can also keep applying while referencing a symbol upstream
renamed or removed. Either failure is the signal that the patches need a
refresh.

`0008-opencode-free-limit-recovery.patch` is a fix not yet upstream. It
classifies OpenCode's usage limits — the free tier's `provider.free-limit`, the
Go plan's `provider.go-limit`, and `provider.model-budget-limit` and
`provider.budget-limit` — as usage limits. It forwards the `retryAfterMs` delay
newer OpenCode servers report and reads the absolute `resetsAt` those Go and
budget errors carry, so the existing auto-resume setting can schedule the
continuation at the real reset time. Remove the patch once the fix lands
upstream.

`0009-skip-windows-server-compile-cache.patch` keeps the native Windows build
inside upstream's 80-file packaged-payload limit. Upstream cross-builds Windows
releases on Linux, where its `afterPack` hook cannot run the packaged executable
and skips the server compile cache. A native Windows build would generate that
cache (one loose file per server module), so the patch skips it there too.
Remove the patch if upstream starts generating the cache in its own Windows
artifacts.

```
./scripts/apply-patches.sh /path/to/upstream-checkout
./scripts/verify-strip.sh /path/to/upstream-checkout
./scripts/typecheck-patches.sh /path/to/upstream-checkout
```

`typecheck-patches.sh` installs the workspace dependency graph on first use and
then runs the typecheck task for `t3`, `@t3tools/shared`, and `@t3tools/web`,
which covers the server, shared, and web TypeScript files the series rewrites.
Leaving web out previously let a missing import build and crash when that
component rendered. The mobile edits are covered by their own build steps.

To check the series against another upstream tag:

```
./scripts/check-patches.sh v0.1.1
```

`check-patches.sh` applies the series and runs `verify-strip`; set
`T3CODE_PATCH_TYPECHECK=1` to typecheck too.

Refreshing after an upstream change:

1. Check out the new upstream tag.
2. `./scripts/apply-patches.sh <checkout>` and resolve rejected hunks by hand.
3. Regenerate the affected files:

   ```
   cd <checkout>
   git diff -- <files> > /path/to/t3code-unplugged/patches/<patch>.patch
   ```

4. Update `upstream-base.txt`, run `./scripts/check-patches.sh <new-tag>`, and
   commit both the patch changes and the new base tag.

## Automated drift fixes

`.github/workflows/patch-drift.yml` reacts to a failed `Release` run. It runs
only after a failure; the release preflight already applies the series, runs
`verify-strip`, and typechecks the patched tree, so it needs no timer. It
repairs two kinds of drift in the same flow:

- **Patch drift**: the series no longer applies, `verify-strip` fails, or the
  patched tree does not typecheck. The `patch-fixer` agent refreshes
  `patches/` and `upstream-base.txt`.
- **Build drift**: the series still applies, but a build or publish step no
  longer matches a new upstream tag. The `release-fixer` agent gets the failed
  job logs plus a build-file diff from the previous stable upstream tag to the
  failed one, so it can see how upstream changed its own release process. It may
  update `.github/workflows/build-artifacts.yml`,
  `.github/workflows/release.yml`, `scripts/`, and `README.md`; when the
  cause is inside upstream's packaging logic, it may also add or adjust a patch
  in `patches/`. It cannot touch other workflows, and `upstream-base.txt` must
  stay at the tag being built.

The Linux CLI job smoke-tests the packaged archive (`t3 --version` and a real
`t3 serve` request) and blocks the release when the binary does not answer. That
failure classifies as build drift and goes to the release fixer; the fixer may
match the smoke invocation to new upstream flags but is not allowed to skip or
loosen the check.

Both agents use `opencode/deepseek-v4.1-flash-free#high`. They need the
environment secret `OPENCODE_API_KEY` in the repository environment `autoFixer`.
The free OpenCode model is limited-time; it still requires an OpenCode Console
API key, but not a paid DeepSeek key.

Both agents allow normal shell and file access by default. The deny rules keep
network egress, package installs, inline interpreters, secret or environment
reads, destructive system commands, and paths outside the workspace off limits;
this matters because the agent runs with `OPENCODE_API_KEY` in its environment
and reads untrusted upstream code. Before the agent starts, the workflow checks
that every command the prompt requires is not blocked by a deny rule. A missing
permission fails fast instead of consuming the agent's step budget.

The result is validated in a clean checkout and published as a regular PR on
`patch-fix/<tag>` or `build-fix/<tag>`. The publish job runs
`check-patches.sh` with `T3CODE_PATCH_TYPECHECK=1`, so a proposed patch fix is
only offered if the series still applies, strips, and typechecks; for build
drift it also runs `bash -n` over the scripts and parses every workflow as YAML
before opening the PR.

Once the PR exists, a separate `merge` job runs this repository's own
`Patch check` CI (`ci.yml`) on the PR head branch and waits for it. It dispatches
the run itself because `pull_request` runs for a PR opened with `GITHUB_TOKEN`
wait in GitHub's `action_required` approval state, so they would never finish
unattended. If the run passes, the job squash-merges the PR pinned to the tested
commit; the report job then closes the matching `patch-drift` or
`release-drift` issue and dispatches `Release` for the same upstream tag, so the
failed release is retried immediately instead of waiting for the next hourly
run. The merge job also retries an already-open fix PR, so a transient CI or
merge failure does not need `force`. A tag whose fix PR is already merged is not
fixed automatically again, so a fix that does not actually resolve the failure
leaves an issue for manual work instead of looping merge, release, and fix. The
agents never receive a GitHub write token; the `publish` and `merge` jobs do.

Manual runs:

```
gh workflow run patch-drift.yml
gh workflow run patch-drift.yml -f upstream_tag=v0.1.3 -f dry_run=true
gh workflow run patch-drift.yml -f run_id=123456789 -f dry_run=true
gh workflow run patch-drift.yml -f force=true
```

`dry_run` runs the agent and agent-side checks but skips clean-checkout
validation, the PR, and the merge. `force` reruns the agent when an open fix
PR, an already-merged fix, or a previous failed attempt exists. After a failed
attempt, a hidden marker is recorded on the `patch-drift` or `release-drift`
issue so subsequent release failures do not retry the same tag indefinitely.
When a release succeeds, the matching open issues are closed automatically.
The fixers run on `main`; the `autoFixer` environment is restricted to that
branch.

The automated flow merges a fix once repository CI is green, which makes CI the
last gate before a release. The patch fixer changes the patch series; the
release fixer can change the release workflow, build scripts, and, for build
drift, the patch series. Both agents have broad local shell access; the deny
rules are guardrails against the most dangerous operations, not a sandbox.
`verify-strip` checks the unplugged guarantees, but neither it nor CI can prove
that a patch or workflow change is semantically correct or benign. If a change
needs human review before landing, run the fixer with `dry_run=true` to
validate it without opening a PR, or revert the merge afterwards.

## Tests

Upstream tests that assert cloud configuration is honored or that analytics is
on by default (for example `apps/*/src/cloud/publicConfig.test.ts`,
`AnalyticsService.test.ts`, `settingsSearch.test.ts`) now assert the opposite
behavior. The release workflow builds and verifies the strip; it does not run
the upstream test suite.

## Building locally

```
./scripts/apply-patches.sh /path/to/upstream-checkout
cd /path/to/upstream-checkout
vp install
vp run build:desktop
```

The release workflow is the reference for each target's exact commands.
`.github/workflows/build-artifacts.yml` holds those jobs, and `release.yml` and
`pr-preview.yml` both call it.
