# Development

Build, test and contribute to lazypencil using the commands below. For the code
structure, start with [architecture](design.md). For ordinary installation and use,
see the [README](../README.md).

## Build from source

Use Rust 1.94 or later and a native C/C++ toolchain. On the supported Mac host,
install Xcode Command Line Tools. Building Skia from source also uses Python, Ninja,
and its upstream GN/dependency tooling; warm verified native archives can avoid that
work. Mac rendering builds compile the vendored native bindings from source because
upstream binary archives lack the local raster-ownership bridge; the shared target
cache reuses unchanged native objects. The [vendored build README](../vendor/skia-bindings/README.md) describes native
configuration. Ordinary builds use the checked-in shader component and need no Node
or Wasm toolchain.

Choose a writable, stable target cache before building. For macOS:

```sh
export CARGO_TARGET_DIR="$HOME/Library/Caches/lazypencil/target"
cargo build --locked --jobs 2
```

On Linux developer hosts, use a fixed cache such as
`${XDG_CACHE_HOME:-$HOME/.cache}/lazypencil/target`. The repository does not select a
machine-specific target path. The environment variable also overrides any target
directory in personal Cargo configuration. Reuse one target per toolchain; avoid
per-task directories. Limit local builds to two jobs and run one build at a time across worktrees.
`--no-default-features` builds the portable core; `--no-default-features --features rendering`
adds image export without the terminal UI. A successful portable-core check does not
certify a supported Linux application release.

## Focused development checks

`cargo xtask test` runs both feature configurations, Clippy and a development build.
For a small change, select the affected targets:

```sh
cargo xtask test --lib --filter collapsed_panels
cargo xtask test --test tui --filter real_pty_collapses_panels
cargo xtask test --test user_config --lint
cargo xtask test --core --lib --filter config::
```

`--lib` and repeatable `--test NAME` select targets. `--filter TEXT` applies to every
selected target; run separate commands when their filters differ. A selected target
that executes zero tests fails, including a misspelled filter or a selection consisting
only of ignored tests. These focused commands stop at the first failure. `--lint` checks
only the selected targets. Without `--lib` or `--test`, the full check set runs.

Both full and focused checks isolate `LAZYPENCIL_CONFIG_DIR` and prepare the native test helper. An explicit
`LAZYPENCIL_TEST_HELPER` can reuse an already prepared executable. No test changes the
user's real configuration. Keep target directories stable across iterations. Limit local
Cargo jobs to two and run only one build at a time across active worktrees. Heavy or cold
Skia builds and broad suites belong on hosted runners; focused checks can use a warm
local build when appropriate.

For wording, spacing and colors, start with the affected TUI behavior. Add the relevant
PTY case when layout, focus or input changes. Shared rendering, dependencies, build
recipes and regressions discovered outside that scope justify broader verification.
Finish the implementation before the final check pass. After another edit, repeat the
checks affected by that edit, rather than starting every unrelated suite again.

## Pull requests and integration

Run `bash scripts/check-before-push.sh` while editing, or pass a commit such as
`HEAD` to check the committed snapshot. It checks application and tool formatting,
Rust notice bundles, reviewed Skia wrapper sources, and the embedded shader Wasm
against its source files without a native build. When `cargo-deny` is on `PATH`,
it also runs the CI dependency audit on all three lockfiles. This needs network
access to refresh the advisory database. CI always requires the audit on full
and tools runs.
In a checkout with no existing hook configuration, enable the automatic check
for pushes to `main` with `git config --local core.hooksPath .githooks`.

CI selects checks from the PR's tested changes or from the last successfully
verified ancestor of a `main` push. An unpublished release version on `main`, or
an explicit full-verification run, uses the complete graph.

| Contract | Changes | Required work |
| --- | --- | --- |
| docs | Repository Markdown prose and fixture README files | Plan and whitespace validation |
| tools | Independent developer-tool inputs | Tool tests, lint and dependency policy on Linux |
| tools | Release preparation PR with only the application version, release notes and matching notice updates | Tool tests, dependency policy and notice verification on Linux |
| focused | Known presentation/key paths, including input, saved conversations and document UI | Library/TUI/agent/configuration/history checks on Mac |
| focused | Portable ACP client and adapter settings | Core library, agent, history, MCP and adapter configuration checks on Linux |
| focused | Runtime installation and downloads | Core library and runtime consumer checks on Linux |
| focused | Embedded design guidance | Core guidance checks on Linux |
| full | Rendering, dependencies, build/CI/distribution inputs, unknown or mixed changes | Complete verification |

