# Import Sources Research — Other Plural Apps

Researched Dec 2026. Companion to `IMPORT_MAPPING_PLAN.md` + `IMPORT_MAPPING_DETAIL.md` (which cover the four **already wired** sources in field-by-field depth).

**TL;DR:** The plural-app ecosystem is mid-shakeout — **Simply Plural shut down July 1, 2026** (Apparyllis official; Octocon shutdown also reported), **Berrytree was pulled from Google Play** (live only ~18 days, until July 2026; server unreachable since ~August 2026) and its dev now ships **Anchor Plural** on iOS — and the ecosystem is converging on **OpenPlural / PluralPort** (draft v0.1) as the interchange format. One OpenPlural importer for us covers PluralSpace, Ourcana, Oceans Symphony, Sheaf + converter outputs from Ampersand/Berrytree in a single parser. Best direct targets beyond that: **Sheaf** (JSON v2, closest shape to ours), **Plural Star** (tiered front model → our Layers), **Plural Log** (own JSON), **Lighthouse** (rich CSV profiles).

## Ecosystem context (Dec 2026)

| Event | Verified? |
|---|---|
| Simply Plural servers shut down July 1, 2026, 9PM CEST | ✅ apparyllis.com + status.apparyllis.com — our SP **file** importer keeps working on pre-shutdown exports; the SP **API** importer is dead |
| Berrytree unpublished from Google Play (18 days on store, until July 2026); server unreachable since ~Aug 2026 | ✅ appbrain.com; only pre-saved server-generated JSON exports are recoverable |
| Mass migration to PluralSpace, Ourcana, Ampersand, Plural Log, Plural Star, HiveMind | ✅ multiple "SP alternatives" roundups |
| Octocon shutdown announced | ⚠️ reported in research, not independently verified — re-check before deprecating our Octocon importer |
| OpenPlural/PluralPort v0.1 convergence (adopters: Prism, Sheaf, PluralSpace, Oceans Symphony, Ourcana) | ✅ spec repo + adopter statements |

**Frontend plan:** SP, Octocon, and Berrytree move into a planned **"Legacy & discontinued apps"** tier in the import picker (file-only for SP; Octocon pending shutdown confirmation; Berrytree pre-saved files / converter output). Full spec: `IMPORT_MAPPING_PLAN.md` → **Phase 8: Legacy Import Tier**.

---

## Systemiser object map (what connects to what)

Targets for every mapping below. Objects and their connections:

| Object | Schema | Connects to |
|---|---|---|
| **System** | `schemas/system.js` | Owned by **User** (`user.systemID`); contains `front.layers[]`; holds `privacyBuckets[]` |
| **User** | `schemas/user.js` | Owns System; `friends[]`, `friendRequests[]`, `notes.notes[]`, `blocked[]` |
| **Alter** | `schemas/alter.js` | `systemID` → System; `groupsIDs[]` ↔ Group.alterIDs; `states[]` ↔ State.alters; `proxy[]`; `setting.privacy[]` → PrivacyBucket; `metadata.pluralKitId / simplyPluralId / octoconId` for dedup |
| **State** | `schemas/state.js` | Same base as Alter; `alters[]` ↔ Alter.states; `groupIDs[]` ↔ Group.stateIDs |
| **Group** | `schemas/group.js` | `systemID` → System; `alterIDs[]` ↔ Alter.groupsIDs; `stateIDs[]` ↔ State.groupIDs |
| **Shift** | `schemas/front.js` `shiftSchema` | Referenced by `layer.shifts[]` (Layer); `s_type`/`ID`/`type_name` → entity (Alter/State/Group); `statuses[]` time-based status/battery/caution; `startTime`/`endTime` |
| **Layer** | `schemas/front.js` `layerSchema` | Lives in `system.front.layers[]`; holds `shifts[]`, layer-level status/battery/caution |
| **PrivacyBucket** | `schemas/settings.js` | `system.privacyBuckets[]`; entities point at it via `setting.privacy[].bucket`; friends assigned per bucket |
| **Note** | `schemas/note.js` | `user.notes.notes[]`; content → R2 `.md` (mediaSchema) + `contentPreview`; entity tags/attribution |
| **Message** (proxied msg) | `schemas/message.js` | Entity + system + Discord webhook message IDs |
| **Guild** | `schemas/guild.js` | Server-side settings, log channel, admins |
| **Trigger** | `TigerLily/schemas/trigger.js` | Embedded in `entity.caution.triggers[]` |
| **Entity shared base** | `schemas/entityBase.js` | name{indexable, display, aliases}, description, color, avatar, banner, age, signoff, caution, condition, proxy[], `metadata.customFields[]`, `customAttributes[]` |

