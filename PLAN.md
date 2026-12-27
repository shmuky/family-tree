# Berkowitz Family Tree — Highest-Level System Plan

**Target:** `tree.shmuky.dev` (GitHub Pages, repo `shmuky/family-tree`)
**Principle:** Data is the product. The website is one rendering of a versioned, cited, evidence-graded dataset that agents can extend without touching code.

---

## 0. Architecture in one picture

```
research agents ──► intake/*.md (claims) ──► review ──► data/*.yaml (truth)
                                                            │
                              schema validation (ajv) ◄─────┤
                                                            ▼
                                              build.mjs (local, Node)
                                                            │
                          ┌──────────────┬──────────────────┼───────────────┐
                          ▼              ▼                  ▼               ▼
                     dist/ static    GEDCOM 7 export   search index    PDF/print
                     site (Pages)    (.ged download)   (JSON, gz)      stylesheet
```

- **No backend, no database server, no CI dependence.** GitHub Actions is billing-locked → build locally, push `dist/` output (or root) to `main`. One command: `npm run publish`.
- **Single source of truth:** `data/` YAML files in git. Every fact is a *claim* with citations and an evidence grade. The site never contains facts that aren't in `data/`.
- **Static site, client-side rendering** from a compact JSON bundle. Works offline, loads fast, survives any host.

---

## 1. Data model

### 1.1 Core idea: claims, not facts

Genealogy data is contested: Channah Devorah b. c.1884–92 (inferred), Mayer b. Jerusalem (memoir) vs Shershev 1884 (Claude tree), Theresa Kahn b.1900 vs Max Kahn b.1883 age problem. So the model stores **claims**:

> A claim = subject + predicate + value + citations[] + evidence grade + status (accepted / candidate / rejected / conflicted).

The UI renders accepted claims by default; candidate/conflicted claims show under an evidence filter; rejected claims live in the false-merge registry so agents never re-add them.

**Evidence grades** (keep current labels, formalize):

| Grade | Hebrew | Meaning |
|---|---|---|
| `verified` | מאומת | Primary record or ≥2 independent published sources |
| `probable` | סביר | Strong indirect evidence, one link inferred |
| `family` | משפחתי | Family email/memoir/photo, no public corroboration |
| `unproven` | לא מוכח | Claim only (Geni, Claude tree, oral) |
| `candidate` | מועמד | Real person, relationship to tree unproven |
| `rejected` | נדחה | False merge / disproven — kept with reason |

### 1.2 Entities

**Person** — stable ID, never reused: `p_yaakov-ben-dov-ber`, `p_channah-devorah-margoliot`. IDs are slugs, not numbers (diff-friendly, agent-friendly).

**Name** — a person has many names, each typed and sourced:
```yaml
names:
  - { value: "יעקב בן דוב בער הכהן", lang: he, type: hebrew, preferred: true }
  - { value: "Jankel Berkovich Kagan", lang: ru-Latn, type: record, source: src_jewishgen-1850 }
  - { value: "Yaakov HaKohen of Shershev", lang: en, type: display }
  - { value: "יעקב השערשובי", lang: he, type: byname }
```
Name types: `hebrew`, `yiddish`, `record` (as in archive), `display`, `maiden`, `married`, `aka`, `patronymic`. Search indexes all variants, normalized (strip niqqud, fold ך/כ etc., transliteration table כהן=Kohen=Cohen=Kagan=Kogan).

**Event** — birth, death, burial, marriage, residence, occupation, immigration, education:
```yaml
events:
  - type: death
    date: { hebrew: "5661-11-13", gregorian: "1901-07-29", precision: day, calendar_source: tombstone }
    place: place_jerusalem   # or place_shershev — see conflicts
    citations: [cit_tombstone-yaakov]
    grade: family
  - type: birth
    date: { gregorian: "1818", precision: circa, derived_from: "age 32 in 1850 revision; 40 in 1858; 16 in 1834" }
    place: place_shershev
    grade: probable
```
**Date object** (critical): `{ hebrew, gregorian, precision: day|month|year|circa|range|before|after, range: [from,to], derived_from, original_text }`. Store both calendars when known; convert with a Hebrew-calendar library (`@hebcal/core`) at build time and *validate* pairs — a mismatch flags a transcription error. Original text always kept verbatim ("י״ג אב תרס״א", "29 Kislev 5734").

