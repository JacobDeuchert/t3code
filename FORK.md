# Fork-local patches

This fork tracks `pingdotgg/t3code` and carries only the patches below. This
file is the complete inventory. Nothing else in this tree is intentionally
divergent from upstream.

## Remotes

```
origin    https://github.com/JacobDeuchert/t3code   (this fork)
upstream  https://github.com/pingdotgg/t3code       (canonical)
```

The fork's `main` is `upstream/main` plus the fork commits on top. It is
rebased onto upstream, never merged, so history matches upstream exactly up to
that commit. Pushes to `origin/main` are therefore force pushes. The full patch
set at any time is `git diff upstream/main...main`.

## Upgrade procedure

```sh
git fetch upstream --tags --prune
git rebase upstream/main
```

Each entry lists its conflict risk. Fix what broke per its entry, amend the
fork commit it belongs to, update the entry's `upstream base` line, then:

```sh
git push --force-with-lease origin main
```

Then check that the Android build started (0005).

---

## 0001 Nix flake

status: active

upstream base: `9f19d7c660` (2026-12-24)

local files:

- `flake.nix`
- `flake.lock`
- `.gitignore` (the `/result` and `/result-*` lines at the end)

reason: NixOS has no upstream packaging. The flake provides `packages.desktop`
(Electron app, the default), `packages.server` (headless `t3` CLI + web UI),
`packages.resource-monitor`, and dev shells `default` and `server` for nix-ld.

conflict risk: none for merges, since upstream never touches these files. The
breakage is silent: upstream changes that invalidate the flake show up only at
build time. After every merge expect to fix:

- **pnpm dependency hashes.** Any change to `pnpm-lock.yaml`,
  `pnpm-workspace.yaml`, `patches/`, `.pnpmfile.cjs` or a `package.json` changes
  both `fetchPnpmDeps` hashes (desktop and server). Build
  `.#desktop.pnpmDeps` and `.#server.pnpmDeps` with `--rebuild`, copy the
  `got:` hashes in. Without `--rebuild` a stale hash still "succeeds" by
  reusing the old store path; if the deps were never built, `--rebuild` errors
  instead, so build plainly to get the mismatch. After updating, build without
  `--rebuild`.
- **Vendored `file:` tarballs.** `dependencyManifests` must contain every
  `file:*.tgz` dependency, or the pnpm fetch fails with ENOENT. Currently
  `apps/web/deps/*.tgz` (`@pierre/words`, added upstream 2026-11). If
  upstream vendors a tarball elsewhere, add that directory too.
- **SPDX license cache hash.** The revision is read from
  `scripts/lib/third-party-licenses.ts`; when upstream bumps
  `SPDX_LICENSE_LIST_REVISION`, update `spdxLicenseDetails.hash`.
- **Node / pnpm versions.** The flake pins `nodejs_26` and follows upstream's
  `engines` when they bump. nixpkgs has no pnpm 12, so `pnpm26` repackages
  the npm `pnpm` and `@pnpm/exe.linux-x64` tarballs at upstream's
  `packageManager` version; bump `version` and both hashes when upstream does.
  pnpm 11 cannot read pnpm 12 lockfiles.
- **New workspace apps.** Apps the package does not ship are removed in
  `installPhase` (`apps/{mobile,mobile-nitro,...}`). A new upstream app with
  links into a removed one fails `noBrokenSymlinks`; add it there.
- **Headless Chrome.** `server-with-browser` pins the version and hashes from
  `apps/server/src/preview/PreviewBrowser.ts`. When upstream bumps `VERSION`,
  copy it and the two linux `sha256` values into `previewShell`; until then
  the build fails in `patchPhase`.
- **Workspace names.** `desktopWorkspaces` / `serverWorkspaces` name pnpm
  projects; renames upstream break the filtered install.

remove when: upstream ships its own Nix packaging.

verification:

```sh
nix build --no-link .#server
nix build --no-link .#server-with-browser
nix build --no-link .#desktop
```

---

## 0002 Disable agent issue tools

status: active

upstream base: `9f19d7c660` (2026-12-24)

local files:

- `packages/shared/src/FeatureFlags.ts` (`disable_issue_tools` flag and
  `issueToolsDisabled()`)
- `apps/server/src/mcp/McpHttpServer.ts` (`layerIssuesToolkit` registers
  nothing when the flag is on)
- `packages/provider-core/src/server/runtimeInstructions.ts`
  (`withoutIssueLinking` wraps `PULL_REQUEST_LINKING_INSTRUCTIONS`)

usage: start the server or desktop app with
`T3CODE_FEATURE_FLAGS=disable_issue_tools` (comma-separate it from other
flags). The flag is read once at startup, so changing it needs a restart.
The desktop app takes the variable from the login shell environment.

