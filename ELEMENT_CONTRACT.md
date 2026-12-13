# RasaOS Element Contract

**Contract Version:** 1.6.0
**Effective:** 2026-12-11
**Canon Version:** 1.4.0 (IN PROGRESS — see canon CHANGELOG)
**Status:** Authoritative for every Element repo

## What changed in v1.6.0

Connections: a plugin can give the kernel a live connection to a service.
Tenant ADR `2026-12-11-connections-are-plugins`; galt ADR 0087.

- **`pack.json#connections[]`** (§14): name, `provides`, `type`
  `local|mcp|rest`, `placement`, `config` with secret *names*, `setup`,
  `health`.
- **Capability registry** (§15): named capabilities (`mail`, `calendar`,
  `messages`, `contacts`, `reminders`) with versioned operation schemas
  and a `safe` flag per operation. Plugins are providers.
- **SA-031 `connection.json`** gains `type: local` and `placement` (§16).
  SA-031 already defines `rest` and `mcp`; those are unchanged.
- **§13 trust additions** for adapters that read personal data (§13a).

**Status caveat:** SA-031 is still `triage` in canon (not graduated). §16
amends its `connection.json` ahead of canon, so where this contract and
SA-031 differ on a `rest` or `mcp` field, SA-031 wins; §16 is authoritative
only for `local` and `placement`.

**Follow-ups owed:** schema (`pack.json` connections shape, registry file
format), validators, and a canon SA-031 update. Conformance checks for
providers belong to `rasa.plugin.connections`.

Backwards-compatible: nothing in 1.5.0 changes.

## What changed in v1.5.0

- **`plugin` is the 9th Element kind.** A plugin adds to what the agentic
  loop can do: skills, a CLI on PATH, hooks, MCP servers. A `module` adds
  to what a brain knows. A plugin installs beside **any** brain kind
  (`domain`, `core`, `orchestrator`, `tenant`), is pinned through
  `requires.elements[]` and the lock with `role: plugin`, and ships
  executable code. See §2, §3, §13 and §14.
- **Trust and review rules for an Element that ships executables** (§13).
- **`pack.json` beside `rasa.json`** (§14): CLI verbs with output versions,
  per-skill host requirements, build targets `claude-code` / `kernel` /
  `agents-md` / `mcp`.
- The first plugin is `rasa.plugin.orchestration` (repo
  `RasaOS/plugin-orchestration`); `rasa.domain.code` stays without it.
  Tenant ADR `2026-12-11-plugin-element-kind`; galt ADR 0086.
- **Version note:** no 1.4.0 contract was ever published to this repo
  (canon 1.4.0 is still in progress, v1.3.0 is the last tag). 1.5.0 follows
  the number the dispatch named; the 1.3.0 → 1.5.0 gap is intentional and
  carries no unpublished 1.4.0 content.

**Follow-ups owed (not part of this document change):**

1. `rasa.schema.v1.json`: add `plugin` to the `kind` enum and to the name
   pattern (that pattern today also omits `orchestrator`, which is a
   separate pre-existing drift), and add an optional `pack.json` schema.
2. Validators: `schema/bin/validate` and every `bin/check-manifest` accept
   the kind, and check §13/§14 rules (pack.json present, permissions
   declared, no `content/`-only assumptions).
3. `/sync` and `/promote` (`rasa.tenant.core`): treat a plugin's
   executables as install-with-approval (§13), never auto-pull them.
4. Repo and README: tag `v1.5.0`, update the README version table.

Backwards-compatible: Elements declaring `contract_version` 1.0.0–1.3.0
remain valid. Only `plugin`-kind Elements must declare `"1.5.0"`.

## What changed in v1.3.0

Reflects two amendments absorbed in canon v1.3.0:

- **SA-018 — `tenant` is the 8th Element kind.** Adds `tenant` to
  the `ElementKindSchema` enum. Tenants are deployment-level
  Elements holding the user's working data; declare composition via
  `requires.elements[]`; mount at `/rasa/app/` per Two-Repo Fusion
  (doc 05 SA-004). Customer-owned data; canon ships the kind, not
  the content. Dual naming form: `rasa.tenant.<id>` (first-party,
  rare) vs `<publisher>.tenant.<id>` (customer-owned, typical). See
  Spec Part X §52 + ELEMENT_CONTRACT §2.
- **SA-019 — Working-copy holding folder + promote sync.** Every
  pulled domain Element in a customer tenant gets TWO paths: visible
  at `<cwd>/elements/<name>/` (user-facing, committed to tenant git)
  and holding at `<cwd>/.rasa/holding/<name>/` (substrate-internal,
  gitignored). Sync flow = pull holding → diff vs visible →
  user-driven promote of selected changes into visible. Amends
  SA-015 MI-002's project-embedded path (drops the hidden `.rasa/`
  prefix on the visible side; the new path is `<cwd>/elements/`).
  New vocabulary: **holding folder**, **promote** (verb), **smart
  merge** / **smart sync**. See Spec Part X §53 + doc 05 §Smart-Merge
  Sync + ELEMENT_CONTRACT §8a (updated).

