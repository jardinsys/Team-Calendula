# Import System — Schema & Mapping Plan

## Completed
- ✅ `banner: mediaSchema` added to entity base schema (alter/state/group)
- ✅ `age: String` added to entity base schema
- ✅ `banner: mediaSchema` added to system schema
- ✅ Dead `systemInfo` code removed from preview functions
- ✅ `createSystemFromPayload` handles dryRun entity IDs
- ✅ **PK banner import** — system, members (app+discord), groups (create/update/preview)
- ✅ **Octocon banner import** — system, members (app+discord), groups (create/update/preview)
- ✅ **Octocon system color** — mapped to `system.color`
- ✅ **Octocon group icon** — mapped to `entity.avatar`
- ✅ **SP banner import** — members (create/update), groups (create), preview
- ✅ **SP group icon** — mapped to `entity.avatar`
- ✅ **SP file parser** (`import_simplyplural_file.js`) — switch history, privacy buckets, custom fields (age), metadata IDs
- ✅ **TB group color/description** — mapped on create + update
- ✅ **TB group icon** — mapped to `entity.avatar`
- ✅ `IMPORT_MAPPING_DETAIL.md` — comprehensive field-by-field mapping doc

---

## Phase 1: Importer Field Updates (Quick Wins) — ✅ DONE

### 1a. PluralKit — Add `banner` import ✅
| Source Field | Target | Notes |
|---|---|---|
| `pkMember.banner_url` | `entity.banner.url` | ✅ Added to create/update (app+discord) |
| `pkGroup.banner_url` | `entity.banner.url` | ✅ Added to create/update/preview |
| `pkSystem.banner_url` | `system.banner.url` | ✅ Was already present |

**Files:** `import_pluralkit.js` — `createAlterFromPK`, `createStateFromPK`, `createGroupFromPK`, preview functions

### 1b. SimplyPlural — Add `age` from custom fields + `banner` ✅
| Source Field | Target | Notes |
|---|---|---|
| SP `customFields["Age"]` | `entity.age` | ✅ Extracted in file parser |
| SP `avatarUuid` (from zip) | `entity.avatar.url` | Already handled |
| SP `banner` (if exists) | `entity.banner.url` | ✅ Added to API + file import |

**Files:** `import_simplyplural.js` — ✅ Done; `import_simplyplural_file.js` — ✅ Created

### 1c. Octocon — Add `banner` import ✅
| Source Field | Target | Notes |
|---|---|---|
| `octoAlter.banner_url` | `entity.banner.url` | ✅ Added to create/update (app+discord) |
| `systemData.banner_url` | `system.banner.url` | ✅ Was already present |

**Files:** `import_octocon.js` — ✅ Done

### 1d. Tupperbox — Add `banner` (if available) + group fields ✅
| Source Field | Target | Notes |
|---|---|---|
| `tupper.banner_url` | `entity.banner.url` | TB export doesn't include banners |
| `tbGroup.color` | `group.color` | ✅ Added to create/update |
| `tbGroup.description` | `group.description` | ✅ Added to create/update |
| `tbGroup.icon` | `group.avatar` | ✅ Added to create |

**Files:** `import_tupperbox.js` — ✅ Done

---

## Phase 2: SP Export Parser (API is down) — ✅ DONE

Since SP API is unreliable, add file-based import for SP exports:
- ✅ Parse `export_*.json` (members, groups, switchHistory, customFields)
- ✅ Map `customFields` → `entity.age` (known) + `metadata.customFields[]` (rest)
- ✅ Map `switchHistory` → shifts
- ✅ Map `private: true` entities → "Private" privacy bucket (auto-created)

**Note:** Avatars from ZIP are referenced by URL if available in the export; ZIP extraction is a future enhancement.

**Files created:** `import_simplyplural_file.js` ✅
**Files modified:** `import_functions.js` (barrel export) ✅

---

## Phase 3: Switch/Front History Mapping

### PK Switches
| PK Field | Systemiser Field | Notes |
|---|---|---|
| `members[]` | `shift.layerId` / fronters | Map member IDs to entity IDs |
| `timestamp` | `shift.timestamp` | Already done |
| `duration` | shift duration | Already done |

### SP Switch History (from export)
| SP Field | Systemiser Field | Notes |
|---|---|---|
| `member` (ID) | shift fronters | Map SP member ID to entity ID |
| `startTime` | `shift.timestamp` | |
| `endTime` | shift end time | |
| `live` | current front | If true, still fronting |

### Octocon Front History
| Octocon Field | Systemiser Field | Notes |
|---|---|---|
| `alter_id` | shift fronters | Already done |
| `time_start` | `shift.timestamp` | Already done |
| `time_end` | shift end time | Already done |

---

## Phase 4: Privacy Bucket Import