Markdown embedded through `include_str!` is a compiler input, not documentation-only
prose. Shared rendering, native code, dependencies, manifests and mixed/unknown
paths require complete verification. New focused paths need an explicit consumer
mapping. The planner reports its choice as `verification` and `verification_reason`.

The final **Verification** job checks every required job and publishes a JSON
assessment in `verification-contract-SHA-attempt-N`. Inspect that report and failed
logs before retrying. A focused success covers its selected checks; the complete
route also publishes **Verified source artifact** after source/provenance gates.
Use **Verification** for branch protection so intentional skips outside a selected
contract do not block a PR.

Native dependency and application caches are tied to their build inputs, compiler
and SDK. A version-only bump preserves the dependency cache key. The application
cache still binds the complete manifests, and Cargo checks restored outputs for
freshness. Full verification builds the executable catalogue once and passes it to
normal, pixel, runtime and terminal consumers. The macOS core checks and Clippy run
on a separate runner in parallel with that build.

## Observe one existing CI run

Reuse the same run for the same source and inputs. Watch it with:

```sh
cargo xtask ci watch --run RUN_ID --head FULL_COMMIT_SHA
```

The command verifies the run ID and source identity before invoking one
`gh run watch --exit-status --interval 30 --compact`. GitHub CLI watches progress without redispatching the workflow. A failed/cancelled
run or observation failure returns a failure. It never redispatches or cancels CI.
For PR runs, pass the run's `headSha` reported by GitHub CLI; the PR head,
synthetic merge commit and local HEAD can differ.

Inspect failed job logs after the result is known. A temporary observation failure is
not evidence that a run stopped: reconnect to that same run instead of starting another.
Starting full CI after focused success needs a concrete change-related reason or a
requested integration/release outcome.

## Optimized functional verification

Use the faster application compiler settings when functional verification needs an
optimized executable:

```sh
cargo xtask verify-release
```

This overrides only the application's release codegen units to 16. Dependencies, native
libraries, ThinLTO and the shared target directory keep their existing settings. The
output is still `release/lazypencil` under the configured target directory. Only the
application compiler settings change; Cargo reuses cached outputs when available.

Use the default CGU1 release build for installation, distribution and final performance
acceptance. The CI release lane, candidate packaging and final measurements share that
compact recipe. Rebuild with the command below after functional verification before
installing or distributing the executable. A successful CGU16 check is not final
performance acceptance for the CGU1 executable.

## Local executable updates

Batch visual adjustments while using a development executable. When a local installation
is requested, complete edits and related checks, then build the final state once:

```sh
cargo build --locked --release --bin lazypencil
```

Replace the installed executable only with that final release build. Intermediate edits
do not each need another installation or distribution archive. Keep build and install
status separate in the result so the user knows which executable they are running.

The release profile remains optimized for the product. An unoptimized debug executable
can make previews appear slow and is not a substitute for release performance validation.
Use [performance measurements](performance.md) when evaluating optimized output.

## Test fixtures and documentation

Use original, redistributable inputs and independent expected values for regression
fixtures. Renderer output is not its own expected-value oracle. Do not add proprietary
Pencil exports, extracted prompts/skills, credentials, or user documents to fixtures.
Third-party archives/fonts retain their exact upstream notices and pinned provenance.
See the [render corpus](../tests/fixtures/render-corpus/README.md) and
[font fixtures](../tests/fixtures/fonts/README.md).

Keep reusable fixtures, user/developer references, release notes and required
license/provenance materials in the repository. Store per-run measurements and
audit output in temporary directories or CI artifacts.

### Write documentation

Start each page with its reader's task and a usable first step. Put prerequisites
where they are needed: installation conditions beside installation, terminal options
beside the workspace, and advanced settings in their reference. Keep commands
complete and verify them against the current CLI or MCP schema.

Describe limits through their effect and remedy. Keep implementation algorithms,
test machinery and benchmark methodology in developer references. Avoid local-machine
validation stories, repeated disclaimers and version branches that no longer help a
current user. Update links and examples together when changing a workflow.

## Distribution and build provenance

Source archives require a clean checkout; `--allow-dirty` explicitly creates a development
snapshot. The independent packager verifies membership, file hashes/modes, local Cargo
patches, path boundaries, and source identity:

