# waev:outpost release guide

Each new version ships as one immutable, version-matched `waev.outpost` wheel in [the plugin releases](https://github.com/Treehouse-00/waev-outpost-plugin/releases). Published versions and their exact download URLs are retained for catalogue installs and rollback. The standalone channel is frozen at **v0.9.394**. New console archives are rejected.

## Prepare a candidate

**The standard release command commits, pushes to main, sets a repository variable and pushes a tag that starts publication.** Obtain explicit authorization for those actions before running it. Use these non-publishing commands for validation in the private source repository.

```sh
# Use the exact Node in .node-version and its bundled npm.
# Supply MOTION_TOKEN through your environment/secret manager first.
npm run setup
npm run verify
```

An already licensed tarball can instead be supplied through `MOTION_PACKAGE_TARBALL`. Its bytes must match the committed lockfile integrity. Setup uses a disposable install/cache directory, preserves tracked manifests and existing dependencies on failure, and never requires injecting a token into source. Do not use the former inject/restore process or put credentials in command examples.

Run `npm run verify` before routine releases. It keeps the source checks below, the dependency audit, both production builds, wheel verification and isolated performance budgets. Stop other heavy workloads during performance checks. Record any skips.

The browser step uses Python 3.10+ with pip to install the verified wheel offline into a temporary directory. Desktop and mobile Chromium each run the eight cases in `frontend/e2e/release-smoke.txt` against that install on loopback. They cover sign-in and deep links, root and plugin hosting, navigation, live packets on stock HTTP, authenticated sockets with fallback, and Companion handoff. All 16 must pass without skips or retries. These fixtures simulate Repeater and Companion. Record real host and Companion build checks separately.

For major changes such as authentication, packet transport, shared navigation or a broad UI revision, run `npm run verify:full`. It includes the same checks and expands browser coverage to the entire suite. The two commands write separate reports in `.artifacts/verification/smoke.json` and `.artifacts/verification/full.json`. Neither the main push nor the tag workflow runs browser tests.

To run just the browser smoke tests, build once and repeat `npm run test:smoke` against that wheel. Rebuild after source changes.

```sh
npm run build:plugin
npm run test:smoke
```

For deeper Companion coverage, run `npm --prefix frontend run test:browser -- e2e/companion-session.spec.ts e2e/companion-routing.spec.ts` against the loopback fixtures or follow “Local Chat with shared sign-in” in the private `docs/DEVELOPMENT.md` to test both frontends together.

The standalone validation bundle goes to `frontend/out/` and the plugin UI to `frontend/out-plugin/`, with its wheel in root `plugin-dist/`. All three are ignored, as is `frontend/dist/`. Publication builds from source. A plugin uses absolute `/plugins/waev.outpost/` asset URLs, including when selected as Repeater's default frontend at root.

## Authorized release sequence

1. Install the repository hooks with `git config core.hooksPath .githooks`. Finish, test and review the source changes. With authorization, commit them separately and push them through the local gate for `main`.
2. Start from a clean checkout at the exact current `origin/main`. Write the complete operator-facing `CHANGELOG.md` section for the next version and leave it **unstaged**. It is the only uncommitted change the release script permits. `frontend/package.json` owns the application version.
3. Review the local results, confirm publication credentials and obtain authorization for the specific release. Only repository administrators can create release tags.
4. Run the command once. The default bump is `patch`. The other supported bumps are `minor` and `major`. Prereleases are unsupported.

```sh
./release.sh "fix: concise release subject" patch --targets=plugin
```

The script checks the source inputs and current main, enables the hooks, bumps the app and lockfile versions and adds a one-line changelog entry from the summary only if the intended heading is absent. It stages **only** `frontend/package.json`, `frontend/package-lock.json` and `CHANGELOG.md`, commits as `release: vVERSION` and pushes `HEAD:main`. The local pre-push hook runs `npm run verify:source` on that exact clean commit. Never bypass the hook.

After the push succeeds the script sets `PUBLISH_TARGETS=plugin`, checks `origin/main` again and pushes the matching version tag. Confirm the **Sync to Public Repo** run for that tag and check the published wheel. Catalogue approval is separate.

### Retrying a tag submission

Use the following command only with authorization, after confirming the reviewed release commit is already on current `origin/main` and its remote source tag is absent. Start with a clean checkout of that commit.

```sh
./release.sh --publish --targets=plugin
```

`--publish` repeats the variable update and tag submission for the current version. It checks source inputs and main, without a version bump, commit, main push or rerun of the source gate. It can reuse an unpublished local lightweight tag of the exact current commit. Other local tags are preserved and refused. An existing remote source tag is always refused.

Main can advance while a tag is pushed or while its workflow is queued. The script checks again after submission and reports an observed advance as a failure, preserving the immutable source tag. The workflow independently checks current main before public writes. If it rejects that tag as stale, prepare a new reviewed version. Never move or delete a remote source tag.

After a failure, inspect the version, changelog, Git status, remote main, remote tag and hosted outcome. A network error can occur after a successful remote write. Do not blindly rerun a version bump over a failed candidate or reset user work.

## Source and publication gates

**Private source.** The local `.githooks/pre-push` gate runs `verify:source` before main moves. It checks types, lint, unit and contract tests, distribution, installer, release, catalogue and recorder regressions, shell and workflow analysis, both production builds and the plugin artifact. This includes unit coverage for the Companion session handoff. Private source pushes and pull requests have no hosted source verification. GitHub blocks force pushes and deletion on main.

**Private candidate checks.** The **UI Candidate Verification** workflow defaults to smoke on manual runs from trusted `main` or `dev`. Select **Run the full browser suite for major changes** when needed. The full suite also runs on private `main` on Sundays at 09:17 UTC. All runs retain diagnostics for seven days. Only successful manual runs save a private candidate.

**Publication.** A `v*` tag starts `sync-to-public.yml`. It checks that the tag matches the app version and names the exact current main commit. It installs locked dependencies, builds the plugin, verifies its wheel, provenance and SBOM, and rechecks the release bytes before using the public repository credential. The workflow publishes those same wheel bytes. It skips the standalone build and does not run the source or browser test suites.

Private provenance records the source revision and content digest, package and lockfile digests, toolchain, version and wheel SHA-256. The SBOM inventories locked production dependencies, some of which may be removed during bundling. These records provide build evidence without conferring certification.

**Public validation.** The workflow scans the staged tree before pushing the public snapshot. Only allowlisted installer files, metadata, public documentation, `docs/images` and the public validation workflow cross over. Generated UI files stay in the wheel. The public snapshot retains a single root commit on main, the latest release and earlier immutable plugin releases and tags. The `build-ui.yml` validation job runs only in the public repository and rejects tracked dist files.

## Credentials and least privilege

The `publication` environment is restricted to release tags. The workflow uses `MOTION_NPM_TOKEN_V2` for its locked build and `PUBLIC_REPO_TOKEN` for public repository operations. The latter needs Contents and Workflows write access on `Treehouse-00/waev-outpost-plugin` because the snapshot includes its validation workflow. Check the manual documentation workflow's access before rotating or moving shared credentials. Never print credential values.

Catalogue proposals use the `openhop-catalogue-publisher` App (ID `4844131`). Limit its installation to `openhop-dev/openhop-plugin-catalogue`, with Contents read/write, Pull requests read/write and Metadata read-only. Keep **both required catalogue environment secrets** `OPENHOP_CATALOGUE_APP_ID` and `OPENHOP_CATALOGUE_APP_PRIVATE_KEY` in the source repository's `catalogue` environment, restricted to `main`. The catalogue workflow validates downloaded release bytes and the catalogue before minting its scoped token.

After successful public sync, `propose-plugin-catalogue.yml` downloads the published wheel, validates its metadata/RECORD and hashes those exact bytes. It opens or updates a version-specific proposal. The catalogue-owned certification checks and review decide approval. Retries preserve a human-selected draft/ready state. The proposal workflow can also run manually from main for an existing release tag without rebuilding its wheel. A tag without a plugin wheel produces no proposal.

## Failures, retries and rollback

| Condition | Required response |
| --- | --- |
| Local main gate fails | The release commit stays local and no tag is created. Fix and review the candidate. With authorization, push the corrected commit through the hook, then follow the tag retry procedure. |
| `origin/main` moves before tag submission | Reconcile the reviewed source with origin, resolve conflicts, rerun verification and obtain the normal release authorization. The preflight does not push a tag on this failure. |
| Main advances during or after tag submission | Inspect the hosted outcome. A stale source tag rejected by the workflow remains immutable; prepare a new reviewed version. A local post-push check cannot make the distributed operation atomic. |
| Tag push fails or its outcome is uncertain | Inspect the remote tag and workflow. If the tag is absent remotely and its local lightweight tag still points to exact current main, `--publish` can retry the same tag. If present remotely, follow the existing workflow's outcome. Never replace or delete that source tag. |
| Locked install returns an authentication error | Refresh the credential at the source supplying the process/CI environment, or use an integrity-matching licensed tarball. Do not edit tracked package URLs, discard the lockfile or delete working dependencies to recover. |
| Release version already published | Stop. Published tags/assets are immutable. Use a new reviewed version for corrections. |
| Unpublished draft from an interrupted run | The workflow stops before public writes. Inspect the draft's target, assets and originating workflow. Only after confirming it belongs to the failed candidate and was never published may an authorized maintainer delete that draft, keep its tag and rerun the same source tag. No automatic draft deletion is performed. |
| Orphan public tag with no release | The supported retry path can remove this unusable tag and recreate it from the same validated candidate. A published version is never treated as an orphan. |
| Permission failure | For publication, check the public repository token and its Contents and Workflows permissions. For a catalogue proposal, check the catalogue App secrets, installation and permissions. |
| Catalogue digest mismatch | Compare the proposed digest against the downloaded immutable wheel. Repair the proposal/evidence; never overwrite the wheel to make it match. |
| Installed update fails | Use the Repeater plugin manager to reinstall the previously verified retained wheel, then verify its version, plugin path and default frontend setting. Preserve configuration and user data. |

## Operator installation

Use **System → Plugins → Catalogue → waev:outpost → Install**. Under **Installed**, confirm **RUNNING** and select the external-link icon (**Open UI**). To make it the default, select it under **System → Configuration → Access → Web Options → Web Frontend**.

Manual **Install wheel** accepts the single `.whl` from a published release. A fresh manual install does not inherit catalogue tracking; upload a newer wheel or adopt a catalogue install. See [INSTALL.md](INSTALL.md) for prerequisites, approved updates and recovery. Existing standalone users should follow [the migration guide](INSTALL.md#migrate-from-the-standalone-install); preserve the old files/configuration while verifying the plugin. `manage.sh upgrade` stays on the final standalone channel.

No cleanup or verification task implicitly authorizes a real Repeater restart, radio transmission, hosted settings change or publication.