Entity→media paths that importers can populate: `avatar`, `banner`, `discord.image.avatar/banner/proxyAvatar`, per-server `discord.server[].avatar/banner/proxyAvatar`, `mask.avatar`. All route to R2 with `bucket` = `app`|`discord`.

---

## ⭐ Priority 1: OpenPlural / PluralPort (shared format — one importer, many apps)

- **Spec:** <https://pluralport.com/format> · repo <https://github.com/PluralPort/spec> (apps matrix: `apps.md`, per-app docs `docs/apps/*.md`)
- **Converter:** <https://pluralport.github.io/pluralport-converter/> — browser tool that turns each app's native export into a PluralPort file (its source mappings double as reference implementations)
- **Status:** draft v0.1 (early, may change; Prism + Sheaf maintainers committed to adopting)

Envelope: JSON with `producer`, `capabilities.modules`, and module arrays: `systems[]`, `members[]`, `groups[]`, `front_periods[]`/`front_events[]`, `notes[]`, `assets[]`, plus `taxonomy[]`, `extensions` (namespaced app-specific fields), `source_refs` (original IDs), `warnings[]`.

**Registered app IDs:** `prism`, `sheaf`, `simply_plural`, `pluralkit`, `octocon`, `plural_star`, `lighthouse`, `openselves`, `ampersand`, `pluralspace`.

### PluralPort → Systemiser mapping (generic)

| PluralPort | Systemiser | Notes |
|---|---|---|
| `systems[]` | System | name, description, color |
| `members[]` | Alter (or State per user choice, like PK importer) | name, pronouns, description, privacy; `source_refs` → `metadata.*Id` for dedup |
| `groups[]` + memberships | Group | `group.alterIDs` via `$addToSet`; group nesting (Prism/Sheaf/Sheaf tags) → flatten with warning (we have no nested groups) |
| `front_periods[]` + assignments | Shift + Layer | one Shift per period; assignments → `s_type`/`ID`/`type_name` via member ID map; open period → current front, no endTime |
| `notes[]` | Note | markdown content → R2 upload (same flow as `POST /api/notes`) |
| `taxonomy[]` role terms | `metadata.customFields[]` or custom attributes | our `role` equivalents live on entity metadata |
| `assets[]` | mediaSchema → R2 | avatar/banner bytes |
| `custom field defs/values` | `metadata.customFields[]` / `customAttributes[]` | definitions → system-level registry, values on entities |
| `privacy` | PrivacyBucket assignment | conservative default; SP-style "Private" bucket |
| `warnings[]` | import report | surface degraded/lost data in preview UI |

**Why this first:** the converter already normalizes Prism, Sheaf, Plural Star, Lighthouse, PluralSpace, OpenSelves, Ampersand and Berrytree exports. One `importpluralport` source (file-based, like `importTupperboxFile`) covers all of them. As app maintainers adopt the format natively, our importer keeps working unchanged.

**Apps that already export OpenPlural natively** (no converter step needed):
- **Ourcana** (ourcana.space — web free, $0.99 mobile, iOS/Android/web) — members "deck", front history, markdown journals, notes, tags, relationships, banners/card images; exports PluralPort with app-specific extension for round-trip; formally pledged free portability forever (ourcana.cards/pledge). Also imports PK/SP/PluralSpace/Florality/Octocon.
- **Oceans Symphony** — local-first React PWA; full OpenPlural v0.1 export ZIP with `openplural.json` + bundled media.
- **PluralSpace** — Settings → Data Export → OpenPlural (queued ZIP: `manifest.json` + `openplural.json` + `media/`). Their import accepts JSON file or ZIP; ours should accept both and treat JSON-only as media-less. (They also have the older GDPR ZIP + a Discord `/export` in PK-v2 or Octocon-full format — both already covered by our existing importers.)
- **Sheaf** — OpenPlural adopter with the most thorough per-section loss-reporting import matrix (worth copying that UX for our preview).