```sh
cargo xtask dist source --output /tmp/lazypencil-source.tar.gz
cargo xtask dist verify-source /tmp/lazypencil-source.tar.gz --extract /tmp/lazypencil-source
cargo xtask dist binary --executable /build/release/lazypencil \
  --source-archive /build/native-source.tar.gz --evidence /build/release-evidence \
  --output /tmp/lazypencil-candidate.tar.gz
cargo xtask dist verify-binary /tmp/lazypencil-candidate.tar.gz --extract /tmp/lazypencil-install
```

Binary packages retain the matching source, executable, release declaration, original
notices, corresponding-source materials, and manifest. The
[release-evidence workflow](../.github/workflows/release-evidence.yml) gathers actual
build/linkage inputs, packages the candidate, and smokes it with build trees hidden.
`release_ready` describes the declared supported build/evidence conditions; it does not
replace signature verification or imply Apple code signing/notarization.

### Verify a downloaded release

Verify the archive against its reviewed release tag and source commit. Replace
`VERSION` and `EXPECTED_COMMIT_SHA` with the release version and tagged commit:

```sh
gh attestation verify /path/to/lazypencil-candidate.tar.gz \
  --repo EkeMinusYou/lazypencil \
  --signer-workflow EkeMinusYou/lazypencil/.github/workflows/release-evidence.yml \
  --source-digest EXPECTED_COMMIT_SHA --signer-digest EXPECTED_COMMIT_SHA \
  --source-ref refs/tags/vVERSION --deny-self-hosted-runners
```

For an unpublished candidate built on main, use `--source-ref refs/heads/main`.
For source archives select `.github/workflows/ci.yml` as signer workflow. Match the
archive's actual source/ref and review them independently; an arbitrary successful
workflow or a matching filename is insufficient. Keep verification/install/publish
completion separate. CI artifact retention is finite.

### Signed releases and the dedicated Homebrew tap

