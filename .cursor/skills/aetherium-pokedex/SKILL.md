---
name: aetherium-pokedex
description: Maintain and extend the nafiul-earth/aetherium-pokedex repository. Use when adding or editing Pokémon, fusion, astral, cyber, or original entries; evolving the Pokémon JSON schema; changing the React catalogue or detail UI; modifying Gemini lore or team-resonance features; validating contributions; or preparing a deployment.
---

# Aetherium Pokédex

## Goal

Make repository changes that preserve the project’s schema-driven architecture, celestial visual language, graceful AI fallbacks, and contribution workflow.

Repository: `nafiul-earth/aetherium-pokedex`

## Operating principles

1. Treat `data/pokemon/*.json` as the catalogue source of truth.
2. Prefer reusable schema and component changes over per-Pokémon hardcoding.
3. Keep JSON Schema, TypeScript types, normalization, documentation, and UI consumers synchronized.
4. Preserve static-site behavior: GitHub Pages has no Express backend, so AI features must retain procedural fallbacks.
5. Keep `GEMINI_API_KEY` server-side. Never place secrets in client code, committed files, or examples.
6. For content-only contributions, avoid unrelated React, dependency, workflow, or server refactors.
7. Preserve the celestial/aetheric product voice without sacrificing accessibility or clarity.

## Repository map

Read the files relevant to the task before editing:

- `data/pokemon/*.json` — one source record per Pokémon
- `data/pokemon/_schema.json` — JSON Schema for catalogue records
- `data/pokemon/README.md` — field-to-UI documentation
- `data/catalog.json` — catalogue metadata and default team IDs
- `CONTRIBUTING.md` — naming, submission, asset, and review rules
- `src/data/loadPokemonCatalog.ts` — eager JSON loading and record normalization
- `src/data/curatedPokemon.ts` — exported catalogue, default team, tier resolution, and type glows
- `src/types.ts` — runtime TypeScript models
- `src/App.tsx` — catalogue state, search, filters, local persistence, and team limit
- `src/components/PokemonCard.tsx` — catalogue presentation
- `src/components/DetailView.tsx` — detail presentation, cry playback, and lore display
- `src/components/TeamBuilder.tsx` — six-member team experience
- `src/components/Transmitter.tsx` — locally added entries
- `src/lib/aethericApi.ts` — frontend API calls with static fallbacks
- `src/lib/aethericFallbacks.ts` — procedural lore and resonance fallbacks
- `server.ts` — Express routes and server-side Gemini calls
- `package.json` — development, validation, build, and start commands

## Classify the task

Choose the smallest applicable workflow:

- **Content-only:** add or correct a Pokémon JSON record, artwork, or cry.
- **Schema evolution:** add, rename, remove, or change a record field.
- **UI behavior:** modify catalogue, detail, filtering, team, navigation, or responsive behavior.
- **AI/server:** modify Gemini prompts, response schemas, endpoints, or fallbacks.
- **Deployment:** change static GitHub Pages or full Express hosting behavior.

A task may use more than one workflow. Complete all affected workflows before final validation.

# Workflow A: Add or edit a Pokémon entry

## 1. Read the contract

Read:

- `data/pokemon/_schema.json`
- `data/pokemon/README.md`
- `CONTRIBUTING.md`
- one similar existing record

Do not invent a different record shape when the current schema supports the request.

## 2. Choose identity and filenames

Use:

- JSON: `data/pokemon/NNNN-slug.json`
- Artwork: `public/assets/pokemon/NNNN-slug.png` or `.webp`
- Cry: `public/assets/pokemon/NNNN-slug.ogg` or `.mp3`

Rules:

- Keep the same `NNNN-slug` stem across JSON, artwork, and cry.
- Use a unique integer `id`.
- For custom, fan-made, fusion, astral, cyber, or original entries, prefer IDs `>= 9000`.
- Use a lowercase, hyphenated slug.
- Do not overwrite an existing national or catalogue ID.

## 3. Populate required fields

The current JSON Schema requires:

- `id`
- `name`
- `types`
- `stats`
- `height`
- `weight`
- `description`

Project convention expects six stat rows:

- `HP`
- `Attack`
- `Defense`
- `Sp. Atk`
- `Sp. Def`
- `Speed`

Each row has `name`, `value`, and `max`.

Use PokeAPI measurement units:

- `height`: decimetres; UI displays `height / 10` metres
- `weight`: hectograms; UI displays `weight / 10` kilograms

Use lowercase type strings. Confirm that every custom type has an intentional visual fallback or a matching entry in `TYPE_GLOWS`.

## 4. Add optional authored content

Supported optional fields include:

- `image`
- `cry`
- `sprite`
- `originLore`
- `ability`
- `nature`
- `divineTier`
- `lore`

When `image` exists, it is resolved from `public/assets/pokemon/`.
When `image` is absent, `sprite` may provide a remote fallback.
When both are absent, the loader derives the official-artwork URL from the numeric ID.

A complete `lore` object contains:

- `originEpoch`
- `celestialConcordance`
- `aethericFrequency`
- `resonanceRating`
- `divineTier`
- `quantumResonators`

Each quantum resonator has `name` and `description`.

Static `lore` prevents an unnecessary Gemini request for that entry.

## 5. Handle fusion and transformed concepts

For a fusion, astral form, cyber form, or other transformation:

- Give the result an independent identity, not only a combined image.
- Explain the concept through `description` and `originLore`.
- Choose types, ability, nature, tier, measurements, and stats deliberately.
- Keep claims clearly fictional and consistent with the Aetherium universe.
- Credit only artwork and text that the contributor owns or is permitted to use.

Do not add undocumented fields such as source Pokémon or inherited traits unless the task also performs the schema-evolution workflow.

## 6. Check authorship support before promising it

`CONTRIBUTING.md` documents an `author` field, but the current normalized TypeScript model may not propagate every documented field.

Before claiming that authorship appears in the UI, verify all of the following:

- `_schema.json` declares `author`
- `PokemonRecord` includes it
- `Pokemon` includes it
- `normalizePokemonRecord()` maps it
- the intended component renders it

When any layer is missing, either omit the claim or implement the field end-to-end using Workflow B.

## 7. Keep content-only changes narrow

A normal content PR should contain only:

- one JSON record
- matching artwork
- optional cry
- directly necessary documentation corrections

Do not refactor components or dependencies in a content-only contribution.

# Workflow B: Evolve the Pokémon schema

A schema change is incomplete until every relevant layer agrees.

## 1. Design the field

Specify:

- field name
- JSON type
- required or optional
- default or fallback
- UI purpose
- migration behavior for existing records
- whether it applies to every record or a subtype such as `fusion`

Prefer optional, backward-compatible fields unless the feature truly requires a migration.

For subtype-specific data, prefer a nested object such as:

```json
{
  "fusion": {
    "sourceOne": "Dialga",
    "sourceTwo": "Arceus",
    "inheritedTraits": {
      "sourceOne": ["metallic armour", "temporal energy"],
      "sourceTwo": ["golden ring", "creator mythology"]
    },
    "newIdentity": "Temporal Apex"
  }
}
```

Do not make subtype fields required for standard catalogue entries.

## 2. Update every schema layer

Inspect and update, as applicable:

1. `data/pokemon/_schema.json`
2. `data/pokemon/README.md`
3. `CONTRIBUTING.md`
4. `src/data/loadPokemonCatalog.ts`
   - `PokemonRecord`
   - normalization and fallback logic
5. `src/types.ts`
   - `Pokemon` or a new nested interface
6. UI components that consume or display the field
7. filters, search, sorting, or persistence using the field
8. example/template records
9. all existing records when the field becomes required

Never update only the JSON Schema or only the TypeScript interface.

## 3. Preserve compatibility

- Existing records must still load unless the change includes a complete migration.
- Optional nested objects must be guarded in the UI.
- Avoid per-ID branching.
- Keep catalogue loading generic: adding a valid JSON file should not require editing `curatedPokemon.ts`.
- When changing localStorage shapes, use a new versioned key or a safe migration.
- Confirm fresh catalogue records take precedence over stale cached copies.

# Workflow C: Change the React experience