reason: upstream gives every agent, for every harness, the T3 issue tools
(`link_issue`, `create_issue`, `list_issues`, …) plus an instruction to call
`link_issue` for every issue it files, "even via CLI". We track work in `tk`
and Redmine, which T3 cannot link, so agents filed a Redmine ticket, tried to
link it, failed and reported "no issue tracker". The flag drops the issue
toolkit from the MCP server and removes the `link_issue` line from the
runtime instructions. Harness deny lists would need upkeep per provider; this
covers all of them. The issue UI in the web client is untouched.

conflict risk: low. The edits are a few lines around stable names. Watch for:

- `layerIssuesToolkit` renamed or the issues toolkit split. Re-wrap whatever
  `layerTools` registers for issues.
- New issue-related lines in the runtime instructions. `withoutIssueLinking`
  drops every line that mentions `link_issue`; if upstream adds instructions
  for other issue tools, extend the filter.
- Upstream adding its own way to turn the tools off: switch to it and drop
  this entry.

remove when: upstream only offers issue tools for projects with a connected
tracker, or offers a setting to turn them off.

verification: with the flag set, an agent's T3 tool list has no `*_issue*`
tools and its instructions don't mention `link_issue`. Quick check from
`apps/server`:

```sh
T3CODE_FEATURE_FLAGS=disable_issue_tools node -e 'import("@t3tools/provider-core/server/runtimeInstructions").then((m) => console.log(m.PULL_REQUEST_LINKING_INSTRUCTIONS.includes("link_issue")))'
```

prints `false`.

---

## 0003 OpenCode auto runs as full access

status: active

upstream base: `9f19d7c660` (2026-12-24)

local files:

- `packages/shared/src/FeatureFlags.ts` (`opencode_auto_full_access` flag and
  `openCodeAutoFullAccess()`)
- `packages/provider-opencode/src/server/v2/adapter.ts` (`allowsEverything`,
  used by `sessionRules` and twice in `rulesFor`)
- `packages/provider-opencode/src/server/status.ts` (comment above
  `OPENCODE_2_PRESENTATION` only)
- `apps/server/src/orchestration-v2/Adapters/OpenCode2Adapter.test.ts` (two
  tests: Auto with and without the flag)

usage: start the server or desktop app with
`T3CODE_FEATURE_FLAGS=disable_issue_tools,opencode_auto_full_access`. Same
rules as 0002: the variable comes from the process environment (for the
desktop app, the login shell), so changing it needs a restart.

reason: OpenCode has no auto reviewer, so the OpenCode 2 adapter treats
runtime mode `auto` exactly like `approval-required` and asks before every
shell command and edit. Delegation cannot raise a child above its parent's
mode, so an OpenCode child delegated from an `auto` thread was stuck
supervised. The dev VM is egress-fenced and agents there are meant to run with
full autonomy, so with the flag on, `auto` gets the same session rules as
`full-access` (allow everything, no agent path rules, no saved grants). Plan
mode still restricts, as it does for `full-access`. This also applies to
OpenCode threads started directly in `auto`. With the flag off nothing
changes. The OpenCode 1 adapter (`src/server/adapter.ts`,
`openCodePermissionRules`) is not patched; it only runs against OpenCode 1.x
binaries.

conflict risk: low. Three one-line call sites plus a helper next to
`sessionRules`. Watch for:

- New `runtimeMode === "full-access"` checks in the v2 adapter. Route them
  through `allowsEverything` too, or `auto` will ask again in that path.
- `sessionRules` / `rulesFor` restructured or renamed. Re-apply the helper to
  wherever full access turns into an allow-all rule set.
- Upstream giving OpenCode a reviewer, or changing what `auto` means for it:
  check this entry is still wanted.

remove when: upstream gives OpenCode a real auto mode, or a per-provider
override for inherited runtime modes.

verification: the adapter tests cover both sides:

```sh
cd apps/server
pnpm exec vp test run src/orchestration-v2/Adapters/OpenCode2Adapter.test.ts -t "in Auto"
```

Live: with the flag set, an OpenCode thread in Auto (or an OpenCode child
delegated from an Auto thread) runs shell commands and edits without a
permission prompt.

## 0004 Pi auto runs as full access

status: active

upstream base: `9f19d7c660` (2026-12-24)

local files:

- `packages/shared/src/FeatureFlags.ts` (`pi_auto_full_access` flag and
  `piAutoFullAccess()`)
- `packages/provider-pi/src/server/mcpInjection.ts` (the `auto` branch of
  `T3_PI_RUNTIME_MODE_ENV` in `buildPiRpcLaunch`)
