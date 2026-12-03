# Isaac Repentance Skills

English | [简体中文](README.zh-CN.md)

A Codex skill suite built specifically for *The Binding of Isaac: Repentance*
mod development. It helps AI inspect the real project before handling mechanics,
callbacks, entities, assets, state, compatibility, and validation, reducing the
chance of code that looks plausible but uses the wrong API, coordinate space,
resource pipeline, or lifecycle.

This repository is not an Isaac mod and does not force every project into one
template. After installation, describe your task normally. Codex can select the
relevant skills while treating the target mod and the official Isaac API as the
primary sources of truth.

> [!IMPORTANT]
> **English-language validation status**
>
> This skill suite was created alongside a Chinese-first Isaac mod project. It
> has **not** been validated as a completely English-only development workflow
> from project discovery through implementation, debugging, and handoff.
>
> The verified scope is narrower: mod content implemented with guidance from
> these skills has run correctly when *The Binding of Isaac: Repentance* is set
> to English. That demonstrates English in-game runtime and localization
> compatibility for the tested content; it does not prove 100% equivalence for
> every English prompt, generated description, diagnostic exchange, project
> convention, or optional third-party integration.

## What It Helps With

- **Discover before implementing:** locate real entrypoints, modules, XML, resource paths, registration patterns, and test commands instead of inventing project facts.
- **Separate high-risk mechanics:** use focused contracts for collectibles, cards, trinkets, characters, familiars, entities, bosses, rooms, dimensions, unlocks, damage, and RNG.
- **Keep visual surfaces distinct:** separate colored item art, ESC My Stuff icons, Pickups, card fronts, HUD elements, player skins, accessories, portraits, and ANM2 pipelines instead of reusing one PNG everywhere.
- **Constrain callbacks and state:** define callback filters, return semantics, ownership, co-op isolation, SaveData, and cleanup across rooms, floors, deaths, and restarts.
- **Preserve compatibility by default:** mutate only entities, replacements, and state owned by the current mod rather than globally deleting unknown third-party content.
- **Report evidence honestly:** keep static inspection, isolated tests, simulated runtime behavior, and in-game verification separate. A silent test double is not proof that the game works.

## Scope

This repository is only for *The Binding of Isaac: Repentance* mod development.
It is not a general programming toolkit and does not apply to other games,
engines, or application development.

The skills are self-contained. Users do not need YSD, Reverie, Samael, Reimu,
neverbrith, or any other reference mod. Reference mods were used to build and
validate guidance; they are not runtime dependencies.

The default authority order is:

1. confirmed code and resources in the target mod;
2. the official Isaac API;
3. third-party libraries explicitly declared by the project or requested by the user.

CuerLib, EID, MCM, StageAPI, REPENTOGON, and similar libraries are never assumed
dependencies. An explicit project declaration or standing user choice can make
REPENTOGON required. Carry that decision into implementation without reasking;
a preference for new mods does not migrate an existing explicitly optional mod.
For a selected extension surface, matching-build documentation/source governs
its API semantics ahead of generic vanilla advice.

The REPENTOGON reference snapshot targets **1.1.2g**. This is an evidence baseline,
not every feature's minimum version or proof of the user's installed build.
Track each feature's introduction, required fixes and actual build separately.
See [the 1.3.0 character-switching update notes](docs/character-switching-1.3.0.md).
The previous [1.2.0 REPENTOGON notes](docs/repentogon-1.2.0.md) remain available.


See [the 1.3.1 workflow update](docs/workflow-contracts-1.3.1.md) for persistent library usage, adjacent callback bindings, and streamlined decisions/reporting. Source packages remain in `skills/`; retired copies are kept outside the plugin in [`deprecated/`](deprecated/README.md).

## Installation

Install all 55 skill directories under `skills/` into either the global or a
project-local skill directory. Skills refer to one another: for example,
`isaac-passive-collectibles` reads a shared policy from `isaac-mod-context`.
Installing the complete suite keeps these references available. A custom subset
requires resolving its cross-skill references and supporting skills yourself.