Backwards-compatible — existing Elements at `contract_version:
"1.2.0"`, `"1.1.0"`, or `"1.0.0"` remain valid. Only tenant-kind
Elements need to declare `contract_version: "1.3.0"`. Other Elements
MAY upgrade their declaration but aren't required to.

**Path supersession note (SA-019 WC-005):** SA-015 v1.2.0 documented
the project-embedded posture path as `<cwd>/.rasa/elements/<name>/`.
SA-019 supersedes this to `<cwd>/elements/<name>/` (visible, not
hidden). The `.rasa/` hidden prefix is now reserved for
substrate-internal state (holding folders, lockfile caches). Other
SA-015 locks (union semantics, project-wins, scope-routing) hold
unchanged.

## What changed in v1.2.0

Reflects the 10 amendments absorbed in canon v1.2.0 (engines bundle
+ Element distribution + RasaConsole repositioning):

- **`provides.engines`** (optional array of strings) — declares which
  engines this Element supports. Absence = engine-agnostic. (SA-008)
- **`provides.default_engine`** (optional string) — Element's preferred
  engine when caller doesn't specify. Must be a member of
  `provides.engines` if both set. (SA-008)
- **Pull postures** — Elements may be pulled into the kernel from a
  kernel-wide location (`/rasa/modules/<name>/`) or from a
  project-embedded location (`<cwd>/.rasa/elements/<name>/` per
  v1.2; superseded to `<cwd>/elements/<name>/` per SA-019 WC-005
  in v1.3). Project-embedded wins on name collision. (SA-015
  multi-instance). See §8a for the install-vs-pull vocabulary
  distinction.
- **Trust model** — at v1.2 every Element hits the unsigned/TOFU path
  on pull (signing infrastructure ships v2 alongside Phase 9 auth).
  Operators see one prompt on first pull per `(name, url)`; TOFU
  persists the decision. (SA-016)
- **Skill router** — Element skills register under their natural name
  only. The legacy `<skill>.<engine>` suffix pattern is deprecated;
  shim accepts it through v2.0 with a `deprecation_warnings` signal
  on the result. (SA-010)

Backwards-compatible — existing Elements at `contract_version: "1.1.0"`
or `"1.0.0"` remain valid; they MAY upgrade to `contract_version: "1.2.0"`
at their next commit but are not required to. Elements wishing to
declare engine support, opt into multi-instance pull postures, or
participate in the trust model should bump their declaration.

**Vocabulary note (v1.2 clarification):** the canon now distinguishes
**install** (Pattern 1: `bin/init` copies an Element's `content/`
into a consumer's `.claude/` as toolkit source — see §7) from **pull**
(Pattern 2: the kernel ingests an Element as a mounted runtime
surface at `/rasa/modules/<name>/`; or Pattern 3: the kernel ingests
the user's working Project at `/rasa/app/` per the Two-Repo Fusion
Model in canon doc 05). Both "pull" patterns are kernel-side
ingestion; both "install" is a copy-into-consumer-source operation.
See §8a for the full table.

## What changed in v1.1.0

Added `recipe` as the 7th Element kind (canon Spec §6, TASK-122
absorbed). Recipes are now Elements with the same
install/trust/dependency pipeline as any other Element.
Backwards-compatible — existing Elements at `contract_version: "1.0.0"`
remain valid; they MAY upgrade to `contract_version: "1.1.0"` at their
next commit but are not required to.

> What every Element MUST be, do, and not do. The condensed read.
> Canon Spec §5–§6 is the spec; this is the contract authors follow.
> When they disagree, **Spec wins** and this contract gets corrected.

---

## §1 — What is an Element

An **Element** is any artifact in the RasaOS system. Every domain,
orchestrator, module, kernel, frontend, and core is an Element. One
Element = one folder (or one image, for kernel/frontend) = one
GitHub repo under the `RasaOS` org.

Every Element MUST conform to this contract. No exceptions for
"alpha" or "internal" Elements — alpha just means a low version
number, not relaxed rules.

---

## §2 — The nine valid kinds

Canon Spec §6 (v1.5+). The `kind` field in every `rasa.json` is
exactly one of:

| Kind | Tier | Distribution | What it is |
|---|---|---|---|
| `domain` | L1 | Folder | Portable foundation for a vertical (`rasa.domain.code`, `rasa.domain.legal`). |
| `orchestrator` | L1 | Folder | Macro coordination across instances within a domain or across siblings in a workspace. |
| `module` | L1 | Folder | A focused capability that extends a domain or orchestrator. Mountable into one or more parents. Replaces the legacy "skill" kind. |
| `core` | L1 | Folder | The shared L1 foundation every vertical depends on. |
| `kernel` | L2 | Image | The execution substrate (`rasa.kernel`). One per deployment. |
| `frontend` | L4 | Image | Vertical-specific UI surfaces (`rasa.frontend.legalos`, etc.). |
| `recipe` | L4 | Folder | **(v1.1+)** A composition declaration naming a kernel + frontend + Element list + theme. Resolved by the Gateway at install time to produce a Vertical. Same pull/trust/dependency pipeline as any other Element. The composition JSON lives in the Recipe Element's `content/`. Examples: `recipe-legalos`, `recipe-healthos`. |
| `tenant` | L4 | Folder | **(v1.3+)** A deployment-level Element. Holds the user's working data; declares which other Elements get pulled into the deployment via `requires.elements[]`. Mounts at `/rasa/app/` per Two-Repo Fusion (doc 05 SA-004). Customer-owned data; canon ships the kind, not the content. Typically has no `content/` or `seed/` — pure deployment surface. Examples: `rasa.tenant.rasaos` (the canon-author workspace tenant), `com.anders-law.tenant.firm` (a law firm's LegalOS tenant). |
| `plugin` | L1 | Folder | **(v1.5+)** Adds to what the agentic loop can do: skills, a CLI on PATH, hooks, MCP servers. Where a `module` adds to what a brain knows, a plugin adds capability. Installs beside **any** brain kind (`domain`, `core`, `orchestrator`, `tenant`); pinned through `requires.elements[]` and the lock with `role: plugin`; **ships executable code**, so §13 applies. Carries a `pack.json` (§14). Example: `rasa.plugin.orchestration`. |