- `packages/provider-pi/src/server/status.ts` (`piPresentation()`, upstream's
  `PI_PRESENTATION` turned into a function: with the flag on,
  `supportedRuntimeModes` also lists `auto`)
- `packages/provider-pi/src/server.ts` (exports `piPresentation` for the test
  below)
- `packages/provider-pi/src/server/mcpInjection.test.ts` (two tests: Auto with
  and without the flag)
- `apps/server/src/mcp/OrchestratorMcpService.test.ts` (two tests under
  `resolveRuntimeMode` › "Pi child of an Auto parent")

usage: add `pi_auto_full_access` to `T3CODE_FEATURE_FLAGS`, same rules as
0002/0003 (process environment, restart to change).

reason: same as 0003, for Pi. Pi has no auto reviewer, so `buildPiRpcLaunch`
hands the T3 permission extension `approval-required` for runtime mode `auto`,
and the extension asks before every tool except reads. A Pi child delegated
from an `auto` thread (for example a Claude parent) was stuck supervised. With
the flag on, `auto` is passed as `full-access` and the extension asks for
nothing. With the flag off nothing changes. Pi has no plan mode in T3, so
there is no plan exception to keep.

Amended 2026-12-02: the launch mapping alone did not reach delegated
children. `delegate_task` resolves the child's mode first
(`resolveRuntimeMode` in `apps/server/src/mcp/delegatedTaskModes.ts`) and
steps an inherited mode the provider does not list down to the broadest one
it does. Pi did not list `auto`, so a Pi child of an `auto` parent became
`auto-accept-edits` and still asked before every shell command. With the flag
on, Pi now lists `auto`; the flag-off list is unchanged, since listing `auto`
there would make such children `approval-required`, stricter than today.
OpenCode lists `auto` upstream, which is why 0003 did not need this.

conflict risk: low. One expression in `buildPiRpcLaunch`, and the
`PI_PRESENTATION` → `piPresentation()` rename in `status.ts` (every
`presentation:` use site). Watch for:

- Upstream moving the `auto` → `approval-required` mapping somewhere else
  (the adapter, or the extension source in `mcpExtensionSource.ts`). Re-apply
  the flag where `auto` is decided.
- Upstream giving Pi a reviewer, or adding `auto` to Pi's
  `supportedRuntimeModes`: check this entry is still wanted.

remove when: upstream gives Pi a real auto mode, or a per-provider override
for inherited runtime modes.

verification:

```sh
cd packages/provider-pi
pnpm exec vp test run src/server/mcpInjection.test.ts -t "in Auto"
cd ../../apps/server
pnpm exec vp test run src/mcp/OrchestratorMcpService.test.ts -t "Pi child of an Auto parent"
```

Live: with the flag set, a Pi thread in Auto (or a Pi child delegated from an
Auto thread) runs shell commands and edits without a permission prompt.

---

## 0005 Android APK workflow

status: active

upstream base: `9f19d7c660` (2026-12-24)

local files:

- `.github/workflows/fork-android-apk.yml`

reason: the phone runs a self-built Android app instead of the official one
(workflow-hub D44): no T3 cloud account, no relay, no Axiom/Clerk, no OTA
updates from pingdotgg's EAS project. Upstream's mobile workflows only run for
`pingdotgg/t3code` and build through EAS or a private cache. This one builds on
every push to `main` (the same push updates the server through the dev VM's
flake input, so app and server move together), signs with the fork's own key
and publishes a GitHub Release. Obtainium on the phone installs from there.

What the workflow sets, since upstream sources stay untouched:

- `APP_VARIANT=production`, `T3CODE_MOBILE_UPDATES_ENABLED=0`, and none of
  `T3CODE_RELAY_URL`, the Clerk or the OTLP variables. The build fails if the
  manifest does not carry `expo.modules.updates.ENABLED=false`.
- After `expo prebuild`, `applicationId` becomes
  `io.github.jacobdeuchert.t3code` (the `namespace` stays), `versionCode` the
  workflow run number, `versionName` `<upstream app version>-fork.<run>`, which
  is also the release tag.
- `arm64-v8a` only.
- Signing runs in a separate job that runs no project or dependency code.

One-time setup (GitHub, repo settings):

1. Enable Actions for the fork (forks start with workflows disabled).
2. Create the signing key once and keep it forever (password manager); a
   different key makes Android refuse the update:
   `keytool -genkeypair -v -keystore t3code-release.jks -alias t3code -keyalg RSA -keysize 4096 -validity 36500`
3. Secrets: `ANDROID_KEYSTORE_BASE64` (`base64 -w0 t3code-release.jks`),
   `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS` (`t3code`),
   `ANDROID_KEY_PASSWORD`.