SP has `private: true` on members/groups and `buckets[]` arrays.
- Create a "Private" PrivacyBucket during import
- Assign entities with `private: true` to it
- Map SP `buckets[]` to Systemiser privacy buckets

**Files:** `import_simplyplural.js`, `helpers.js` (new `assignPrivateBuckets`)

---

## Phase 5: Custom Fields / Metadata

SP export has `customFields[]` with Age, System Role, Likes, Dislikes, etc.
Options:
1. Store as `metadata.customFields[{ name, value }]` on entities
2. Map known fields (Age → `entity.age`) and store rest as metadata
3. Create a new `customFields` sub-schema

**Recommended:** Option 2 — map known fields, store rest as metadata.

---

## Phase 6: Import Mode → Field Mapping Matrix

| Field | Simple | Intermediate | Advanced |
|---|---|---|---|
| Name | ✅ | ✅ | ✅ |
| Description | ✅ | ✅ | ✅ |
| Avatar | ✅ | ✅ | ✅ |
| Banner | ❌ | ✅ | ✅ |
| Color | ✅ | ✅ | ✅ |
| Pronouns | ✅ | ✅ | ✅ |
| Birthday | ✅ | ✅ | ✅ |
| Age | ❌ | ✅ | ✅ |
| Proxy tags | ✅ | ✅ | ✅ |
| Groups | ✅ (auto) | ✅ (select target) | ✅ (per-group) |
| Switch history | ✅ | ✅ | ✅ (toggle) |
| Privacy buckets | ❌ | ❌ | ✅ |
| Custom fields | ❌ | ❌ | ✅ |
| Entity type (alter/state) | auto-detect | auto-detect | per-entity select |

---

## Phase 7: Preview Enhancements

The preview should show:
- Entity count with type breakdown (alters vs states)
- Group count
- Switch history count
- Banner availability indicator
- Age availability indicator
- Privacy bucket assignments

---

## Phase 8: Legacy Import Tier (frontend + backend) — PLANNED

Some sources are defunct or dying but users still hold their export files. Keep them importable under a separate **"Legacy & discontinued apps"** section in the import picker instead of hiding them or mixing them into the main list.

### Status classification (Dec 2026)

| Source | Tier | Reason | Surviving import path |
|---|---|---|---|
| PluralKit | active | API alive | API + file (unchanged) |
| Tupperbox | active | bot export works | file only (unchanged) |
| **Simply Plural** | **legacy** | servers shut down **July 1, 2026** (Apparyllis official) | **file only** (`export_*.json` + avatar zip) — file parser already built |
| **Octocon** | **legacy-probable** | shutdown reported, not independently verified | keep API + file for now; flip to file-only once shutdown confirmed |
| **Berrytree** | **legacy-defunct** | unpublished from Play (July 2026), server unreachable since ~Aug 2026 | pre-saved JSON exports only — either via PluralPort Converter output (no new parser) or direct `berrytree` JSON parser (later) |

### Frontend changes (`ImportPage.jsx`, `RegistrationImportPage.jsx` — the `SOURCES` array)

1. Add `tier: 'active' | 'legacy'` to each source entry (default `'active'`).
2. Source picker renders two groups: the main list, then a **collapsed "Legacy & discontinued apps"** section with a one-line status note per source (e.g. "Simply Plural shut down July 2026 — file exports still import fully").
3. Simply Plural: remove/disable the `api` method (render disabled with tooltip "SP servers shut down Jul 1, 2026"); keep file + avatar zip methods.
4. Octocon: keep both methods + status note; single flag flip when confirmed dead.
5. Berrytree: new legacy source entry, **file-only**, accepting both raw Berrytree JSON and PluralPort-converted files (auto-detect routes `pluralport_version` payloads to the PluralPort importer when it exists).
6. Legacy section help text links to the "Where do I get my export?" docs per app.

### Backend changes (`api/routes/import.js`, `import_functions.js`)

- Add `'berrytree'` to `validSources` (file-only) when the parser lands; `'pluralport'` likewise.
- SP **API** path: keep the code but return a clean 410-style error ("Simply Plural servers shut down July 1, 2026 — use a file export from before shutdown") instead of a confusing timeout/500. Cheap, prevents dead-end UX.
- No other behavior change: file parsers for SP/Octocon are unaffected by their parent apps' status.

---

## Open Questions

1. **SP `customFields` mapping** — Should we map all known fields (Age, System Role, etc.) or just Age?
2. **SP `switchHistory` format** — The export has `member` as a MongoDB ObjectId string. Need to map to our entity IDs.
3. **Banner upload** — Should banners go through R2 like avatars, or stay as external URLs?
4. **Age field type** — String (flexible) or Number (strict)? SP uses text, so String is safer.
5. **Privacy bucket creation** — Auto-create "Private" bucket during import, or let user configure?