There is no `skill`, no `vertical`, no `kit`, no `project-repo` kind.
The nine above are the entire set.

---

## §3 — Naming (three forms, one identity)

Canon Brand Kit §3. Every Element has three name forms:

| Form | Pattern | Example | Used in |
|---|---|---|---|
| **Dotted logical** | `rasa.<kind>.<name>` (first-party; plugins: `rasa.plugin.<name>`) OR `<publisher>.<kind>.<name>` for `tenant` kind (customer-owned, v1.3+) | `rasa.domain.code`, `com.anders-law.tenant.firm` | `rasa.json#name`, all config refs |
| **Repo / folder** | `<kind>-<name>` (no `rasa-` prefix for first-party) | `domain-code`, `plugin-orchestration`, `rasa-tenant` (the canon-author workspace tenant, exception to the no-prefix rule since "tenant" alone is ambiguous) | GitHub repo, local folder |
| **Display** | "RasaOS \<Kind\> · \<Name\>" | "RasaOS Domain · Code", "RasaOS Tenant · Workspace", "RasaOS Plugin · Orchestration" | Human-facing text, READMEs, marketing |

The dotted logical name MUST match the regex (v1.5+):

```
^rasa\.(domain|orchestrator|module|core|kernel|frontend|recipe|tenant|plugin)\..+$
```

…OR be exactly `rasa.core` / `rasa.kernel` (the two singletons).

Tenant-kind Elements (v1.3+) MAY ALSO use a publisher-prefixed form,
since tenants are usually customer-owned, not Raico-published:

```
^[a-z][a-z0-9-]*\.tenant\..+$
```

Example: `com.anders-law.tenant.firm`. First-party canon-author tenants
use the `rasa.tenant.<id>` form (rare — only the canon-author workspace
tenant `rasa.tenant.rasaos`).

---

## §4 — Required files at Element root

| File | Required? | Purpose |
|---|---|---|
| `rasa.json` | **Yes** (canon Spec §6) | The Connection Contract — Element's machine-readable identity + install protocol. |
| `VERSION` | **Yes** (workspace convention) | Single-line semver. Mirrors `rasa.json#version`. |
| `README.md` | **Yes** (workspace convention) | Human description. First thing a reader looks at. |
| `CLAUDE.md` | **Yes** (workspace convention) | Per-Element contract for Claude sessions opened in this folder. |
| `CHANGELOG.md` | **Yes** (workspace convention) | Reverse-chronological version history. |
| `.gitignore` | **Yes** | At minimum: `.DS_Store`, `._*`, editor cruft. |
| `content/` | **Conditional** | Required for `domain`, `orchestrator`, `module`, `core`. For `plugin`, holds the skills/hooks; the CLI source lives where `pack.json` points. Optional for `kernel`, `frontend` (which ship as images). |
| `seed/` | Optional | One-time templates that get copied into install targets. |
| `bin/init` | Optional | Install script. Required if the Element installs into consumer projects. |
| `bin/check-manifest` | Optional but recommended | Validates `rasa.json` against the schema. |
| `pack.json` | **Required for `plugin`** | The plugin's pack manifest (§14). Beside `rasa.json`. |

---

## §5 — `rasa.json` required fields

Canon Spec §6. Every Element's `rasa.json` MUST include:

| Field | Type | Notes |
|---|---|---|
| `$schema` | string (URL) | `https://rasa-os.github.io/schema/rasa.schema.v1.json` |
| `contract_version` | string | **Which version of this Element Contract** the Element conforms to (e.g. `"1.0.0"`). Distinct from `version` below — see §5a. |
| `name` | string | Dotted logical form. Matches the regex in §3. |
| `version` | string | The Element's **own** project semver (`MAJOR.MINOR.PATCH`). Distinct from `contract_version`. |
| `kind` | enum | One of the nine in §2. |

Minimum viable `rasa.json`:

```json
{
  "$schema": "https://rasa-os.github.io/schema/rasa.schema.v1.json",
  "contract_version": "1.0.0",
  "name": "rasa.<kind>.<name>",
  "version": "0.1.0",
  "kind": "<kind>"
}
```

This is enough to load under Phase 1's permissive schema. Phase 7's
strict schema (canon Spec §6) requires more.

### §5a — `contract_version` vs `version` (two distinct versions)

Every Element carries two version numbers, and they answer different
questions:

| Field | Question it answers | Bumped by | Example |
|---|---|---|---|
| `contract_version` | "Which Element-format spec does this Element conform to?" | A change to this contract (canon-level event, infrequent — every Element repo follows) | `1.0.0` |
| `version` | "What's the project semver of THIS Element?" | This Element's own development (frequent — every meaningful change) | `0.41.0` |

Concrete: `rasa.domain.code` at `version: "0.41.0"` conforms to
`contract_version: "1.0.0"`. Six months later `rasa.domain.code` may
be at `version: "0.55.0"` still conforming to `contract_version:
"1.0.0"` (nothing in the contract changed). When the contract bumps
to `1.1.0`, every Element migrates to declare `contract_version:
"1.1.0"` on their next push — a contract bump triggers a
coordinated drift-fix sweep across the workspace.

---

## §6 — `rasa.json` optional fields (commonly used)

| Field | Type | Purpose |
|---|---|---|
| `aliases` | array of strings | Legacy names this Element used to be called. Helps discovery / migration. |
| `description` | string | One paragraph: what this Element is, who uses it, why. No marketing. |
| `source.repo` | string (URL) | `https://github.com/rasa-os/<repo-name>`. Lowercase `rasa-os` per workspace convention. |
| `source.branch` | string | Default `"main"`. |
| `tier` | enum | `Free` / `Pro` / etc. — license tier (canon Auth Service spec). |
| `capabilities` | array of strings | Dotted capability names (e.g. `engineering.task-orchestration`). What this Element provides. |
| `permissions` | array of strings | What the Element needs at runtime: `shell:exec`, `fs:write`, `git:write`, `network:fetch`, `hooks:install`, `identity:bind`. |
| `requires` | object | Other Elements this depends on. Empty `{}` if standalone. |
| `requires.parent_kind` | array of enum | **module kind only**. Restricts mountable parents — subset of `["domain", "orchestrator"]`. Default: both. |
| `rasa` | object | RasaOS-specific metadata (namespace, domain, shape, notes). |
| `scaffold.directories` | array of strings | Empty directories created at install with a `.gitkeep`. |
| `element.files` | array of objects | Files mirrored into install targets. Each entry declares `from`, `to`, `policy`. |
| `seed.files` | array of objects | One-time templates. Same shape as `element.files` but with one-shot policies. |
| `provides.engines` | array of strings | **(v1.2+)** Engine names this Element supports (e.g. `["claude", "codex"]`). Absence means engine-agnostic (any kernel-supported engine accepted). (SA-008) |
| `provides.default_engine` | string | **(v1.2+)** Element's declared default engine when caller doesn't specify. If present, MUST be a member of `provides.engines`. Drives SA-009 resolution chain rung 2. |

---

## §7 — Install policies (canon Spec §6)

When `bin/init` runs against a target directory, each file in
`element.files[]` and `seed.files[]` is applied by its declared
`policy`:

| Policy | When | Behavior |
|---|---|---|
| `directory-mirror` | element.files | Overlay a directory's contents into the target. Used for skills/, agents/, rules/, etc. |
| `file-replace` | element.files | Copy a single file (overwrites). Used for rules files. |
| `opt-in` | element.files | Registered but NOT installed automatically. Must be enabled by hand. |
| `skip-if-exists` | seed.files | Copy only if the target file is absent. Used for project-owned files (CLAUDE.md, etc.). |
| `init-only-with-sha` | seed.files | Copy + substitute `{{ELEMENT_SHA}}`, `{{ELEMENT_BRANCH}}`, `{{TODAY}}` placeholders. Used for `rasa.lock.json.template`. |

Adding a new policy is a canon-level event (Spec §6 amendment).

---

## §8 — Vocabulary lock (forbidden terms)

Per canon Brand Kit §3 and workspace `CLAUDE.md` conventions. These
legacy terms MUST NOT appear in any Element's `rasa.json`, source
files, or docs:

| Forbidden | Replacement |
|---|---|
| `kit` | `Element` |
| `MANIFEST.json` | `rasa.json` |
| `bootstrap/` | `seed/` |
| `foundation.json` | `rasa.lock.json` |
| `manifest contract` | `Connection Contract` |

Adding a new forbidden term is a canon-level event. Existing
pre-canon Elements (e.g. absorbed kits) get a one-time drift-fix to
bring them into compliance; they SHOULD NOT ship new commits in the
legacy shape.

---

## §8a — Install vs Pull (canonical vocabulary)

RasaOS has three distinct external-repo-into-runtime patterns. They
were historically all called "install"; v1.2 splits the vocabulary so
docs, error messages, and tooling can be precise:

| Term | Pattern | What happens | Mount / target | Spec ref |
|---|---|---|---|---|
| **install** | 1 — Toolkit mirror | An Element's `bin/init` copies content from `Element/content/` and `Element/seed/` into a consumer's `.claude/`, stamping `.claude/rasa.lock.json` with the Element SHA. The Element acts as a *template*; the consumer absorbs it as part of its own source tree. | Consumer's `.claude/` (writable, owned by consumer after install) | This contract §7 (install policies) |
| **pull (Element)** | 2 — Element runtime ingestion | The kernel acquires an Element either by bind-mount (dev) or by registry-resolve → manifest-fetch → clone (prod, per doc 07 §21 RG-018). The kernel scans `<mount>/<name>/rasa.json` and registers the Element in its in-memory registry; skills become invokable over the bus. In customer tenants, the visible Element copy is paired with a hidden working copy at `<cwd>/.rasa/holding/<name>/` for smart-merge sync per SA-019. | Kernel-wide `/rasa/modules/<name>/` (RO) OR project-embedded `<cwd>/elements/<name>/` (per SA-015 + SA-019 WC-005; was `<cwd>/.rasa/elements/<name>/` pre-v1.3) | Spec §6 (Connection Contract), doc 07 §21 (pull pipeline), Spec §50 + §53 (pull postures + holding-folder sync) |
| **pull (Tenant)** | 3 — Tenant runtime ingestion | The kernel mounts the user's tenant Element (the deployment-level repo holding their working data) at `/rasa/app/`. Kernel sessions run with `cwd =` this directory; skills act on this surface. The tenant Element declares the deployment's full composition via `requires.elements[]` (TN-003). This is canon's **Two-Repo Fusion Model**. | Kernel `/rasa/app/` (RW) | Doc 05 §1–§8 (Two-Repo Fusion, SA-004); SA-018 (TN-001..TN-004 v1.3) |

**Rules of thumb:**
- "Install" moves Element content INTO a consumer's source tree.
  Permanent. The consumer owns the result.
- "Pull" mounts an external repo INTO the kernel runtime. Ephemeral.
  The kernel reads, never owns.
- Same Element folder (`elements/<name>/`) typically participates in
  BOTH — its `content/` gets installed into consumer toolkits, AND
  its `rasa.json` declaration gets pulled into the kernel.
- Pattern 3 "pull (Tenant)" is special: the tenant is the **deployment
  entry-point** — kernel mounts it at `/rasa/app/`, then resolves the
  tenant's `requires.elements[]` and pulls each via Pattern 2 into
  `/rasa/modules/<name>/` (kernel-wide) or `<cwd>/elements/<name>/`
  (project-embedded per SA-015 + SA-019 WC-005). The tenant pull
  triggers the cascade.
- For customer tenants, every Pattern 2 project-embedded Element also
  gets a hidden working copy at `<cwd>/.rasa/holding/<name>/` for
  smart-merge sync (SA-019 WC-001..WC-003): pull holding from
  upstream → diff vs visible → user-driven promote of selected
  changes into visible. The verb **promote** moves changes from
  holding → visible; user-driven, never automatic (WC-004). See
  doc 05 §Smart-Merge Sync + Spec Part X §53 for the full flow.

**Don't confuse with `rasa install`:** the `rasa` CLI's `install`
verb (Spec §20) is a high-level customer-facing command. It runs the
full pull pipeline + may also install the workspace toolkit. The
verb is named for the user's mental model ("install a vertical");
the internal mechanics are pull-shaped.

Adding a new pattern is a canon-level event (Spec §6 amendment +
brand-kit vocabulary entry).

---

## §9 — Validation gate

Before pushing any Element change, the author MUST verify:

1. `rasa.json` is valid JSON (`python3 -c "import json; json.load(open('rasa.json'))"`).
2. `rasa.json#name` matches the regex in §3.
3. `rasa.json#kind` is one of the nine in §2.
4. `rasa.json#version` matches `VERSION` file contents.
5. No forbidden vocabulary in any file (grep against the §8 table).
6. `bin/check-manifest` exits 0 (if the Element ships one).

