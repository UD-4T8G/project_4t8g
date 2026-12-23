---

"project_4t8g/":
  "template/":
    "resource/":
      "title_alias_concepts/":
        - "title_alias_concept.xml"
      "title_alias_worldbuilding/":
        - "title_alias_worldbuilding.xml"
    "characters_template/":
      "title_alias/":
        - "title_alias_header.yaml"
        - "title_alias_main.xml"
        - "title_alias_source.yaml"
    "files":
      - "template_schema.md"
      - "LICENSE.md"

---

> *Prose, structured. Lore, intact.*

* "4taegeuk8gua":
  - cross: "☯"
  - trinity: "☰"
  - ichthus: "☱"
  - fire: "☲"
  - swastika: "☳"
  - typhoon: "☴"
  - water: "☵"
  - bolt: "☶"
  - hexagram: "☷"

# Project 4T8G — Multi-Document Wrapper & Linker Spec

> Outer layer specification for `UERAS/1`, `UHEADER/1`, `USOURCE/1`, `UMAIN/1`, and `URES/1`.
>
> **Authoritative `UDOC/1` Core:** [`template_schema.md`](./template_schema.md) is the sole, unmodified source of truth for `UDOC/1` combat calculation, `limits`, `templates`/`schema`, clamping, and warnings. This document never redefines or overrides `UDOC/1`; it specifies only the multi-file wrapper, linking, snapshot, and visual-metadata layers around it. Flattening `includes` emits pure single-document `UDOC/1` validated against `template_schema.md`.

---

## 1. Directory Layout, Naming & Epithet Rules

* **3-Level Entity Path:** `<world>/<group>/<unit_id>/`
  * Intermediate `<group>` directories act strictly as organizational drawers and hold **no files**.
  * Production invariant: `unit_id folder == file prefix == header.id == main.@id` (and `combat.caster_key` matches `header.id` for standalone units).
  * *Starter placeholder note:* When initializing from `template/`, rename `characters_template/`, `title_alias/`, and file prefixes together to match your world and entity IDs.
  * *Localization note:* Multi-language trees sit **above** `<world>/` (e.g., `<lang>/<world>/<group>/<unit_id>/`), outside core schema logic.
* **Identifier Pattern:**
  * `unit_id`: `^[a-z0-9_-]+$`
  * **Double underscore (`__`) is strictly forbidden** in `unit_id`, local XML `@id`, and pre-link `UDOC/1` keys—it is reserved for linker name mangling.
* **Opaque IDs & Epithet Prefixes:**
  * Prefix `id` with an epithet strictly to prevent global symbol collisions across variations (e.g., `voidstorm_boss`, `voidstorm_aegis`, `voidstorm_astrape`).
  * `header.id` must be the **full unique ID** (e.g., `voidstorm_astrape`), never the bare epithet (`voidstorm`).
  * **Never split `id` on `_` to infer epithets or ownership.** An epithet-prefixed unit (e.g., `voidstorm_aegis`) can still be equipped and `include`d by another unit (e.g., `deadman_boss`); ownership lives strictly in `relations.includes` and `caster` bindings.
* **Symmetrical `resource/` Paths:**
  * Starter template folders: `resource/title_alias_concepts/` and `resource/title_alias_worldbuilding/` (keep the `../../` depth symmetrical with `<group>/<unit_id>/`).
  * Production convention: `resource/<domain>/<domain>_<topic>_resource.xml#<item_id>` (plus `resource/_concepts/` for non-domain drafts).
  * Resource -> Entity back-link: `../../<group>/<unit_id>/<file>.xml#<anchor>` or `<file>.yaml#<key.path>`.

---

## 2. 3-Axis Classification Registry (`UERAS/1`)

Embedded preset reference (optionally extracted to `eras.yaml` as projects scale):

```yaml
magic: "UERAS/1"

eras:
  - { id: timeless, label: "Timeless", order: 0 }
  - { id: prequel,  label: "Prequel",  order: 10 }
  - { id: spinoff, label: "Spinoff", order: 20 }
  - { id: sequel,   label: "Sequel",   order: 30 }
  - { id: if_route, label: "IF Route", order: 90 }

canons:
  - canon
  - semicanon
  - what_if
  - parody
  - noncanon
  - draft

entity_kinds:
  - core
  - variation
  - equipment
  - summon
  - module
  - story
  - world
  - stub

entry_kinds:
  - profile
  - rule
  - episode
```