**Relationship** — first-class, graded, can be uncertain:
```yaml
relationships:
  - { type: father, from: p_dov-ber-hakohen, to: p_yaakov-ben-dov-ber, grade: verified,
      citations: [cit_tombstone-yaakov, cit_jewishgen-1850] }
  - { type: mother, from: p_unnamed-grossleit-daughter, to: p_yaakov-ben-dov-ber,
      grade: unproven, hypothesis: maaseh-rokeach-link,
      note: "Most likely carrier of Maaseh Rokeach descent; marriage undocumented" }
  - { type: spouse, from: p_yaakov-ben-dov-ber, to: p_chaya-claimed, grade: unproven,
      order: 2, note: "Probably second wife; Naftoli b.1857 vs Channah b.c.1884-92" }
```
Relationship types: `father`, `mother`, `spouse`, `child` (derived), `sibling` (derived), `adoptive-*`, `step-*`, `candidate-kin`. **Placeholder persons** allowed (`p_unnamed-grossleit-daughter`, `living: false, placeholder: true`) so hypotheses are explicit nodes, rendered dashed.

**Source** — bibliographic record; **Citation** — pointer into a source with verbatim quote:
```yaml
# data/sources/src_har-hazeitim-index.yaml
id: src_har-hazeitim-index
type: cemetery-index
title: "City of David — Mount of Olives grave index"
url: https://cityofdavid.org.il/locating-graves-mount-of-olives/
accessed: 2026-12-27
reliability: primary-transcription

# citation inside person file
citations:
  - id: cit_channah-stone
    source: src_har-hazeitim-index
    locator: "grave-card=74613, block אמצעי 2, section ג, row 2, grave 31"
    url: https://cityofdavid.org.il/locating-graves-mount-of-olives/grave-card/?grave-card=74613
    quote_he: "פנ האשה הצנועה יראת ה' מרת חנה דבורה מרגליות ז\"ל בת הגאון רבי יעקב הכהן ז\"ל דומו\"ץ דעיר שערשוב מגזע הגאון החסיד וכו' בעל מעשה רוקח זי\"ע אשת הרב הריא\"ז מרגליות ז\"ל נלב\"ע כ\"ט כסלו תשל\"ד תנצב\"ה"
    quote_en: "…daughter of R' Yaakov HaKohen, dayan of Shershov, of the lineage of the Maaseh Rokeach… died 29 Kislev 5734"
    supports: [father-identity, death-date, maaseh-rokeach-descent]
```
**Archive shelfmarks** are structured, not free text — this is what makes the archive table generatable:
```yaml
# data/sources/src_niab-24-7-423.yaml
id: src_niab-24-7-423
type: archive-file
archive: { name_he: "הארכיון ההיסטורי הלאומי של בלארוס בגרודנו",
           name_en: "NIAB Grodno", city: Grodno, country: BY,
           address: "ул. Гаспадарчая 21, 230005 Гродно", email: niab@niab-grodno.by }
shelfmark: { fond: 24, opis: 7, delo: 423 }
title: "1806 revision list, Jews of Pruzhany town and uyezd"
coverage: { years: [1806], places: [place_shershev, place_pruzhany], sheets: 113 }
access: { digitized: false, indexed_by: JewishGen, copy_price_byn_per_page: "1.00–2.50",
          note: "Private genealogy requests suspended 1 Feb 2025; biographical request 47 BYN" }
would_settle: ["Dov Ber patronymic", "1806 Berko heads identity"]
status: not-ordered   # not-ordered | ordered | received | transcribed
```
Every archive source gets `would_settle` + `status` → the site auto-generates the "archive source-location table" and a research shopping list. Same schema covers Warsaw JHI (Palestine emigration 1924–38), Brest 514/1/235, RGIA Ф.821 оп.8, Otzar book IDs (`type: book, otzar_id: 188758, locked_pages: [187, 246]`).

