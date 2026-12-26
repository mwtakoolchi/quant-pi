# Quant Pi

This is the Pi fork for [Quant Agent](https://github.com/mwtakoolchi/quant_agent).
The `quant/v1.12.0` branch merges [upstream v1.12.0](https://github.com/earendil-works/pi/releases/tag/v1.12.0)
(`145f6b3a1f9239e82e587ad60a17290227ae1b55`) into the Quant v1.11.0 SDK.
Upstream's MIT license and attribution remain in place. Package names stay unchanged so the SDK
dependency graph can be consumed as one coherent artifact set.

The fork owns terminal/session SDK customizations. Quant Agent owns account
selection, research tools, local service adapters and the `qagent` launcher.
`quant-daemon` remains the Rust trading authority. The supported product entry
point is Quant Agent's `qagent`, not the upstream coding CLI bundled in the SDK.
There is no separate exchange client or order path in this fork.

The first customization sets the product name, terminal title and default state
namespace. Quant Agent supplies its own explicit tools, model transport and
private session directory through the SDK. Project tools run inside the
product's workspace sandbox. The product disables ambient extensions,
host shell execution, telemetry, cache warming and automatic provider retries.
Quant registers its research tools directly at session creation. It does not
rely on codemode discovering tools from late `tool_call` handlers. Keep research
preflight and trading permissions in Quant Agent's own services when merging Pi.

## Upstream updates

Keep `origin` pointing to `mwtakoolchi/quant-pi` and `upstream` pointing to
`earendil-works/pi`. Pin a released upstream tag; `main` can contain unreleased
changes. Do not update an installed product directly from a moving branch.

For a new release, fetch upstream tags and create a candidate branch from the
current Quant integration branch, then merge the selected release tag. Resolve
and review the small customization delta. Read API/provider changes, regenerate
the dependency lock if required with install hooks disabled, then run the checks below.

For v1.12.0, use Node 26.15.1 for the full monorepo check including Roam.
The SDK uses the catalog pinned by the release in `nix/model-catalog.json`.
Verify its SHA-256 before hydrating the provider data. Build all JavaScript
and declarations locally. Keep the fork's coding-agent pin for minimatch
11.0.19. Upstream now pins [semver 7.8.6](https://github.com/advisories/GHSA-rfgr-cjwv-66j6)
in both coding-agent and Roam. Regenerate the installer lock whenever these
SDK dependencies change.

```sh
set -eu
npm ci --ignore-scripts
scratch=$(mktemp -d)
trap 'rm -rf -- "$scratch"' EXIT
revision=$(node -p 'require("./nix/model-catalog.json").revision')
curl -qfsS --proto '=https' -o "$scratch/catalog.json" \
  "https://pi.dev/api/models/revisions/${revision}?types=chat,image,classifier"
echo "${revision#sha256-}  $scratch/catalog.json" | sha256sum --check
node packages/ai/scripts/hydrate-model-catalog.ts "$scratch/catalog.json"
npm run check:model-data
npm run build:offline
CI=1 npm run check
node --test scripts/declaration-json-imports.test.mjs scripts/package-artifacts.test.mjs
cd packages/coding-agent
node ../../node_modules/vitest/dist/cli.js --run test/quant-identity.test.ts test/config.test.ts
cd ../ai
node ../../node_modules/vitest/dist/cli.js --run test/supports-xhigh.test.ts
cd ../..
node scripts/pack-packages.mjs --offline-model-data --out .artifacts/quant-packages
```

Run package tests from their package directory as required by `AGENTS.md`.
For future tags check the pinned public model catalog against the typed
tests first. Use the same verified provider data in both builds.
Preserve the reviewed tarball cohort for exact restoration.
The pack command copies the reviewed source into a private temporary snapshot,
checks its bytes, then cleans and rebuilds that snapshot before packing. It
does not overwrite the checkout's dist or run install hooks. Manifest v2 binds
the build mode and source digest. `--skip-build` is diagnostic only: it marks
artifacts source-unbound, and Quant Agent refuses to adopt or hydrate them.

Quant Agent must consume the complete required Pi package cohort from this
artifact set and record both source and tarball hashes. Its account transports,
tool routing, session restore, cancellation, unknown-result handling and actual
terminal startup/exit tests must pass before selecting the new product package.
Exchange validation is separate. A Pi upgrade must leave stopped trading
services stopped and keep active recording workers running. Retire the
previous installation after verification, preserving frozen research inputs.

Do not commit `node_modules`, `dist`, tarballs, sessions, local account files or
provider credentials. Remove temporary build outputs after consumer acceptance;
keep selected product packages and the source/artifact receipts needed to
reproduce them.