Copy each complete directory, including `SKILL.md`, `references/`, `scripts/`,
`evals/`, and other bundled files. Only `skills/` is installed; `deprecated/`
contains retired copies. The repository also includes `.codex-plugin/plugin.json`;
the verified installation route documented here is copying the skill directories.

### Get the Source

Git is required for the clone and update commands. On Windows, use PowerShell;
on macOS or Linux, use a shell such as Bash:

```text
git clone https://github.com/BrickAZ/isaac-repentance-skills.git
cd isaac-repentance-skills
```

Run the following commands from this repository root. The copy commands are for
a first installation, with no existing copies of this suite at the destination.
For an existing installation, follow [Updating an Installation](#updating-an-installation).

### Global Installation

Global installation makes the skills available to Codex projects on the current
machine.

Windows PowerShell:

```powershell
$target = Join-Path $HOME ".agents\skills"
New-Item -ItemType Directory -Force $target | Out-Null
Copy-Item -Recurse ".\skills\isaac-*" $target
```

macOS or Linux:

```bash
mkdir -p ~/.agents/skills
cp -R skills/isaac-* ~/.agents/skills/
```

### Project-Local Installation

To make the suite available within one mod project, copy all 55 directories into
`<mod-root>/.agents/skills/`. Replace the example mod path with your actual project.

Windows PowerShell:

```powershell
$modRoot = "C:\path\to\your-mod"
$target = Join-Path $modRoot ".agents\skills"
New-Item -ItemType Directory -Force $target | Out-Null
Copy-Item -Recurse ".\skills\isaac-*" $target
```

macOS or Linux:

```bash
mod_root="/path/to/your-mod"
mkdir -p "$mod_root/.agents/skills"
cp -R skills/isaac-* "$mod_root/.agents/skills/"
```

### Updating an Installation

Copying over existing directories merges their contents. Files removed from a
new release can remain installed and cause the parity check to fail. Replace the
suite's old directories as complete units:

1. In your source checkout, preserve any local edits, then run `git switch main`
   and `git pull --ff-only`. Resolve any Git errors before installing from it.
2. Locate the installation you actually use: the global directory or the target
   mod's `.agents/skills/` directory.
3. Create a backup outside every skill discovery directory, for example
   `~/isaac-skills-backup-<date>/`. Move the installed directories whose names
   match the current repository's `skills/` directories into that backup.
   Preserve unrelated skills, project extensions, and personal policies. If a
   release removes an entire skill, use its release notes or your previous source
   checkout to identify and move that retired directory too.
4. Repeat the global or project-local copy commands above. Keep the backup until
   verification succeeds; review local customizations before reapplying them.
5. Run the installation parity check against that same destination. It compares
   every current source package, so it expects the full suite. Separate installed
   directories absent from the source are outside this check's scope.

After installing or updating, open a new Codex task so the skills can be
discovered again.

### Verify an Installation

The `.ps1` checks below are verified on Windows with Windows PowerShell. A
PowerShell 7 installation on Windows can use `pwsh` in place of `powershell`.
The macOS/Linux copy commands above do not establish that these check scripts
are portable; their execution on those platforms remains unverified.

From the repository root, check the default global installation:

```powershell
powershell -ExecutionPolicy Bypass -File tests/test-installed-skill-parity.ps1
```

For a project-local installation, pass its actual skill directory:

```powershell
powershell -ExecutionPolicy Bypass -File tests/test-installed-skill-parity.ps1 -InstalledSkillRoot "C:\path\to\your-mod\.agents\skills"
```

This check needs PowerShell, but no Python or `quick_validate.py`. It checks for
missing packages/files, changed contents, and stale extra files inside the
current suite's packages. It proves file parity with this checkout, not Codex
discovery or in-game behavior. The repository audit below is a separate check.

## Quick Start

You usually do not need to memorize skill names. Open the target mod project and
describe the feature normally:

```text
Add a passive collectible to this Binding of Isaac: Repentance mod that grants
+1 damage while held. Discover the real project entrypoint, collectible
registration pattern, and existing stat implementation first. Do not assume any
third-party dependency. Keep quality, pools, and unlock conditions as TBD and
ask me to decide them.
```

For stricter routing, name the skills explicitly:

```text
Use isaac-mod-context, isaac-collectible-registration,
isaac-passive-collectibles, and isaac-callback-contracts. Report discovered
project facts before implementing, then separate static checks from remaining
in-game validation.
```

For a new REPENTOGON project or an explicitly requested migration:

```text
Use isaac-repentogon-dev. REPENTOGON is required for this new mod.
Discover the project and build, then implement the authorized feature through
the focused callback/content/world/UI contracts. Preserve my chosen mechanic.
```

For focused work, name `isaac-repentogon-callbacks`, `isaac-repentogon-content`,
`isaac-repentogon-world`, or `isaac-repentogon-ui`; use compat for gates and
packaging. The development entry coordinates implementation rather than stopping
at a route list.

When the task is review-only, state the edit boundary directly:

```text
This is a read-only review. Do not modify files.
Check whether this world-following Sprite mixes world coordinates, screen
coordinates, PositionOffset, and callback RenderOffset. Investigate unknown
project/API facts and report unavailable evidence as Unverified — discovery required.
```

Missing paths, IDs, API signatures, callback owners, builds and test commands
are the agent's discovery work. Investigate them and, if evidence remains
unavailable, report `Unverified — discovery required` with the precise limit.
Do not ask the user to choose technical facts or approve routine investigation.

Reserve the following label for a genuinely unresolved user choice:

```text
TBD — user decision required
```

Explain its consequence and preserve user-owned balance, pools, weights,
unlocks, art, mechanics, dependency policy and persistence semantics. Existing
authorization covers routine technical implementation; only a mutation that
would make an unresolved user choice needs to wait.

## How It Works

A task normally needs one primary skill and only a few supporting skills:

1. `isaac-repentance-router` identifies the primary domain;
2. `isaac-mod-context` discovers the target mod's real structure;
3. domain skills define mechanic, resource, state, and compatibility boundaries;
4. `isaac-testing-debugging` and `isaac-validators` separate what can be proven automatically from what still requires in-game verification.

These skills provide decision contracts, not fixed code templates. Correct
patterns already present in the target project and explicit user decisions always
take priority over general guidance.

## Capability Overview

| Area | Coverage |
| --- | --- |
| Project and reliable implementation | Project discovery, architecture, mechanic contracts, callbacks, state, performance, testing, and static validation |
| Entities and combat | Registered entities, familiars, wisps, NPCs/bosses, projectiles, status effects, and custom characters |
| World and space | Rooms, stages, GridEntity logic, multi-room regions, and engine-level Dimensions |
| Items and progression | Active/passive items, registration, cards, trinkets, economy, shops, synergies, rewards, challenges, and unlocks |
| Run rules | Damage, health, curses, rerolls, removal, RNG, and transformations/forms |
| Assets and compatibility | ANM2, character art, reskins, audio, HUD, localization, and declared third-party APIs |
| REPENTOGON development | Required/optional gates, project setup, native content, changed callbacks, world APIs, RNG and ImGui |

## Complete Skill Map

### Project Discovery and Reliable Implementation

| Skill | Purpose |
| --- | --- |
| `isaac-mod-context` | Discovers entrypoints, assets, XML, dependencies, loader wrappers, exports, instance owners, and validation commands. |
| `isaac-mod-architecture` | Defines exports, shared instances, include/require choices, dependency order, query/effect APIs, and registration ownership. |
| `isaac-repentance-router` | Selects one primary skill for an unfamiliar request and limits supporting skills. |
| `isaac-mechanic-contracts` | Defines a mechanic's inputs, outcomes, and boundaries before choosing an implementation. |
| `isaac-callback-contracts` | Selects callbacks, filters, registration timing, and return-value semantics. |
| `isaac-state-lifecycle` | Manages runtime state, SaveData, module caches, stale closure replacement, and room/run/death cleanup. |
| `isaac-performance-hotpaths` | Reviews per-frame scans, repeated Spawn calls, and other performance hot paths. |
| `isaac-testing-debugging` | Validates loader differences, query side effects, reload behavior, and native UI surfaces with separate evidence levels. |
| `isaac-validators` | Checks XML, resource references, duplicate IDs, callback mistakes, and entity-generation chains owned by the current mod. |

### Entities and Combat

| Skill | Purpose |
| --- | --- |
| `isaac-entities` | Handles registered entities, collision, lifecycle, and visual carriers. |
| `isaac-familiars` | Handles familiar spawning, ownership, multiplayer behavior, and respawning. |
| `isaac-wisps-virtues` | Handles Book of Virtues, `wisps.xml`, wisp sources, repeated use, capacity, death, and resource mappings. |
| `isaac-npc-boss-ai` | Designs NPC/Boss state machines and attack pacing. |
| `isaac-projectile-combat` | Manages projectile ownership, damage, hits, and cleanup. |
| `isaac-status-effects` | Manages target eligibility, sources, duration, stacking/refresh, immunity, periodic damage, and cleanup. |
| `isaac-players-characters` | Develops custom characters and Tainted variants. |
| `isaac-character-switching` | Handles live PlayerType switching, health-capability projection, native partner topology, ownership migration, and failed-switch compensation. |

### World and Space

| Skill | Purpose |
| --- | --- |
| `isaac-rooms-stages` | Handles individual rooms, floors, doors, room topology, and stage transitions. |
| `isaac-grid-entities` | Handles GridEntity indices, legal positions, collision, destruction, ownership, and room revisits. |
| `isaac-room-networks` | Handles independent multi-room regions, including entry, routing, return paths, and local failure. |
| `isaac-dimensions` | Handles engine-level Dimensions, cross-dimension entry/return, isolation, and lifecycle. |

### Items, Rewards, and Progression

| Skill | Purpose |
| --- | --- |
| `isaac-active-item-mechanics` | Provides a routing shell for active-item charge, input, UI, and related mechanisms. |
| `isaac-passive-collectibles` | Manages passive collectible ownership, Cache evaluation, loss, rerolls, and reacquisition. |
| `isaac-collectible-registration` | Handles active/passive collectible XML and separates colored art from the ESC My Stuff icon pipeline. |
| `isaac-cards-pockets` | Handles cards, runes, pills, and pocket items while separating card fronts, Pickups, and HUD/EID surfaces. |
| `isaac-trinkets` | Handles trinket registration, ownership checks, stacking, and independent visual surfaces. |
| `isaac-item-economy` | Reviews quality, pools, weights, tags, and post-unlock economic impact. |
| `isaac-shops-deals-pricing` | Handles runtime prices, purchasers, payment, delivery, restocking, and reroll recalculation. |
| `isaac-item-synergies` | Defines ownership, stacking, and invalidation boundaries for item, trinket, and character synergies. |
| `isaac-transformations-forms` | Handles vanilla PlayerForm queries, custom transformations, contribution counts, activation, reversibility, and display routing. |
| `isaac-reroll-removal-contracts` | Manages idempotent reconciliation after rerolls, removal, and replacement. |
| `isaac-rng-determinism` | Manages random sources, draw boundaries, seed scope, and multiplayer reproducibility. |
| `isaac-rewards-pickups` | Handles reward selection, owned-target Spawn/Morph paths, world Pickup resource chains, and preserving the original on failure. |
| `isaac-challenges` | Handles challenge XML, starting items, and run rules. |
| `isaac-unlocks-progression` | Handles permanent unlocks, achievements, saves, availability gates, and independent display surfaces. |

### Damage, Curses, and Run Rules

| Skill | Purpose |
| --- | --- |
| `isaac-damage-health-contracts` | Handles damage semantics, invulnerability frames, source ownership, recursion, and lethal/revival boundaries. |
| `isaac-curses-run-modifiers` | Manages runtime addition, suppression, recalculation, and cleanup for existing curse bits. |

### Assets, Text, and Integrations

| Skill | Purpose |
| --- | --- |
| `isaac-character-art-surfaces` | Separates character art surfaces and constrains vanilla-reference editing, accessory scale, 1x previews, costume occlusion, and helmet-like failures. |
| `isaac-visual-style-translation` | Translates one source identity across player, item, familiar, enemy/Boss, portrait, and UI art while keeping native-1x cohesion distinct from technical validity. |
| `isaac-reskins-resource-overrides` | Handles vanilla reskins, resource-only mods, exact-path overrides, multiple resource roots, runtime replacement, and load-order conflicts. |
| `isaac-anm2-visuals` | Handles ANM2, Sprite usage, coordinate spaces, visual carriers, and overridable native UI resource baselines. |
| `isaac-audio-render-feedback` | Handles SFX/music registration and formats, manager responsibilities, decoding evidence, shaders, rendering, and input interception. |
| `isaac-hud-ui-state` | Manages HUD/UI display, world-to-screen conversion, and short-lived state cleanup. |
| `isaac-localization-runtime` | Handles runtime localization and dependency routing. |
| `isaac-compat-descriptions` | Coordinates text, optional integrations, load order, and routing to API and shared-module contracts. |
| `isaac-config-options` | Handles configuration, SaveData, and optional MCM integration. |
| `isaac-eid-compat` | Handles optional EID descriptions, icons, effective language, read-only dynamic queries, and modifier rebinding. |
| `isaac-mcm-compat` | Handles optional Mod Config Menu integration and duplicate registration. |
| `isaac-stageapi-compat` | Handles optional StageAPI rooms, stages, and version compatibility. |
| `isaac-repentogon-compat` | Handles required/optional dependency and capability gates, release suffixes, build evidence, and Lua/XML loading boundaries. |
| `isaac-repentogon-dev` | Implements new REPENTOGON projects, requested migrations and broad features through focused contracts. |
| `isaac-repentogon-callbacks` | Handles changed callback signatures/returns, damage chains, inventory/innate ownership, loot and unload. |
| `isaac-repentogon-content` | Handles native XML stats, null items, revive tags, custom cache, achievements and players.xml. |
| `isaac-repentogon-world` | Handles Ambush, RoomConfig, room placement, descriptors and RNG/weight-safe previews. |
| `isaac-repentogon-ui` | Handles in-game entry, ImGui events, cached factories versus live instances, stale callbacks, and owned teardown. |

## Core Constraints

- Do not invent paths, IDs, Variants, SubTypes, ANM2 animation names, callback registration locations, or third-party APIs.
- Do not treat a reference mod's architecture, dependencies, or local tools as defaults for a new project.
- Do not substitute fixed runtime IDs for XML-local IDs and runtime name resolution.
- Do not pass Lua tables to APIs that require `Vector`, `RNG`, or other Isaac engine values.
- Do not mix world coordinates, visual offsets, callback offsets, and screen coordinates in one render calculation.
- Do not use one working visual surface as proof that another surface's resource pipeline is correct.
- Do not clean up cards, Pickups, entities, rooms, doors, or state that may belong to another mod.
- Explicit user values and design choices take priority; provide recommendations only where the user has not decided.

## Validation and Evidence Boundaries

Run checks from the repository root. They have separate responsibilities:

| Check | What it checks | Requirements |
| --- | --- | --- |
| `tests/test-skill-repository.ps1` | The 55 source packages: shared-policy and internal references, router/README coverage, required eval fields, bundled compatibility references, evidence-matrix entries, and frontmatter through the external validator | PowerShell; Python 3 and `quick_validate.py` for the full check |
| `tests/test-installed-skill-parity.ps1` | The installed copies of every current source package | PowerShell and the actual installation path |
| Lua example tests below | The documented module and UI factories under explicit test doubles | A compatible Lua interpreter on `PATH` |

The repository audit does not invoke installation parity or the Lua examples.
For the full repository audit, use Python 3 with PyYAML available in that same
interpreter and the `quick_validate.py` script supplied by Codex's `skill-creator`.
That script is external to this repository. By default the audit searches for
Python and uses `~/.codex/skills/.system/skill-creator/scripts/quick_validate.py`.
With those requirements available on Windows, run:

```powershell
powershell -ExecutionPolicy Bypass -File tests/test-skill-repository.ps1
```

If automatic discovery does not match your installation, supply the existing
executable and validator paths explicitly:

```powershell
powershell -ExecutionPolicy Bypass -File tests/test-skill-repository.ps1 -Python "C:\path\to\python.exe" -QuickValidate "C:\path\to\quick_validate.py"
```

Without Python or the external validator, run the remaining repository checks:

```powershell
powershell -ExecutionPolicy Bypass -File tests/test-skill-repository.ps1 -SkipQuickValidate
```

`-SkipQuickValidate` skips the external frontmatter validation. Report that
omission even if the remaining checks pass. Use the separate
[installation check](#verify-an-installation) to compare installed files.

On Windows, the validation script enables UTF-8 for `quick_validate.py` so the
system GBK code page does not misclassify valid Chinese text as an encoding error.

Run the module/reload example checks from the repository root:

```text
lua skills/isaac-mod-architecture/tests/test-module-contracts.lua
lua skills/isaac-repentogon-ui/tests/test-developer-panel.lua
```

They execute the documented Lua factories to check shared identity, owned copies,
cache invalidation, explicit effects, and stale UI callbacks. Loader/engine parts
use explicit doubles; these checks do not prove native `luamod`, `luareset`, or
in-game behavior across all third-party API versions.

Evidence is separated into four layers:

1. **Static audit:** files, XML, paths, registration, references, and code structure;
2. **Isolated behavior test:** mechanic branches, engine-type boundaries, and state changes under test doubles;
3. **Simulated or controlled runtime:** behavior closer to engine calls;
4. **In-game verification:** real loading, visuals, audio, collision, multiplayer behavior, and compatibility.

Passing an earlier layer never proves a later one. If a check was not run, the
result must remain explicitly unverified rather than being filled in by inference.

## Repository Structure

```text
.codex-plugin/plugin.json  Codex plugin manifest
skills/                    55 general Isaac skills
deprecated/                Retired copies; never installed or loaded
docs/                      Eval schema, evidence matrix and release notes
tests/                     Repository audit and installation-parity checks
AGENTS.md                  AI maintenance boundaries for this repository
README.md                  English documentation
README.zh-CN.md            Simplified Chinese documentation
```

## Reporting Problems

When a skill gives misleading guidance during real development, include as much
of the following as possible:

- the original request;
- the response Codex actually produced;
- relevant target-mod files or a minimal reproduction;
- the latest game log;
- completed static, scripted, and in-game checks;
- the behavior boundary you believe is correct.

This evidence helps distinguish a skill gap from missing project facts, an
unrealistic test double, or an implementation agent that did not follow an
existing contract. Report problems through
[GitHub Issues](https://github.com/BrickAZ/isaac-repentance-skills/issues).

## License and third-party scope

Maintainer-authored Skill instructions, original documentation/examples,
scripts, tests, fixtures and plugin metadata are available under the
[MIT License](LICENSE), to the extent the maintainer has authority to license
them. Commercial use, modification and redistribution are permitted subject
to retaining the required copyright and license notices.

Third-party code, excerpts, reference projects, game assets and trademarks
retain their original rights and licenses. MIT does not relicense them or
require a mod developed using these Skills to adopt MIT. See
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for the source inventory and scope.