⚠️ Name-confusion hazard: there is also a web app literally called **"Open Plural"** (Rust/Angular, started Mar 2026) with its own JSON export — it has **no relation** to the OpenPlural format and doesn't support it. Detect by content, not filename.

---

## ⭐ Priority 2: Direct parsers (richer than the generic format)

### Sheaf — sheaf-project.org style FastAPI app, open source

**Export:** sync `GET /v1/export` JSON `version: "2"`; async job → zip with `export.json` + `images/<key>` blobs. (github.com/sheaf-project/sheaf)

| Sheaf | Systemiser | Notes |
|---|---|---|
| `system` (name, description, tag, avatar_url, color, privacy) | System | `tag` → discord tag like PK; `privacy` → default bucket hint |
| `members[]` (name, display_name, description, pronouns, avatar_url, color, birthday, `pluralkit_id`, `is_custom_front`, privacy, note) | Alter/State | `pluralkit_id` → `metadata.pluralKitId` (dedup crossover!); `note` → description appendix or custom field |
| `fronts[]` (`member_ids[]`, started_at, ended_at, `custom_status`) | Shift + Layer | **co-fronting is a real member array** — maps directly to one Shift with multiple entities; `custom_status` → shift status |
| `groups[]` (`parent_id`, `member_ids[]`) | Group | nested groups → flatten (warning); membership is ID-based (clean) |
| `tags[]` | — (or `metadata.customFields`) | Sheaf tags are member labels, not groups; don't force into Group |
| `custom_fields[]` + nested `values[]` | `metadata.customFields[]` | text/number/date/boolean/select/multiselect |
| `journals[]` (title, body, member_id, visibility, image_keys) | Note | body markdown → R2; `member_id` → attribution/tag |
| `revisions[]` | — | we rejected note version history; skip with warning |
| board messages, polls, reminders, watch_tokens, uploaded_files | — | no target; skip |
| `images/<key>` (async zip) | mediaSchema → R2 | journal + avatar bytes |

**Effort:** low-medium. Shape is the closest of any app to ours (member-array fronts, ID-based groups, PK cross-refs). Note their exporter is ahead of their importer — don't assume round-trip parity claims hold.

### PluralSpace — pluralspace.app (free web app, Laravel/Postgres)

**Export:** Settings → Data Export → **OpenPlural ZIP** (`manifest.json` + `openplural.json` + `media/` — preferred target, see Priority 1) or the legacy **GDPR ZIP**: `manifest.json` + `data.json` (categories: system, members, fronts, journal_entries, chat_channels, polls, thoughts, member_groups, custom_fields, media_files) + `media/`. Also Discord `/export` → PluralKit datafile v2 or Octocon full JSON (one-way; both formats we already parse). REST API documented at pluralspace.app/developers but marked "Coming Soon" — target the files, not the API.

| PluralSpace | Systemiser | Notes |
|---|---|---|
| `system` (name, slug, description, color, visibility) | System | `slug` → `name.indexable` candidate |
| `members[]` (name, display_name, pronouns-as-single-string, description, color, `role[]` free-text, is_archived, is_custom_front, avatar paths, `groups[]` by **name**, custom_field_values) | Alter/State | pronouns string → split on comma into `pronouns[]`; `role[]` → custom attributes; archived → skip; **no birthday, no banner, no per-member privacy in export** |
| `fronts[]` — one row **per member** per period | Shift + Layer | **collapse rows sharing identical started_at/ended_at** into one Shift with multiple fronters; `is_live` → current front (no endTime); `comment` → shift status; `type`/`type_name` → s_type fields |
| `journal_entries[]` (title, markdown content, `visibility_level` numeric, `members[]` snapshots, date + created_at) | Note | content → R2; members[] → note attribution/tags; visibility_level undocumented → conservative "Private" bucket, stash raw value in metadata |
| `member_groups[]` (name, color, description, `members[{id,name}]`) | Group | membership: use the **group-side ID list** (member-side uses names — fragile); **group hierarchy is lost in the export** (no parent_id despite in-app nesting) → flatten with warning |
| `custom_fields[]` (name, field_type text/date, is_multiple, values) | `metadata.customFields[]` | populated value shape unverified in samples |
| `chat_channels[]`/messages, `polls[]`, `thoughts[]`, `media_files[]` | — | no Systemiser target (our Message schema is Discord-proxy only); skip with warning; `avatar_path` → resolve against `media/` → R2 |