The `release-evidence.yml` workflow normally only verifies a candidate. Its optional
`publish_release` input signs and notarizes a tagged macOS Apple Silicon release,
publishes its archive, and updates
[`EkeMinusYou/homebrew-lazypencil`](https://github.com/EkeMinusYou/homebrew-lazypencil).
The tap is independent of other applications. It retains the complete archive in
Homebrew's Caskroom, including corresponding sources, notices, and build evidence.

Configure these **repository Actions secrets** in `EkeMinusYou/lazypencil`:

| Secret | Value |
| --- | --- |
| `DEVELOPER_ID_P12_BASE64` | Base64 of the Developer ID Application certificate **and its private key**, exported together as a password-protected `.p12` |
| `DEVELOPER_ID_P12_PASSWORD` | Password protecting that `.p12` |
| `APPLE_APP_SPECIFIC_PASSWORD` | App-specific password generated for notarization in the signing account's Apple Account; never the primary account password |
| `RELEASER_PRIVATE_KEY` | PEM private key for the shared Homebrew release GitHub App |

Configure these **repository Actions variables**:

| Variable | Value |
| --- | --- |
| `APPLE_TEAM_ID` | Team ID associated with the Developer ID certificate |
| `APPLE_ID` | Apple Account email associated with the signing team |
| `RELEASER_APP_ID` | ID of the shared Homebrew release GitHub App |

In Keychain Access, select **My Certificates**, find the Developer ID Application
certificate, and export it with its associated private key in `.p12` format. Exporting
the downloaded `.cer` alone does not include the private key. Store the exported file
and its password outside the repository. For example, upload files directly to secrets
without printing their contents:

```sh
base64 -i /private/path/developer-id.p12 | gh secret set DEVELOPER_ID_P12_BASE64 --repo EkeMinusYou/lazypencil
gh secret set DEVELOPER_ID_P12_PASSWORD --repo EkeMinusYou/lazypencil
gh secret set APPLE_APP_SPECIFIC_PASSWORD --repo EkeMinusYou/lazypencil
gh secret set RELEASER_PRIVATE_KEY --repo EkeMinusYou/lazypencil < /private/path/releaser.private-key.pem
```

See [GitHub's certificate import guide](https://docs.github.com/en/actions/how-tos/deploy/deploy-to-third-party-platforms/sign-xcode-applications)
and [Apple's notarization workflow](https://developer.apple.com/documentation/security/customizing-the-notarization-workflow).
Generate the app-specific password under **Sign-In and Security → App-Specific
Passwords** at [account.apple.com](https://account.apple.com/). App Store Connect
API keys are not used. Notarization credentials are validated and stored in a temporary
runner keychain for that step, then removed on exit, including failure paths.
The build job imports the certificate into a temporary keychain and removes the keychain
and credential files after signing. The public CLI does not require an App Store
provisioning profile. GitHub publication and tap updates run in separate jobs with
separate credentials.

To publish a **new** version:

1. Update `Cargo.toml`, the application entry in `Cargo.lock`, `resources/release.json`,
   and release notes together. Regenerate `resources/licenses/rust` with the Rust
   notice collector after changing the package identity, then verify the bundle
   using the commands in [licenses](#licenses-and-third-party-inputs).
   Merge the reviewed commit to `main` and wait for its full push CI run to succeed.
   Publication checks that this run completed the verified source job for the same
   commit. It also reuses exact, verified macOS tool and mapped application outputs
   when available.
2. Create and push an immutable `vVERSION` tag at that exact commit. The version must
   match `resources/release.json`. Do not reuse an existing published tag.
3. Run **Release build evidence** on that tag with `os=macos-26` and
   `publish_release=true`. Enable any additional terminal/performance acceptance
   required for that release. Leave `publish_release=false` for ordinary verification.
4. The workflow signs the executable with hardened runtime and a secure timestamp,
   collects hashes/evidence from those signed bytes, verifies the complete package,
   waits for notarization to report `Accepted`, and attests the final archive. It then
   uploads the archive, notarization receipt, provenance bundle, and checksums to a
   draft Release before publishing it and updating `Casks/lazypencil.rb` in the tap.

Raw CLI executables and `.tar.gz` archives cannot have notarization tickets stapled to
them. Gatekeeper obtains their tickets online. The separate notarization receipt
includes the exact signed executable's SHA-256, which is checked against the packaged
binary before publication; it is not a substitute for Apple/GitHub verification.

The workflow never replaces an existing release or downgrades the tap. If upload fails,
inspect and explicitly remove the incomplete draft before retrying publication. If
publication succeeds but the tap update fails, fix the tap token and re-run only the
failed job so that the published binaries remain unchanged. Rotate the certificate and
API credentials before expiration; renewals retain the same secret/variable names.

Install or update from the tap:

```sh
brew install --cask ekeminusyou/lazypencil/lazypencil
brew upgrade --cask lazypencil
```

## Licenses and third-party inputs

Application code and original project documentation use [MIT](../LICENSE). Bundled
fonts/icons, native dependencies, the toolchain, and separately installed runtimes keep
their own licenses. Preserve original notices, copyright, asset provenance, and applicable
corresponding-source materials when redistributing. Do not delete generated notice
inventories as if they were transient task reports.

The application [Rust inventory](../resources/licenses/rust/index.json), tool
[inventory](../xtask/notices/index.json), pinned asset catalogues, and reviewed native
input policies are separate. Verify changes using their maintained collectors:

```sh
cargo xtask notices rust verify
cargo xtask notices rust verify --root xtask --bundle xtask/notices
cargo fetch --locked
cargo xtask notices rust verify --cargo-home /path/to/cargo-home
cargo deny --all-features --locked check licenses sources advisories
```

To regenerate the Rust bundle, collect into a new output directory:

```sh
lazypencil_notices_dir=$(mktemp -d)
cargo xtask notices rust collect --upstream resources/licenses/rust/upstream.json \
  --output "$lazypencil_notices_dir/rust"
```

The output directory must not already exist. Review the generated bundle against
`resources/licenses/rust`, replace the checked-in bundle, and run verification.
Collection reads checksum-verified original archives and reviewed upstream sources.
Dependency updates must include the matching source pins and inventories.
Source-dependent native, toolchain and link-map evidence is checked by the release
workflow. See [icons](icons.md), [fonts](fonts.md) and [runtimes](runtimes.md) for
asset-specific terms.

## State ownership boundaries

MCP uses a connection dispatcher (`mcp/workspace.rs`), document owners
(`mcp/actor.rs`), and shared resource leases (`mcp/resources.rs`). The dispatcher owns
paths, grants and discovery; a document owner alone creates, uses and drops native
layout/text objects. Queue admission and execution capacity are independent of retained
payload and persistent runtime capacity. Keep network preparation outside save locks,
then recheck captured inputs during transaction publication. Do not mark native Skia
paragraphs `Send` to move caches between threads.

Conversation transcript I/O lives in `conversation/transcript.rs`; durable completion
and draft consumption live in `conversation/completion.rs`. Property source edits live
in `document/properties.rs`. CI contract assessment and its human-readable evidence
share `xtask/src/ci/verification/outcome.rs`. Extend these boundaries when changing the
corresponding behavior rather than duplicating their policy in callers.