* Space `order` values by `10` so intermediate timelines (`15`, `25`, etc.) can be inserted without renumbering existing entries.

---

## 3. `UHEADER/1` (`*_header.yaml`)

Minimal manifest and link graph. Do **not** store character-sheet metadata here.

| Key | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `magic` | string | Yes | Must be `"UHEADER/1"` |
| `id` | string | Yes | Unique opaque entity ID (`^[a-z0-9_-]+$`, no `__`) |
| `kind` | enum | Yes | `core \| variation \| equipment \| summon \| module \| story \| world \| stub` |
| `files.main` | string \| null | No | Relative path to `*_main.xml` (optional/nullable for `module` or `stub`) |
| `files.source` | string \| null | Yes | Relative path to `*_source.yaml` (same directory) |
| `relations.includes` | array | Yes | **Computation / active data links** (`{ ref, role }`). No `base` inheritance. |
| `relations.imports` | array | Yes | **Narrative rendering links** (`{ ref, mode }` or `{ id, mode, stub: true }`). |

### Relation Enums

* `includes[].role`: `equip | summon | ammo | spawn | delta | mechanic | member | variant`
* `imports[].mode`: `alias | summary | full` (default: `alias`)

### `include` vs `import` Boundary Rules

* **Strict One-Way Separation:**
  * `includes`: Joins active computation (`<uses-action>`, `combat`, shared `delta` modules). Included units do not need to be repeated in `imports` solely for `<ref>` tags.
  * `imports`: Read-only narrative rendering (`<ref>` alias lookup, summary text, `#anchor` excerpts). An `imports`-only target **cannot** be referenced inside `combat` or `<uses-action>`.
* **Non-Unit `null` Stub Rule:**
  * Do **not** use root-escaping relative paths (e.g., `../../../../README.md`) for meta-gags or unregistered documents.
  * Declare `{ id: README, mode: alias, stub: true }`. On a stub or unregistered speaker/target, the linker emits a warning (`warn`) and initializes:
    `{ id: <id_or_stem>, kind: "stub", aliases: [<raw_label>], sheet: null, combat: null }`

```yaml
magic: "UHEADER/1"

id: voidstorm_boss
kind: core

files:
  main: ./voidstorm_boss_main.xml
  source: ./voidstorm_boss_source.yaml

relations:
  includes:
    - ref: ../voidstorm_aegis/voidstorm_aegis_header.yaml
      role: equip
    - ref: ../voidstorm_astrape/voidstorm_astrape_header.yaml
      role: equip
    - ref: ../wings/wings_header.yaml
      role: delta
  imports:
    - ref: ../../story/messengers_story/messengers_story_main.xml#hell
      mode: summary
    - id: README
      mode: alias
      stub: true
```

---

## 4. `USOURCE/1` (`*_source.yaml`)

Combines writer-facing metadata (`sheet`) and an optional `UDOC/1` combat payload (`combat`).

### 4.1 `sheet` Block

Omitted optional keys default to `null`, `[]`, or `{}`. Loaders normalize missing keys once at ingress.

| Key | Type | Description |
| :--- | :--- | :--- |
| `title` | string \| null | **Epithet/modifier only** (e.g., `"voidstorm"`), paired with `aliases[0]` for full headings while `<ref idx="0"/>` renders the base name cleanly; `null` if unadorned. |
| `aliases` | array\<string \| null\> | **Append-only** integer-indexed table (`[0]` primary base name). Never delete or reorder mid-array; replace retired entries with `null`. Quote values starting with YAML indicators (`*`, `:`, `#`, etc.). |
| `identity` | object | `{ species, age, gender, role }` |
| `affiliation` | object | `{ positions: [], organizations: [] }` (use `[]`, never `[ null ]`) |
| `states` | array\<string\> | Intra-unit state/output labels (e.g., `[sealed, released]`) |
| `palette` | map | `<palette_key>: "#RRGGBB"` or `{ hex: "#RRGGBB", alpha: 0.0..1.0 }`. Source of truth for colors; derived colors are computed at build time. |
| `appearance` | map | Key-value part map referencing `palette` keys: `<part>: { <slot>: <palette_key \| null> }`. Keeps prose free of hardcoded color adjectives. |
| `traits` | array\<string\> | Core personality or constraint keywords |
| `status` | enum | `active \| inactive \| archived \| draft` |
| `custom` | object | World-specific extension map |