## Data rules

- Read Pokémon content from `CURATED_POKEMON` or the normalized library.
- Do not hardcode individual Pokémon content in components.
- Derive types and tiers from the library.
- Keep team membership unique and capped at six.
- Preserve immediate state updates after adding or removing an entry.
- Keep `data/catalog.json` as the default-team configuration source.

## Visual rules

Preserve the existing language:

- cosmic dark surfaces
- translucent glass panels
- solar-gold emphasis
- aether-cyan and nebula accents
- serif display headings
- compact monospace system labels
- restrained orbital and floating motion

Do not let theme styling replace semantic markup or readable contrast.

## Interaction rules

For every changed interaction, verify:

- keyboard access
- visible focus
- mobile layout
- loading state
- empty state
- error state
- disabled state
- duplicate-action prevention
- clear recovery after failure

Give icon-only controls an accessible label or equivalent text.

# Workflow D: Change Gemini or server behavior

## Current architecture

The Express server exposes:

- `POST /api/gemini/analyze`
- `POST /api/gemini/team-resonance`

The frontend calls these through `src/lib/aethericApi.ts`.

On GitHub Pages, the Express routes do not exist. Frontend calls must therefore continue to return procedural fallbacks instead of breaking the UI.

## Rules

- Keep `GEMINI_API_KEY` on the server.
- Validate request bodies before generation.
- Keep server response schemas synchronized with TypeScript response interfaces.
- Preserve deterministic fallbacks for missing keys, network failures, invalid responses, and static hosting.
- Parse structured output defensively.
- Do not remove authored static lore in favor of an unnecessary API call.
- Avoid exposing full team or catalogue data when only selected fields are needed.
- Keep generated text concise enough for the existing UI.

When changing an AI response shape, update:

1. `server.ts` response schema
2. `src/types.ts`
3. `src/lib/aethericFallbacks.ts`
4. `src/lib/aethericApi.ts`
5. consuming components
6. any authored static `lore` examples

# Workflow E: Build and deployment

## Development

Use the repository’s package manager and lockfile.

Typical commands:

```bash
npm install
npm run dev
```

The development command starts the Express server with Vite middleware at port 3000.

## Validation

Run at minimum:

```bash
npm run lint
npm run build:pages
```

Also run the full server build for server or Gemini changes:

```bash
npm run build
```

When dependencies are already locked, prefer the clean-install command appropriate to the existing lockfile.

## Deployment distinction

- `npm run build:pages` creates the static Vite application for GitHub Pages.
- Static GitHub Pages cannot host the Express API.
- `npm run build` also bundles `server.ts` to `dist/server.cjs`.
- `npm start` runs the production Express server.

Do not claim that Gemini server calls work on GitHub Pages. The published static app relies on authored lore or frontend procedural fallbacks unless a separate backend is deployed.

# Validation checklist

## Content

- JSON parses successfully.
- The filename stem matches local assets.
- The ID is unique.
- Required fields are present.
- Types are lowercase.
- Six conventional stats are present and numeric.
- Height and weight use the expected units.
- Local asset paths and filename casing are exact.
- Custom content fits the celestial/aetheric tone.
- Rights and attribution have been considered.

## Schema

- JSON Schema, docs, TypeScript, normalizer, and UI agree.
- Existing records remain compatible or are migrated.
- Optional fields are guarded.
- No per-Pokémon hardcoding was introduced.

## UI

- Search and filters still work.
- Detail view renders the changed record.
- Team add/remove behavior remains unique and capped at six.
- Mobile and keyboard behavior are usable.
- Loading, empty, error, and disabled states are visible.

## AI/server

- No key is exposed to the client or repository.
- Static hosting fallback still works.
- Server response shape matches the frontend type.
- Failure paths preserve user selections and allow recovery.

## Commands

- `npm run lint`
- `npm run build:pages`
- `npm run build` when server behavior changes

# Final response format

Report:

1. What changed
2. Why it changed
3. Files changed
4. Schema or compatibility impact
5. Validation performed and results
6. Remaining risks, deployment differences, or manual checks

Do not state that a field, feature, deployment, or test works unless it was actually verified.