**Effort:** medium. Main hazards: front-row collapsing (heuristic — emit warning), group hierarchy loss, name-based identity in several places.

### Plural Star — open-source React Native app (formerly "Plural Space" — not the same product as PluralSpace)

**Export:** in-app, **category-selective** JSON (`_meta.version "1.2"` + chosen categories). Timestamps are **epoch numbers**, not ISO.

| Plural Star | Systemiser | Notes |
|---|---|---|
| `system` (name, description, avatar, banner) | System | |
| `members[]` (name, pronouns, role, color, description, tags, groupIds, customFields, archived, avatar, banner, sortOrder) | Alter/State | |
| `frontHistory[]` — **tiered**: primary / coFront / coConscious tiers, each with memberIds + mood/note/location/energy | **Shift + Layer** | best structural match to our layer model: primary tier → top layer, coFront → next layer, coConscious → further layer; mood/energy → shift status/battery |
| `journal[]` (title, body, authorIds, hashtags, per-entry password, epoch timestamp) | Note | hashtags → note tags; password-protected → import to private bucket |
| `groups[]` (id, name, color — flat; membership on `member.groupIds`) | Group | |
| `customFieldDefs[]` + values (12 types incl. dateRange, toggle, color, monthYear) | `metadata.customFields[]` | |
| `avatars{}` / `banners{}` dicts keyed by member ID | mediaSchema → R2 | image bytes exported separately |
| chatChannels/chatMessages, noteboards, polls, customMoods, palettes, settings | — | skip |

**Effort:** medium. The tiered front model maps unusually well onto our Layers.

### Prism — local-first Flutter app

**Export:** encrypted `.prism` JSON envelope (user supplies password). Fronting is per-member intervals + separate `sleepSessions`.

| Prism | Systemiser | Notes |
|---|---|---|
| `systemSettings` (system name, description, accent color, terminology settings, custom terminology) | System (+ `systemSynonym`/`alterSynonym` if present!) | terminology maps to our Terminology System |
| `headmates[]` (name, displayName, pronouns, emoji, age, birthday, `profilePhotoData`, custom color, `pluralkitUuid/Id`, `proxyTagsJson`, isActive/isAdmin) | Alter/State | PK cross-refs again; emoji → could seed signoff |
| `frontSessions[]` (startTime, endTime, headmateId, notes, confidence, sessionType) | Shift | overlapping intervals = co-fronting; sessionType sleep → skip |
| `memberGroups[]` (parent group ID — **hierarchical**) | Group | flatten with warning |
| `customFields[]` + `customFieldValues[]` | `metadata.customFields[]` | |
| `notes[]` (title, body, color, memberID, date) | Note | |
| conversations/messages (chat), member board posts, polls, habits, reminders, friends, sleepSessions | — | skip; board posts aren't even in the export envelope |

**Effort:** medium-high — must handle encryption (ask user for password), Flutter/CamelCase fields.

### Lighthouse — writelighthouse.com (Node/Express, open source)

**Export:** `GET /api/user/export/:id` → **ZIP of CSVs** (`alters.csv`, `journals.csv`, `posts.csv`, `systems.csv`, + non-core tables). Also a narrow **token API** (`GET /api/members/:id`, `/api/systems/:id`, `/api/journals/:id`) with read/write, per-area permissions.