**Place gazetteer** — one record per place, all historical names:
```yaml
# data/places/place_shershev.yaml
id: place_shershev
names:
  - { value: "שערשוב", lang: he, preferred: true }
  - { value: "Shereshevo", lang: en }        # Russian-era
  - { value: "Шерешево", lang: ru }
  - { value: "Szereszów", lang: pl }          # Polish-era
  - { value: "Sharashova", lang: be-Latn }
coords: { lat: 52.55, lon: 24.2167 }
admin_history:
  - { period: "1795–1917", unit: "Pruzhany uyezd, Grodno Governorate, Russian Empire" }
  - { period: "1921–1939", unit: "Pruzhany powiat, Polesie Voivodeship, Poland" }
  - { period: "1945–", unit: "Pruzhany district, Brest region, Belarus" }
jewish_population: [{ year: 1897, count: 2553, total: 5079 }]
```
Persons/events reference `place_id` only. Map, place page, and "all people from Shershev" come free.

**Media** — metadata in YAML, binary optimized in repo (see §2):
```yaml
media:
  - id: med_dovber-portrait
    file: media/people/p_dovber-yitzchak-berkowitz/portrait.jpg
    caption_he: "הרב דובער יצחק ברקוביץ"
    credit: "Anash.org, Dec 2026"
    source_url: https://files.anash.org/uploads/2026/12/WhatsApp-Image-2026-12-06-at-3.31.32-PM.jpg
    rights: published-obituary
    people: [p_dovber-yitzchak-berkowitz]
    primary: true
```

**Conflict** — when claims disagree, record it, don't silently pick:
```yaml
conflicts:
  - id: conf_mayer-birthplace
    subject: p_mayer-berkowitz
    field: birth.place
    claims:
      - { value: place_jerusalem, grade: family, citations: [cit_memorial-pdf] }
      - { value: place_shershev, grade: unproven, citations: [cit_claude-tree] }
    resolution: unresolved
    stakes: "Dates the family's move to Jerusalem (1875–1901 window)"
```

**False-merge registry** — `data/rejected.yaml`: Maxwell Marcus Berkowitz, Lois Lavine née Sless, Lois Jean Kahn b.1939, Paris-professor Grossleit son, Sanford C. Traxler (candidate, do-not-merge), Naftali Berkovitz of Zelwa… Each: name, why tempting, why excluded, citations. Agents must check this file before adding anyone.

### 1.3 Example person record (complete)

```yaml
# data/people/p_yaakov-ben-dov-ber.yaml
id: p_yaakov-ben-dov-ber
sex: M
living: false
branch: berkowitz
names:
  - { value: "יעקב בן דוב בער הכהן", lang: he, type: hebrew, preferred: true }
  - { value: "Jankel Berkovich Kagan", lang: ru-Latn, type: record }
  - { value: "Yaakov HaKohen of Shershev", lang: en, type: display }
events:
  - type: birth
    date: { gregorian: "1818", precision: circa,
            derived_from: "16 in 1834, 32 in 1850, 40 in 1858 revision lists" }
    place: place_shershev
    grade: probable
    citations: [cit_jewishgen-1850, cit_jewishgen-1858]
  - type: occupation
    value_he: "דיין ומו״צ בק״ק שערשוב"
    value_en: "Dayan of Shershev, alongside the Birkat Rosh"
    grade: verified
    citations: [cit_azmar-p8, cit_channah-stone, cit_rarity-auction]
  - type: death
    date: { hebrew: "5661-11-13", original_text: "י״ג אב תרס״א", precision: day }
    grade: family
    citations: [cit_tombstone-yaakov]
bio_he: >
  דיין שערשוב… (2–5 sentences, every sentence claim-backed)
bio_en: >
  Dayan of Shershev…
open_questions:
  - "Father Dov Ber's patronymic — 1834 additional lists 24/7/438–439"
  - "Wife/wives identity — 1850/1858 revision originals (women listed)"
```

