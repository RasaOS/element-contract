# RasaOS Element Contract

Public mirror of the authoritative contract every RasaOS Element repo
must follow. The source of truth lives in the (private) RasaOS canon at
`canon/v<version>/elements/ELEMENT_CONTRACT.md`; this repo exists so
Element authors can pull the contract by URL without canon access.

## Current version

**Contract v1.3.0** — adds `tenant` as the 8th Element kind (SA-018 absorbed into canon v1.3.0), 2026-05-24. Eight kinds total: `domain | orchestrator | module | core | kernel | frontend | recipe | tenant`. Tenants are deployment-level Elements holding the user's working data; mount at `/rasa/app/` per Two-Repo Fusion; declare composition via `requires.elements[]`. Customer-owned data; canon ships the kind, not the content. See §2 + §What-changed-v1.3.0 in the contract.

See [`ELEMENT_CONTRACT.md`](ELEMENT_CONTRACT.md) for the full text.

## How to pull

**Pinned to a specific version (recommended for production use):**

```sh
# v1.6.0 (latest stable):
curl -O https://raw.githubusercontent.com/RasaOS/element-contract/v1.6.0/ELEMENT_CONTRACT.md

# v1.2.0 (prior — also valid; v1.3 is backwards-compatible):
curl -O https://raw.githubusercontent.com/RasaOS/element-contract/v1.2.0/ELEMENT_CONTRACT.md

# v1.1.0 (prior — also valid):
curl -O https://raw.githubusercontent.com/RasaOS/element-contract/v1.1.0/ELEMENT_CONTRACT.md

# v1.0.0 (prior — also valid):
curl -O https://raw.githubusercontent.com/RasaOS/element-contract/v1.0.0/ELEMENT_CONTRACT.md
```

**Via the helper script** (handles version verification + safer
write-out than `curl -O`):

```sh
# Fetch the helper:
curl -O https://raw.githubusercontent.com/RasaOS/element-contract/main/bin/pull-contract
chmod +x pull-contract

# Use it:
./pull-contract v1.6.0                       # latest stable to ./ELEMENT_CONTRACT.md
./pull-contract v1.2.0 /tmp/contract-v1.2.md # specific version + path
./pull-contract                              # latest (main) to ./ELEMENT_CONTRACT.md
```

**Always-latest (for inspection only — never pin to `main`):**

```sh
curl -O https://raw.githubusercontent.com/RasaOS/element-contract/main/ELEMENT_CONTRACT.md
```

## How to declare conformance in an Element

In your Element's `rasa.json`, set `contract_version` to the version
you conform to:

```json
{
  "$schema": "https://rasa-os.github.io/schema/rasa.schema.v1.json",
  "contract_version": "1.0.0",
  "name": "rasa.<kind>.<name>",
  "version": "0.1.0",
  "kind": "<kind>"
}
```

`contract_version` answers "which Element-format spec does this
Element conform to?" — distinct from `version`, which is the
Element's own project semver. A `domain-code` at `version: "0.41.0"`
may conform to `contract_version: "1.0.0"`; both numbers evolve
independently.

## Versions

| Tag | Released | Summary |
|---|---|---|
| `v1.6.0` | 2026-12-11 | Connections: `pack.json#connections[]`, capability registry (§15), SA-031 `connection.json` gains `type: local` + `placement` (§16), §13a trust for adapters reading personal data. Backwards-compatible. |
| `v1.5.0` | 2026-12-11 | Adds `plugin` as the 9th Element kind (adds to what the agentic loop can do; installs beside any brain; ships executables), trust/review rules for executables (§13), `pack.json` (§14). No 1.4.0 was published. Backwards-compatible. |
| `v1.3.0` | 2026-05-24 | Adds `tenant` as the 8th Element kind (canon SA-018 absorbed). Eight kinds total: domain, orchestrator, module, core, kernel, frontend, recipe, tenant. Tenants are deployment-level Elements holding the user's working data; mount at `/rasa/app/` per Two-Repo Fusion; declare composition via `requires.elements[]`. Dual-form naming for tenants (`rasa.tenant.*` first-party rare, `<publisher>.tenant.*` customer typical). §8a Pattern 3 renamed pull(Project)→pull(Tenant). Backwards-compatible — v1.2.0 / v1.1.0 / v1.0.0 Elements remain valid. |
| `v1.2.0` | 2026-05-23 | Reflects 10 absorbed canon v1.2.0 amendments (engines bundle + Element distribution + RasaConsole repositioning). Adds `provides.engines` + `provides.default_engine` optional rasa.json fields; notes install postures (multi-instance Element model), trust model (TOFU + warn-and-confirm), skill router suffix deprecation. Plus in-place install-vs-pull vocabulary lock (§8a + Brand Kit §XI). Backwards-compatible — v1.1.0 + v1.0.0 Elements remain valid. |
| `v1.1.0` | 2026-05-22 | Adds `recipe` as the 7th Element kind (canon TASK-122 absorbed). Backwards-compatible — v1.0.0 Elements remain valid. |
| `v1.0.0` | 2026-05-22 | Initial contract. Six kinds, three name forms, required files, rasa.json schema (required + optional), install policies, vocabulary lock, validation gate, versioning discipline, authoring checklist, public mirror flow. |

## Publish flow (for canon maintainers only)

When the contract bumps in canon:

1. Author the change in the current working canon version's
   elements folder: `~/rAI/rasa-os/canon/v<version>/elements/ELEMENT_CONTRACT.md`,
   bumping the `Contract Version` line.
2. Append a `canon/v<version>/canon/CHANGELOG.md` entry.
3. Copy the updated file here: `cp ../canon/v<version>/elements/ELEMENT_CONTRACT.md
   ./ELEMENT_CONTRACT.md`.
4. Update this README's "Current version" and Versions table.
5. Commit with message `Contract vX.Y.Z — <one-line-summary>`.
6. Tag: `git tag vX.Y.Z` and `git push --tags`.

## License

Same as the surrounding RasaOS canon — see the canon `LICENSE` (when
published).

## What's NOT in this repo

- The full canon document set (private, in RasaOS/canon)
- The JSON Schema for `rasa.json` (separate work, Phase 7)
- Reference Element implementations (see RasaOS/domain-code,
  RasaOS/domain-legal as examples — also private for now)