```yaml
magic: "USOURCE/1"

sheet:
  title: "voidstorm"

  aliases:
    - "boss"
    - "*Dyēus Ph₂tḗr"

  identity:
    species: null
    age: "midlife"
    gender: "male"
    role: null

  affiliation:
    positions: [ "messengers" ]
    organizations: [ "hell" ]

  states: []

  palette:
    primary: "#000000"
    accent: "#800080"

  appearance:
    uniform:   { base: primary, trim: accent }
    trousers:  { base: primary, belt: accent }
    sandalion: { base: primary, strap: accent }

  traits: []
  status: "active"
  custom: {}

combat: null
```

### 4.2 `combat` Block — Outer Pre-Link Boundary (`null` or `UDOC/1`)

Set `combat: null` for non-combat units or summons whose stats are defined inside their owner's `combat.entities`. When present, **all core rules, field definitions, `limits`, `defines`, `groups`, `templates`/`schema`, `kind`, `default`, `dest`, `fixed`, `places`, `actions`, `sequences`, 64-bit integer clamping, and `SIGKILL` warnings are governed strictly by [`template_schema.md`](./template_schema.md).**

The multi-document linker adds only the following **pre-link** conventions before emitting pure `UDOC/1`:

* **Cross-Unit Keys (`::` -> `__`):** Prior to linking, `applies.dest`, `places.action`, and `actions.on_hit` / `on_impact` may reference `unit_id::key` (e.g., `wings::wings_all_stats`). During linking, `::` is mangled to `__` (`unit_id__key`), or `caller__unit_id__key` when instantiated per caller, converging to `^[A-Za-z0-9_-]+$`.
* **`self` Pre-Link Placeholder (Not a `UDOC/1` Reserved Word):** Reusable `equipment`/`module` fragments may write `caster: self` and `holder: self` in `applies`:
  * **Standalone validation/execution:** Declare `entities.self` explicitly so the fragment validates against pure `UDOC/1`.
  * **When `include`d externally:** The linker substitutes `self` with the caller's existing `entities` key before Stage 2 `UDOC/1` validation.
* **Owner-Owned Summon Pattern:** Consistent with `template_schema.md`'s flat `entities` rule (owner and summon at the same depth; hierarchy resolved at runtime), define the summon key inside the owner's `combat.entities` and keep the summon unit's own `source.yaml` at `combat: null`.

---

## 5. `UMAIN/1` (`*_main.xml`)

Mixed-content XML tree for narrative prose, dialogue, inline entity references, action delegation, and sequence calls. Omit raw color adjectives from prose once mapped to `sheet.palette` and `sheet.appearance`.

### Root & Top-Level Sections

* `<main spec="UMAIN/1" id="<unit_id>" lang="en">`
* `<constraints>` -> `<rule id="..." scope="...">` (hoisted to the top of LLM prompts)
* `<profile>` -> `<entry id="..." era="..." canon="..." kind="profile|rule" order="0">` containing `<text>` and `<details><detail>`
* `<actions>` -> `<action id="..." era="..." canon="..." target-entity="..." combat-ref="..." ref="..." snapshot="refresh-from:<entity_key>" snapshot-mode="current|default">`
  * Child elements: `<effect>` and/or `<uses-action ref="unit_id::action_id" caster="<entity_key>" controller="<entity_key>"/>`
  * `caster` (required): Physical execution entity supplying `UDOC/1` stat snapshots.
  * `controller` (optional): Command, aggro, or narrative owner; ignored by `UDOC/1` arithmetic.
* `<sequences>` -> `<sequence id="..." era="..." canon="...">` containing `<step order="1">`
* `<scenes>` -> `<scene id="..." era="..." canon="..." kind="episode|lines|cut" order="10" render-style="script|novel">` containing `<title>` and `<blocks>`