Once the `schema/` sibling lands (Phase 7), a real JSON Schema
validator will enforce §5–§7 strictly. Until then, the rules above
are the contract.

---

## §10 — Versioning discipline

semver. Increments mean:

| Bump | When |
|---|---|
| **Patch** (0.1.0 → 0.1.1) | New skill / new file / doc improvement / additive content. No interface change. |
| **Minor** (0.1.0 → 0.2.0) | New capability category, new permission, new dependency, new install policy used. Existing consumers still work. |
| **Major** (0.x.x → 1.0.0 → 2.0.0) | Breaking interface change. `rasa.json` field removed/renamed, capability removed, install policy semantics changed. Consumers MAY break. |

Every bump:
1. Edit `VERSION` file.
2. Update `rasa.json#version`.
3. Append `CHANGELOG.md` entry under a new dated header.
4. Commit with message including the new version.
5. Push.

Elements at `v0.x.x` are alpha — the interface may change without a
major bump. Once `v1.0.0` is reached, semver discipline is strict.

---

## §11 — When this contract itself changes

The contract is independently versioned. Bump rules above apply to
this document too. A contract bump is a canon-level event:

1. Edit this document's `Contract Version` line at the top.
2. Append `canon/CHANGELOG.md` entry recording the contract bump.
3. Sync the canon copy to the public `RasaOS/element-contract` repo
   (see §11a for the publish flow).
4. Tag the new version on the public repo: `git tag vX.Y.Z`.
5. If the contract change is breaking for existing Elements, file a
   drift-fix task per affected Element to update their
   `contract_version` declaration.

When canon Spec §5–§6 changes (the real source), this contract
follows in the same canon CHANGELOG entry. The contract version and
canon version track independently but always advance together when
the Spec moves.

### §11a — Public mirror at `RasaOS/element-contract`

The authoritative source of this contract is `canon/ELEMENT_CONTRACT.md`
(private, this folder). The **public mirror** is at
`https://github.com/RasaOS/element-contract` (public repo, single
file).

Element authors pull the contract from the public mirror at a
specific tag:

```sh
# Pin to a specific contract version (recommended):
curl -O https://raw.githubusercontent.com/RasaOS/element-contract/v1.0.0/ELEMENT_CONTRACT.md

# Always-latest (only for inspection, never for pinning):
curl -O https://raw.githubusercontent.com/RasaOS/element-contract/main/ELEMENT_CONTRACT.md
```

Each Element repo SHOULD keep a local copy of the contract version
it conforms to (at root, named `ELEMENT_CONTRACT.md`), so future
sessions can read it without a network round-trip. The local copy
MUST match the version declared in `rasa.json#contract_version`.

**Publish flow** (when the contract bumps in canon):

1. Update `canon/ELEMENT_CONTRACT.md` per §11.
2. Copy it to the local clone of `RasaOS/element-contract`.
3. Commit with message `"Contract vX.Y.Z — <one-line-summary>"`.
4. Tag `git tag vX.Y.Z` and push tags.
5. Bump the canon CHANGELOG with the public URL of the new tag.

---

## §12 — Authoring checklist (the practical view)

When creating a new Element from scratch:

1. Pick a `kind` from §2.
2. Pick a `name` (dotted form per §3).
3. Create the folder under `~/rAI/rasa-os/<kind>-<name>/`.
4. Author `rasa.json` with the required fields from §5 (start with
   the minimum viable).
5. Write `VERSION` (start at `0.1.0`).
6. Write `README.md` (what it is, status, layout).
7. Write `CLAUDE.md` (per-Element contract for Claude sessions).
8. Write `CHANGELOG.md` with one entry for `v0.1.0`.
9. Add `.gitignore`.
10. Author `content/` as appropriate to the kind.
11. Validate per §9.
12. `git init -b main`, initial commit, `gh repo create RasaOS/<repo-name> --private`, push.
13. Update workspace `CLAUDE.md` table to add the new sibling.
14. Update workspace `CHANGELOG.md`.

---

## §13 — Trust and review for an Element that ships executables

A `plugin` (and any other Element that ships a CLI, a hook or an MCP
server) runs code on the user's machine, which prose-and-skill Elements
do not. So:

1. **Declare it.** `rasa.json#permissions` MUST list every capability the
   executables need (`shell:exec`, `fs:write`, `network:fetch`,
   `hooks:install`, …). A plugin that installs a hook MUST declare
   `hooks:install`; one that puts a binary on PATH MUST declare
   `shell:exec`. Undeclared use is a contract violation.
2. **Install with approval.** `pull`/`/sync` never installs or updates a
   plugin's executables silently. The host shows the permission list and
   the pinned SHA, and a person (or a policy that names the plugin and
   version range) approves. Content-only Elements keep their current flow.
3. **Pin by SHA.** `rasa.lock.json` records the exact commit; a range in
   `pack.json` (§14) selects compatible versions, but what runs is the
   pinned commit. No floating `main`.