| Lighthouse | Systemiser | Notes |
|---|---|---|
| `alters.csv` — very rich: name, **triggers**, age text, likes, dislikes, job/role, safe place, wants, accommodations, notes, type, pronouns, birthday, first noted, gender, sexuality, source, **front tells**, relationships, color, species, nickname, image URL/blob + header image, SP + PK IDs, archived, up to 5 subsystem IDs | Alter/State | **triggers → our Trigger schema** (`caution.triggers[]`) — best trigger data of any source; front tells/relationships/species → `customAttributes[]`; SP/PK IDs → metadata dedup |
| `journals.csv` + `posts.csv`, `communalJournals.csv` | Note | feeling → could map to note mood/tag |
| `systems.csv` (sys_alias, icon, description, `subsys_id` parent) | System | subsystems-as-parented-systems → flatten (we're one-system-per-user) |
| `innerWorlds.csv`, `rules.csv`, `wishlist.csv`, `bdaPlan.csv` | — (or Notes) | BDA plans = before/during/after safety plans — could import as private Notes if wanted |
| forum tables (`categories`, `threads`, `threadPosts`) | — | community surface, skip |
| fronting | — | **stubbed** in their source; no switch history to import |

**Effort:** medium (CSV parsing + base64/AES-decoded fields are already decoded in their exporter). Great richness for alter profiles.

### Plural Log — plurallog.com (free, iOS + Android, offline-first)

**Export:** own JSON export file. Web converter at conversion.plurallog.com reads SP/PK exports (migration destination). Encrypted on-device; optional E2E-encrypted federation via community relay. No public API.

| Plural Log | Systemiser | Notes |
|---|---|---|
| member profiles (pronouns, roles, custom fields, images) | Alter/State | |
| front tracking + co-fronts, timeline + switch notes | Shift + Layer | |
| journal (author attribution, emotion tags, markdown) | Note | emotion tags → note tags |
| polls, mood/activity analytics | — | skip |
| per-friend sharing permissions | PrivacyBucket hint | |

**Effort:** low-medium — frequently recommended as the "no server, can't shut down on you" SP replacement, so users will show up with these files.

### Anchor Plural — anchorplural.org (free iOS, by Berrytree LLC — Berrytree's successor)

**Export:** full own export **or a PluralKit-format export** — meaning **our existing PluralKit file importer already handles it today**. Also imports SP/PK/Octocon/Ampersand/Plural Star/Plural Log. Objects: members, nested groups, fronting + period statistics, shared safety plan, journal, polls, check-in reminders, custom fields.

**Effort: zero** — document it in the UI as "use Anchor Plural's PluralKit-format export with source: PluralKit". Nested groups won't come through PK format (PK groups are flat) — fine.

### Masquerade (Stoat bot) — Discord-style proxy bot for Stoat

Members-only JSON export (name, display name, avatar, color, proxy tags). Same shape territory as Tupperbox members — could reuse the TB member-parsing logic with a thin adapter. Low effort, tiny scope, only worth it on request.

### Open Plural (app) — hosted web app, Rust/Angular

Own JSON export + import (members, privacy buckets, custom fields, folders, polls, gallery albums) + SP importer. **Not related to the OpenPlural format** despite the name. If users arrive with its JSON, a small dedicated parser or a `extensions`-style pass-through; low priority.

---

## Priority 3: watchlist

OpenSelves and Plurality-app.com are covered in the ❌/partial table below — no export surfaces to parse today, both trivial to add if they ever ship one.

---

## ❌ / partial: no good general import route

| App | What it is | Status |
|---|---|---|
| **Berrytree** (berrytree.app / .co — domains unresolved) | Android app + Discord bot pair; berries (alters) with custom fields, system maps, relationship maps, sub-systems, reminders, front logs | **DEFUNCT** — pulled from Play (18 days, until July 2026), server unreachable since ~Aug 2026. Dev (BERRYTREE LLC) moved to **Anchor Plural** (iOS). Only recoverable data: pre-saved server-generated JSON exports (single doc, ~27 sections incl. front_entries, custom_statuses, folders, sub_systems, relationships, map_nodes, privacy_buckets, field_templates). The PluralPort Converter + Sheaf's experimental importer already parse those files — so supporting the OpenPlural importer gets legacy Berrytree files *for free via the converter*. A direct Berrytree-JSON parser would only matter for users who don't want to use the browser converter; Sheaf's per-section loss reporting is the model. |
| **Ampersand** (ampersand.moe — codeberg.org/Ampersand/app, AGPL, alpha→0.2.0) | Offline-first tracking + journaling: nested systems, custom fronts, fronting intervals w/ influencing member + presence ratings, typed tags, custom fields, journals, board msgs + polls, assets | **Partial.** `.ampar` msgpack stays a self-backup, but **since 0.2.0 there's a generic JSON export in Ampersand's own schema** that third-party tools (incl. the PluralPort Converter) can read. So: OpenPlural importer covers it via converter; a direct parser is possible since the schema is inspectable on Codeberg. Historically struggled with very large systems. |
| **HiveMind (Multiplicity)** | Sideload Android/desktop app (Tumblr + Google Drive distribution); members, fronting, groups-as-subsystems/polycules, relationships, custom fields, internal messaging | Own "Multiplicity" backup files exist but are for app-version transfer; interop status **unconfirmed**; imports limited to HiveMind/TB/PK files; known import losses even on its own side (avatars, custom field data, front histories). Confirm coverage with the dev before building anything. |
| **OpenSelves** (github.com/FreckleQueens/OpenSelves) | Offline-first (IndexedDB + sync): members + per-member front intervals only | **No export file exists.** Shape inferred from sync DTOs. Trivial importer whenever they ship an export; nothing to parse today. |
| **Plurality** (plurality-app.com) | Free, local-first mobile; imports SP; PK-sync + webhooks outward | No documented own export file. Good philosophy reference (privacy buckets, dedup-on-reimport). Watch for an export feature. |
| **PluralMe** (iOS) | Members w/ custom fields, org structure, front history, internal channels, polls, per-member notes | Export **unconfirmed** beyond on-device storage; front history/channels/polls/notes are IAP-gated. Skip until confirmed. |
| **imPlural** | Hosted web app; members, custom fronts, fronting notifications; accessibility-focused | Imports SP; own export **unconfirmed** (only "promised"). Low priority. |

---

## Suggested roadmap

1. **Add OpenPlural/PluralPort file import** (`source: 'pluralport'`, file-only like Tupperbox) — one importer, and it natively covers **PluralSpace, Ourcana, Oceans Symphony** exports plus converter outputs from **Ampersand, Berrytree (legacy files), Plural Star, Lighthouse, Prism, OpenSelves**. Future-proof: apps keep adopting it (PluralSpace, Prism, Sheaf, Ourcana, Oceans Symphony already have). Detect `pluralport_version` / `openplural.json` inside a ZIP for auto-detect.
2. **Sheaf direct parser** — closest native shape (member-array co-fronts, PK cross-refs map straight onto our metadata dedup); sync JSON or async zip for images.
3. **PluralSpace GDPR ZIP** — parse `data.json` + collapse front rows + prefer group-side membership IDs; emit warnings for hierarchy loss and `visibility_level`. (The OpenPlural path may make this optional — build only if users arrive with GDPR-era exports.)
4. **Plural Star JSON** — tiered front history → Layers is a genuinely good fit.
5. **Plural Log JSON** — simple, no-server SP replacement; its users will need somewhere to go.
6. **Lighthouse CSV ZIP** — only if we want the rich alter-profile fields + Trigger import; fronting absent so no shift history. Note: hosted instance closed new sign-ups Sep 2026.
7. **Prism** — worth it for the terminology + PK proxy tags, but requires decrypting `.prism` (password prompt UX).
8. **Berrytree legacy JSON (direct)** — only if users with pre-saved files don't want to use the browser PluralPort Converter; model per-section loss reporting on Sheaf's importer.
9. ~~Ask Berrytree's dev~~ — moot; the app is defunct and the dev's successor app (Anchor Plural) exports PluralKit format, which our **existing PK file importer handles today**. Worth a UI hint: "Anchor Plural users → choose the PluralKit-format export and use source: PluralKit".

Auto-detect order for file drops: `pluralport_version` or ZIP containing `openplural.json` → OpenPlural/PluralPort (covers PluralSpace, Ourcana, Oceans Symphony + converted files); `manifest.json` + `data.json` → PluralSpace GDPR; `_meta.version` → Plural Star; `version: "2"` + `system`/`members`/`fronts` → Sheaf; PK-shaped JSON → PluralKit (also catches Anchor Plural's PK-format export); `.prism` binary/encrypted → Prism; `*.csv` set → Lighthouse; Tupperbox/SP/PK/Octocon detection unchanged. **Detect by content, not filename** — the "Open Plural" app's JSON has a misleadingly similar name and is an unrelated format.