### Block & Inline Elements inside `<blocks>`

* `<narration>`: Mixed prose, inline `<ref>` tags, or in-scene commentary/meta-gag notes.
* `<dialogue id="..." speaker="..." idx="0" speaker-label="..." state="..." show-speaker="auto|true|false">`:
  * Use `speaker-label` (omitting `speaker`) for unregistered speakers/meta-gags resolved via the `null` stub rule.
  * Child elements (omit unused ones): `<stage-dir>`, `<speech>`, `<thought>` (no outer `()` or `""`—renderers add punctuation).
* `<divider kind="scene-break"/>`
* `<ref id="<unit_id>" idx="0"/>` (empty) or `<ref id="<unit_id>">override text</ref>` (override):
  * Treated strictly as an **IDREF**; validators must exclude `<ref>` from per-file `@id` uniqueness checks.
  * Inner text overrides alias lookup while keeping the link target.
  * Empty `<ref id="..."/>` without `idx` defaults to `sheet.aliases[0]` (fallback: `id`).
  * Missing non-stub `id`, out-of-bounds `idx`, or `null` alias slot fails the build.
* `<seq-ref ns="combat|lore" caster="..." target="..." seq="..." mode="spec|sim"/>`:
  * `ns="combat"` resolves `seq` in `source.yaml#combat.sequences`.
  * `ns="lore"` resolves `seq` in `main.xml#sequences`.
  * `mode="spec"` expands static definitions; `mode="sim"` evaluates stateful deltas.

### Escaping Rules

* Escape `&`, `<`, `>` as `&amp;`, `&lt;`, `&gt;` in normal XML text and attributes.
* Wrap long primary-source excerpts in `<![CDATA[...]]>`.

---

## 6. Dynamic Snapshot Contract (`snapshot-mode="current"`)

When a state-transition `<action>` carries `snapshot="refresh-from:<src>" snapshot-mode="current"`, runtime refreshes `target-entity` using `<src>`'s post-delta current values (exact bounds and `minimum` values per `template_schema.md`):

| Target Field (`target-entity`) | Source (`<src>`) | Note |
| :--- | :--- | :--- |
| `max_hp_default` | `<src>.max_hp_current` | `required: true` stat; post-delta clamped value |
| `damage_default` | `<src>.damage_current` | Same |
| `movement_speed_default` | `<src>.movement_speed_current` | Same |
| `attack_speed_default` | `<src>.attack_speed_current` | Same |
| `max_hp_change`, `damage_change`, `movement_speed_change`, `attack_speed_change` | **`0`** | **Prevents double-counting** (already baked into `*_default`) |
| `tick_speed_change`, `tick_duration_change`, `projectile_aoe_change`, `projectile_duration_change`, `projectile_speed_change` | `<src>.*_change` | `required: false` (`hidden`) groups have no `*_default` slot in `entities.values`; deltas carry over directly (respecting `-99` min for `tick_speed_change`, `-100` for others) |

* **Runtime-owned policies (define per engine/project):** (1) initial `hp_current` on refresh (clamped to `[0, max_hp_current]`, with `lost_hp_current = max_hp_current - hp_current` per `template_schema.md`), (2) damage/status writeback or discard on revert/seal, (3) whether active projectiles/zones keep launch-time snapshots or track refreshes (`UDOC/1` default: launch-time snapshot).

---

## 7. Graph Flattening & Linker Contract (`BFS + visited`)

At build start, collect a single global `id -> header path` symbol table without assuming directory names or `_` prefixes imply ownership. Expand from the entry unit using `#pragma once` (`visited`) semantics:

| Edge | Expansion Scope | Cycle Guard |
| :--- | :--- | :--- |
| `includes` | Emits target unit/module as a sibling `<entity>` (no inline nesting) and links/mangles `combat` fragments | `visited` set (combat links keyed by `(caller, unit_id)`) |
| `<uses-action>` | Resolves only the named `<action>` and its linked `combat` fragment (excludes target profile/scenes) | `visited` set |
| `imports` | Merges only the declared `mode` (`alias` / `summary` / `full`); never traverses child `includes` or `combat` | `(id, anchor)` set; skipped if full unit already included |
| `<ref>` | 0-depth alias/label lookup only (no transitive expansion) | None needed |