4. **Review.** A change to an executable path (CLI source, hook, MCP
   server) needs a reviewed PR on the plugin's repo before a release is
   tagged. A new permission is a **minor** bump at least (§10); a changed
   CLI output version (§14) is a **major** bump of the plugin.
5. **No self-modification.** A plugin MUST NOT edit or replace files of the
   brain it installs beside. It only adds, namespaced (skills carry the
   plugin's prefix).
6. **Honest absence.** If the host lacks something a skill needs, the
   skill is left out for that host and listed as left out. It is never
   half-loaded (§14 `requires`).

### §13a — Adapters that read personal data (v1.6+)

A connection adapter that reads or writes mail, messages, calendars,
contacts, reminders or similar personal data is an executable under §13
and MUST ALSO:

1. **Declare data categories.** `connections[].data_categories[]` uses the
   SA-031 values (`pii`, `phi`, `financial`, `privileged`, `none`). Personal
   mail and messages are at least `pii`.
2. **Read-only by default.** Every operation that changes anything outside
   the machine (send, create, update, delete, complete) is `safe: false`
   and is held for approval by the host on every call, with one exception:
   the caller is an Agent whose owner set it to **`active`** (its
   full-access switch, off by default) *and* granted it this connection
   (galt ADR 0088). Even then the host still audits the write, and the
   host's floors still apply (its guard, production data a deployment
   protects, secret values, another person's data). Only the host decides
   the exception. An adapter MUST NOT carry its own bypass.
3. **No secrets in files or chat.** Credentials are named in `config` and
   live in the host vault; the adapter receives them from the host at call
   time. It MUST NOT persist them or log them.
4. **No egress beyond the declared allowlist.** A `local` adapter that
   reads a local database declares `network_allowlist: []` and makes no
   network calls. A `rest` adapter's `network_allowlist` is exact hosts.
5. **No retention.** Returned content is handed to the host and not cached
   or copied by the adapter beyond the call, except an index the plugin
   declares and the owner approves at setup.
6. **Grant default is the owner.** The host grants a configured connection
   to the configuring owner's sessions only; widening is explicit and
   recorded. The plugin cannot widen it.
7. **Every call is auditable**: capability, operation, caller, provider
   (`via`), time, and result size, never the content.
8. **Setup states OS permissions** it needs (for example macOS Full Disk
   Access) and checks them in `setup`; a missing one fails setup with the
   name of the permission.
9. **Review gate.** A change to an adapter that reads personal data needs
   a second reviewer on its PR before release (§13.4).

---

## §14 — `pack.json` (plugins)

`pack.json` sits beside `rasa.json` and describes what the plugin offers
a host. It is required for `plugin`, ignored by other kinds.

| Field | Type | Notes |
|---|---|---|
| `pack_version` | string | Version of the `pack.json` format (starts `"1"`). |
| `cli.name` | string | Binary name put on PATH (e.g. `rasa`). |
| `cli.verbs[]` | array | One entry per verb: `name`, `scope` (`local` or `fleet`), `output_version` (integer, bumped on any breaking change to its JSON output). |
| `skills[]` | array | One entry per skill: `name`, `path`, `requires` (host needs: tools such as `subagents`, `workflows`, `shell`; capabilities such as `bus`, `task-ledger`; each optional or required). |
| `hooks[]` | array | Hook file, event, and the permission that covers it. |
| `host_range` | string | Semver range of host versions the pack supports. |
| `build.targets[]` | array of enum | Subset of `claude-code`, `kernel`, `agents-md`, `mcp`. |

Build targets:

| Target | Output |
|---|---|
| `claude-code` | The Claude Code plugin layout (skills, hooks, `.claude-plugin` metadata). |
| `kernel` | A galt-kernel brain folder. |
| `agents-md` | Skills plus an `AGENTS.md` for other agent loops. |
| `mcp` | An MCP server, for loops with no shell. |

A skill whose `requires` the target host cannot meet is omitted from that
target's output and listed as omitted. Hosts pin a plugin version and
gate pin bumps on the plugin's conformance checks run against that host.

### `connections[]` (v1.6+)

A plugin that gives the host a live connection lists one entry per
connection in `pack.json#connections[]`:

| Field | Type | Notes |
|---|---|---|
| `name` | string | `^[a-z0-9-]+$`. Unique per host. |
| `provides` | array | `{capability, version, operations[]}` entries: which capability (§15) at which schema version, and the subset of operations implemented. A provider MUST implement every operation it lists exactly to the schema. |
| `type` | enum | `local` (an adapter process on one machine), `mcp` (an MCP server), `rest` (SA-031 `connection.json` operations). |
| `placement` | object | Where the provider can run: `os` (e.g. `darwin`), and `data_on_node: true` when the data lives on one specific machine the owner names at setup. Absent means any node. |
| `config` | object | `fields[]`: `{name, label, required, secret}`. A field with `secret: true` holds a vault secret **name**, never a value. A `local` adapter receives a field only through an `env_bindings` `{{config:FIELD}}` ref (§16). |
| `setup` | array | Ordered checks and prompts run by `rasa conn setup`: OS permission checks, secret entry via the vault CLI (no echo), OAuth steps. |
| `health` | string | An operation id (a `safe: true` one) the host calls with that operation's `example_args` to test the connection. |
| `data_categories` | array | §13a.1. |

The requirement that the plugin lists `rasa.plugin.connections` in
`requires.elements[]` (the common layer that holds the registry copy and
verbs) is carried by that plugin, not by this contract.

---

## §15 — Capability registry (v1.6+)

A **capability** is a named set of operations with a fixed schema. Plugins
are **providers** of capabilities. Skills and agents call a capability,
never a provider; the host picks a provider (an explicit `via`, else its
preference order, else fallback to the next configured provider when one is
down) and every result names the provider that answered.

The registry lives in `RasaOS/plugin-connections` under
`capabilities/<name>/<version>/` and is canon for these names:

| Capability | Operations (`*` = `safe: false`) |
|---|---|
| `mail` | `search`, `read`, `thread`, `mailboxes`, `draft`*, `send`* |
| `calendar` | `range`, `event`, `calendars`, `create`*, `update`*, `delete`* |
| `messages` | `threads`, `read`, `search`, `send`* |
| `contacts` | `lookup`, `card` |
| `reminders` | `lists`, `items`, `create`*, `complete`* |

Rules:

1. **One schema file per operation**, in the SA-031 operation shape: `id`
   (`^[a-z0-9-]+$`), verb-first `summary` ≤100 chars, `description`, ONE
   flat JSON-Schema `params`, a result schema, `safe` (omitted means
   `false`), `example_args`.
2. **`safe` is part of the schema and cannot be overridden by a provider.**
   A provider cannot mark a registry `safe: false` operation as safe.
3. **Versioning.** A capability version is `MAJOR.MINOR`. Adding an
   optional param, a result field or an operation is minor. Removing or
   renaming anything, changing a type, or making a param required is
   major. A provider declares the version it implements; the host routes
   only among providers on a compatible major.
4. **Adding a capability or operation** is a registry release, reviewed in
   `plugin-connections`; this contract fixes only the initial five names.
5. **Results carry `via`** (provider name) and never silently merge
   results from two providers.

---

## §16 — SA-031 `connection.json` additions (v1.6+)

SA-031 (`connection.json`, one folder per connection) currently defines
`type: "rest" | "mcp"`. This contract adds, for plugin connections:

- **`type: "local"`**: the connection is an adapter process the host
  starts on one machine (a reader of a local database, a CLI wrapper). It
  has no `base_url`/`auth`. Fields: `command`, `args`, `env_bindings`
  (values are `{{secret:NAME}}` refs, `{{config:FIELD}}` refs to a §14
  `config` field the owner set, or plain strings; the host fills them in at
  start, and a config field that reaches the adapter MUST be bound here,
  since the host passes nothing else of `config` to the process), and the same
  `operations[]` shape as `rest` minus `method`/`path`. Like `mcp`, a
  `local` connection does its own egress and is recorded `mediation:
  "self"`; it MUST declare `network_allowlist` (empty for none) so a
  future container filter can enforce it.
- **`placement`** (any type): `{os, node?, data_on_node}` as in §14. The
  host routes the call to a node that satisfies it. A connection whose
  placement no live node satisfies is `status: unavailable` with the
  reason, never silently dropped.
- `data_categories` (already in SA-031) is REQUIRED for any connection
  that reads personal data, and MUST NOT be `none` for one.

In a plugin connection's `connection.json`, each entry of `operations[]`
that implements a registry operation names its **`capability`** and the
operation's bare **`id`** (`{"capability":"mail","id":"read"}`), since
`mail.read` and `messages.read` share an id. An entry with no `capability`
is a **provider extra** (a health probe, for instance). It MUST be
`safe: true`, and the host never offers it as a capability verb.
`pack.json#connections[].health` is either `capability.op` of a provided
read operation or the id of an extra.

Everything else in SA-031 (`rest`, `mcp`, naming, safe flags, limits,
audit) is unchanged. A plugin's `pack.json#connections[]` entry and the
`connection.json` it references MUST agree on `name`, `type`,
`placement` and `data_categories`.

---

## See also

- Canon `01_system_specification.html` §5–§6 — the authoritative Spec.
- Canon `02_brand_kit.html` §3 — the naming spec.
- Workspace `CLAUDE.md` — conventions that extend this contract.
- Existing Elements as reference shapes: `domain-code/` (mature, v0.41.0),
  `domain-legal/` (v0.10.0), `orchestrator-workspace/` (v0.1.0, alpha).