conflict risk: none for rebases (upstream has no such file). Breakage shows up
in the build after upstream changes. Watch for:

- The `build.gradle` lines the version step rewrites (`applicationId`,
  `versionCode`, `versionName`) changing shape in Expo's template. The step
  greps and fails if a rewrite did not land.
- Upstream changing `app.config.ts`: new hosted endpoints or build-time
  variables that default to on. Check `extra` and `updates`.
- `.github/actions/setup-ci-deps` inputs or the pinned action SHAs changing.
  Copy upstream's current pins.

After every push, check that a run started for the new commit:

```sh
gh run list -R JacobDeuchert/t3code -L 1 --json headSha,status,url
```

GitHub disables Actions on forks without notice (first seen 2026-12-19).
Pushes still succeed, no run appears, and the settings API keeps reporting
Actions as enabled. Re-enable them on the repo's Actions tab, then start the
missed build:

```sh
gh workflow run fork-android-apk.yml -R JacobDeuchert/t3code --ref main
```

remove when: upstream publishes a build without their cloud services and OTA.

verification: the run's release has `t3code-<version>-arm64-v8a.apk`, and the
SHA-256 the release job prints (`apksigner verify --print-certs`) is the same
for every release.

---

## 0006 Upstream workflows removed

status: active

upstream base: `9f19d7c660` (2026-12-24)

local files:

- `.github/workflows/*`: every upstream workflow is deleted. Only
  `fork-android-apk.yml` (0005) is left. `.github/actions/` and
  `.github/scripts/` stay; 0005 uses `actions/setup-ci-deps`.

reason: in the fork, Actions should run only our own workflow. Most upstream
workflows are gated to `pingdotgg/t3code`, but some (`ci.yml`, PR checks)
would run here on every push to `main`. They would spend runner minutes on a
force push of 1000+ upstream commits and fail on missing secrets.

conflict risk: medium, but the fix is mechanical. When upstream changes or
adds a workflow, the rebase stops on a modify/delete conflict, or brings in a
new file. Keep the deletion:

```sh
git status --short .github/workflows      # conflicted or new upstream files
git rm -q $(ls .github/workflows/* | grep -v fork-android-apk.yml)
git rebase --continue
```

Check after every rebase that `.github/workflows` has only
`fork-android-apk.yml`.

Side effect: `scripts/build-desktop-artifact.test.ts` and
`scripts/notify-discord-release.test.ts` read upstream release workflows and
fail in this fork. They test upstream's release pipeline, which the fork does
not use, and no workflow runs them here.

`knip.jsonc` `ignoreFiles` lists the scripts only the deleted workflows ran;
without it the pre-commit `knip:check` fails on every fork commit. Re-check
the list after a rebase: `knip:check` names any new orphan.

remove when: never.

verification: `ls .github/workflows` lists only `fork-android-apk.yml`; the
fork's Actions tab shows no other workflows after a push.

---

## 0007 Mobile new task skips archived projects

status: active

upstream base: `9f19d7c660` (2026-12-24)

local files:

- `apps/mobile/src/features/threads/new-task-flow-provider.tsx`
  (`isPickableProjectMember` in the `selectedEnvironmentId` and
  `selectedProject` fallbacks, `selectEnvironment` and `environments`)
- `apps/mobile/src/features/threads/new-task-flow-provider.test.tsx` (one
  test: "skips archived projects unless the draft names one")

reason: upstream's mobile project picker already leaves out archived project
groups (`pickableProjectGroups`) and picks an open member of a group. The
new task flow behind it did not: with no project chosen yet, the draft fell
back to the environment's first project even when that one was archived,
switching machines could land on an archived copy of the repository, and
the machine list offered machines that hold only an archived copy. Now the
fallbacks, the machine switch and the machine list use only open projects.
A project the draft is stamped to, or the user picked, is still used when it
is archived, so deep links and saved drafts to an archived project keep
working, and its own machine stays in the list.

conflict risk: low. Four call sites in the provider, each a filter on
`projects`. Watch for:

- New fallbacks in the provider that take `projects[0]` or
  `projectsForEnvironment[0]`. Route them through `isPickableProjectMember`.
- Upstream fixing this itself (e.g. an open-projects list in the provider):
  drop this entry.

remove when: upstream's new task flow ignores archived projects outside an
explicit selection.

verification:

```sh
cd apps/mobile
pnpm exec vp test run --project react src/features/threads/new-task-flow-provider.test.tsx -t "archived"
```

Live: archive a project, start a new task on the phone. Neither the draft's
default project nor a machine switch selects it.