* Only in flattened build outputs, namespace internal `@id` attributes as `unit_id::local_id` to prevent ID collisions and pronoun-scope bleed across sibling entities.

---

## 8. `URES/1` (`resource/**/*.xml`)

Domain-grouped references, etymology, motifs, primary-source citations, and design/discarded concepts. Excluded from LLM prompts by default.

* Root: `<resource spec="URES/1" id="<res_id>" domain="<domain>" lang="en">`
* Child: `<item id="<anchor_id>" kind="quote|motif|etymology|source_note|concept" status="active|discarded|archived">`
  * `<terms><term>...</term></terms>`
  * `<note>...</note>`
  * `<excerpt citation="..."><![CDATA[...]]></excerpt>` (optional)
  * `<links><maps-to ref="../../..."/></links>` (`#anchor` targets XML definition `@id` or YAML dot-path)

---

## 9. Build-Time Validation Checklist (Two-Stage)

1. **Stage 1 — Pre-Link (Per-Unit Fragments)**
   * **ID & Naming:** Verify `folder == file prefix == header.id == main.@id`, all match `^[a-z0-9_-]+$`, and zero `__` appear in IDs or keys.
   * **Parse Integrity:** Strict UTF-8 YAML (no duplicate keys, no tabs, quoted indicators) and well-formed XML (`resolve_entities=False`).
   * **Palette & Appearance:** Every hex matches `^#[0-9a-fA-F]{6}$` and every `appearance.<part>.<slot>` points to a declared `palette` key or `null`.
   * **Boundary Enforcement:** Confirm `imports`-only targets are absent from `combat` and `<uses-action>`, and `stub: true` items emit warnings rather than errors.
   * **Cross-Ref & Alias Safety:** Every `files.*`, `relations.*`, `<maps-to>`, `<uses-action>`, and non-stub `<ref>` resolves; `sheet.aliases` remains append-only in VCS diffs.
2. **Stage 2 — Post-Link (Flattened Output)**
   * **Pure `UDOC/1` Compliance:** After `::` -> `__` mangling and `self` substitution, validate the merged `combat` document directly against [`template_schema.md`](./template_schema.md) (`limits`, `defines`, `groups`, `dest`/`fixed` rules, `hidden` read bans, 64-bit clamping, and `SIGKILL` warnings).
   * **Target Emission:**
     * **LLM Prompt (`XML+YAML`):** Hoist `<constraints>`, exclude `resource/`, flatten `includes` into sibling `<entity>` blocks, resolve `<seq-ref>` (`spec` / `sim`), emit hex/palette data cleanly.
     * **Showcase Site (`HTML/CSS`):** Toggle `novel`/`script` speaker visibility via `render-style` and `show-speaker`, render color swatches from `palette`, and expose `resource/` in expandable drawers.

---

## 10. Legacy Markdown Migration Map

| Legacy File / Section | New Location & Role |
| :--- | :--- |
| `*_header.md` (frontmatter table) | `*_source.yaml` -> `sheet` |
| `*_header.md` (`## include` active data vs `## import` / meta refs) | `*_header.yaml` -> `relations.includes` / `relations.imports` (or `stub: true`) |
| `*_source.yaml` (`UDOC/1`) | `*_source.yaml` -> `combat` (governed by `template_schema.md`, plus pre-link `::` / `self`) |
| `*_main.md` (color/outfit descriptions) | `*_source.yaml` -> `sheet.palette` + `sheet.appearance` |
| `*_main.md` (`## prequel` / `spin-off` / `sequel` / `lines`) | `*_main.xml` -> `<scenes>` with `era`, `canon`, `kind` |
| `*_main.md` (`## actions`, `## sequences`) | `*_main.xml` -> `<actions>` (`<uses-action>`, `snapshot`), `<sequences>` |
| `*_main.md` (`## world-building` / `## non-canon`) | `*_main.xml` -> `<profile>` |
| `*_main.md` (`## concept`) | `resource/title_alias_concepts/` (or `resource/_concepts/<topic>_concept.xml`) |