### 1.4 GEDCOM 7 mapping

Export (and import) mapping, generated at build: Person→`INDI`, names→`NAME` (+`_HEB` custom / `TRAN` transliteration), events→`BIRT/DEAT/BURI/MARR/OCCU/RESI/IMMI`, Hebrew dates→`DATE` with `@#DHEBREW@` calendar escape, spouse+children→`FAM`, sources→`SOUR` with shelfmark in `TITL`/`PUBL`, citations→`SOUR` citations with `PAGE` = locator, `QUAY` = grade mapped 0–3, media→`OBJE`, places→`PLAC` + `MAP/LATI/LONG`. Custom tags for grade/hypothesis (`_GRADE`, `_HYPOTHESIS`) — documented in repo README so other software degrades gracefully. GEDCOM is an *export*, never the source of truth (it can't express candidate relationships or conflicts).

---

## 2. Storage & repo layout

```
family-tree/
├── data/
│   ├── people/            # one YAML per person: p_*.yaml  (150 → 1000+ files, fine for git)
│   ├── relationships.yaml # all edges, or embedded per person (see decision D2)
│   ├── places/            # gazetteer
│   ├── sources/           # src_*.yaml incl. archive shelfmarks
│   ├── conflicts.yaml
│   ├── rejected.yaml      # false-merge registry
│   └── branches.yaml      # berkowitz / margoliot / traxler / yudis / kahn / grossleit
├── media/
│   ├── people/<person-id>/*.jpg     # optimized: max 1200px, quality 80, ~150KB each
│   ├── documents/                  # tombstone photos, memorial PDF pages
│   └── places/
├── intake/                # agent claim files awaiting review (see §4)
├── schema/                # JSON Schemas: person, source, place, relationship
├── src/                   # frontend source (see §3)
├── build.mjs              # validate → bundle → dist/
├── dist/                  # built site, committed, served by Pages
├── CNAME                  # tree.shmuky.dev
└── PLAN.md / README.md / AGENTS.md   # AGENTS.md = rules for research agents
```

**Why YAML per person:** human/agent-editable, diffs show exactly which claim changed, merge conflicts are per-person, no tooling needed to read. Build compiles to one minified JSON (~300KB gz at 1000 people — trivial).

**Media pipeline:** originals stay out of git if >2MB (keep in `~/workspace` archive); repo gets web derivatives only: `sharp` resize to 1200/600/200px widths, WebP + JPEG fallback, strip EXIF (privacy: GPS). Current 4MB inlined base64 → ~6 separate cached files, page weight drops ~90%. Git LFS not needed at this scale; revisit >500MB.

**Validation (build fails on):** schema violations, dangling person/place/source IDs, Hebrew↔Gregorian date mismatch, relationship cycles, parent born after child, marriage before age 12 / after death, duplicate IDs, living person with birthdate/address in public build (see §5), claim without citation at grade ≥ probable.

**Build & publish (no CI):**
```bash
npm run validate     # schema + integrity checks, human-readable report
npm run build        # data → dist/ (site + data.json + tree.ged + search index)
npm run publish      # build + git add dist data + commit + push (Pages serves dist via /docs or root)
```
Pages source: `main` branch `/dist` isn't an option — use root with `dist` contents copied, or `gh-pages` branch. **Recommended:** build output committed to `gh-pages` branch by publish script; `main` stays clean source+data. (Decision D3.)

---

## 3. Frontend

**Tech choice: vanilla JS + Web Components, no framework.** Rationale: static, long-lived, agent-maintainable, zero dependency rot, instant load. A framework (React/Svelte) buys little for read-only rendering and costs build complexity. Use:
- **Layout:** custom pedigree/descendant layout (deterministic, RTL-aware) — family trees are not generic graphs; dagre/elk produce ugly pedigrees. Hourglass = pedigree up + descendants down from focus person. Fan chart = SVG arcs computed directly.
- **Rendering:** SVG for tree/fan (crisp, printable, clickable nodes), DOM for lists/pages. Virtualize people list >500 rows (simple windowing).
- **Routing:** hash routes (`#/person/p_yaakov-ben-dov-ber`, `#/tree?focus=…&depth=4`, `#/sources/src_niab-24-7-423`) — works on Pages without rewrites, deep-linkable, shareable per person.

**Views:**
1. **Tree** (default): hourglass around focus person (default: Shmuly's ancestors / Yaakov), expand/collapse branches, evidence filter toggle (verified-only ↔ show candidates dashed), branch color coding, spouse display, placeholder nodes dashed with "?" 
2. **Fan chart:** ancestors 6–7 generations, printable
3. **Descendants:** indented/boxed list from any root (e.g. all Dovber's descendants)
4. **Timeline:** 1741–2026, filter by branch/person, Hebrew+Gregorian dual axis
5. **Map:** places gazetteer pins (Shershev, Pruzhany, Chełm, Jerusalem, Philadelphia, Detroit, Houston, Dallas, Cleveland…), click → people/events there; migration arrows for a person's life path. Use static SVG world/region maps or Leaflet+OSM tiles (decision D4; note artifact preview blocks tile CDNs but Pages site is fine)
6. **People:** search (HE/EN/transliteration-insensitive), filter by branch/grade/century/place, sort
7. **Person page:** names, events with citations inline (click → source), relationships, bio HE/EN, media, open questions, conflicts, "how am I related?" button
8. **Source page:** full record; archive sources show shelfmark big, coverage, status, would-settle list, order instructions (email template in Russian for NIAB)
9. **Archive table:** all shelfmarks, sortable, status badges — auto-generated from `data/sources/`
10. **Relationship calculator:** pick two people → shortest path with Hebrew kinship terms (סבא רבא, דודן מדרגה שנייה…) + evidence grade of weakest link
11. **Still missing / research queue:** open questions aggregated from all records, ranked
12. **Rejected merges:** searchable registry with reasons

**HE RTL / EN toggle:** full i18n dictionary, `dir` switch, names/bios have both languages, dates dual-calendar display toggle. Default Hebrew (current artifact), EN one click.

**Performance at 1000+:** data.json gz ~300KB, render only visible tree subset (depth-limited), lazy media, search index prebuilt. No problem.

**Accessibility:** keyboard-navigable tree (arrows move focus), ARIA tree roles, focus-visible, contrast ≥4.5:1, reduced-motion respect, text alternative list view of any tree.

**Print/PDF:** print stylesheet — fan chart + pedigree + person sheet print clean A4/Letter; "Download GEDCOM" and "Download data (JSON/YAML zip)" buttons. PDF via browser print (no server).

**Design:** keep current artifact's visual language (Hebrew RTL, evidence chips, branch colors) — migrate design tokens, don't redesign from zero.

---

## 4. Research workflow (agent intake)

Agents are the main data producers. Formalize what already works:

**Intake format** — agent writes `intake/2026-12-28-naftoli-descendants.md`:
```markdown
# Claims
- claim: p_naftoli-kagan spouse = ? …
  grade: candidate
  citations: [URL + verbatim quote + accessed date]
# New people proposed
# Rejected / false merges found
# Dead ends (searched, zero results — with exact indexes searched)
# Next pulls
```
Rules in `AGENTS.md` (repo root, read by every agent):
1. Check `data/rejected.yaml` before proposing any person.
2. No claim ≥ probable without citation (URL + quote). Shelfmarks structured.
3. Negative results are data: record index searched + zero (e.g. CJN 84 Kahn entries, zero) as a source note — prevents re-searching.
4. Living people: only if already named in published sources; no birthdates/addresses/contact.
5. Never merge on name alone; require ≥2 matching identifiers (date+place, spouse, parent).
6. Hebrew names/dates verbatim original + transliteration.

**Review queue:** intake files → Mendy/Shmuly review → merged into `data/` with commit message citing intake file → intake file moved to `intake/done/`. Verification states per claim: `proposed → accepted | candidate | rejected`. Build report lists: claims by grade, open questions, sources not yet ordered, people with no citations.

**Deduplication:** build-time fuzzy check — same normalized name + overlapping dates/places → warning list for human decision; never auto-merge. Person IDs immutable; merges keep alias redirect (`aliases: [p_old-id]`).

---

## 5. Privacy

- **Public build (tree.shmuky.dev):** living people = name + branch + city-level place only if published; **no birthdates, no addresses, no contact, no photos of minors**. Build *fails* if a living person's record contains `birth.date` precision > year or any address field — enforced in validation, not by discipline.
- **Family build:** `npm run build -- --family` includes full data, output to `dist-family/` **never pushed** (gitignored), for local/sharing by file. One dataset, two renderings, redaction at build time:
```yaml
# person record
living: true
privacy: public-name-only   # public | public-name-only | family-only | hidden
```
- Repo itself: if repo is public, `data/` is public — so family-only fields must not live in the public repo at all. **Recommended:** keep repo public with public-safe data only; family-only overlay in a separate private repo/folder merged at build (`data-private/` gitignored). (Decision D1 — most important.)
- Photos: EXIF stripped; living adults only from published sources with credit.

---

## 6. Migration plan

| Phase | Deliverable | Effort |
|---|---|---|
| **0. Freeze & extract** | Parse current artifact HTML → extract 58+ people, bios, sources into draft YAML; hand-check against research report. Current site stays live throughout. | 1 session |
| **1. Schema + data** | JSON Schemas, validator, `data/` populated (people/places/sources/rejected), media extracted from base64 → optimized files. Validation green. | 1–2 sessions |
| **2. Build + core views** | `build.mjs`, tree (hourglass) + people + person page + evidence filter, HE RTL. Parity with current artifact. Publish to tree.shmuky.dev. | 2 sessions |
| **3. Full views** | Fan, descendants, timeline, map, source/archive pages, relationship calculator, EN toggle, search. | 2 sessions |
| **4. Exports & print** | GEDCOM 7 export, data download, print stylesheet/PDF. | 1 session |
| **5. Research system** | `AGENTS.md`, intake template, review queue, build report (grades/open questions), Russian order-email generator for NIAB shelfmarks. | 1 session |
| **6. Scale** | Fold in all harvest threads (→150+ people), dedupe pass, privacy audit, accessibility pass. | ongoing |

**Risks:** (1) Extraction errors from HTML — mitigate: validate against report.md, spot-check every verified claim. (2) Over-modeling — schema v1 covers current data + known needs only; extend by need. (3) Public repo privacy leak — D1 decision before Phase 1. (4) Agent intake volume outrunning review — intake stays unmerged until reviewed; site only renders `data/`. (5) Hebrew date conversion bugs — dual-store + validate pairs, test against known stones (29 Kislev 5734, 13 Av 5661, 26 Kislev 5787).

---

## 7. Open decisions for Shmuly (recommended defaults bold)

1. **Repo privacy:** **public repo, public-safe data only, private overlay local** — vs private repo + Pages (needs paid plan for private Pages) — vs public everything.
2. **Relationships storage:** **embedded in person files** (simpler diffs) vs central `relationships.yaml` (easier graph queries). Build compiles either way.
3. **Pages publishing:** **`gh-pages` branch via publish script** vs commit `dist/` to main root.
4. **Map:** **Leaflet + OpenStreetMap** (rich, free) vs static SVG (offline, no external calls).
5. **Default focus person & language:** **Hebrew default, focus = Yaakov ben Dov Ber** (tree root) vs focus = Shmuly (ancestors view) — or branch picker landing.

---

*Next step on approval: Phase 0 extraction + Phase 1 schema, keeping current site live until parity.*
