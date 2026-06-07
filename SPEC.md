# Sound System — Specification

**Owner:** Allmer Music · Simon Allmer Entertainment  
**Type:** Internal web application — Suno prompt generator  
**Deployment:** https://allmergroup.github.io/Sound-System/  
**Stack:** React 18 (UMD) + Babel Standalone + Tailwind CDN — no build step, single HTML file

---

## Purpose

Sound System generates style-descriptor prompts for use in [Suno](https://suno.com) (AI music generation). The output is **production DNA only** — descriptive keywords that shape sonic character. The app deliberately excludes:

- Artist or song names in the output (artists are used as internal reference, not printed)
- BPM or tempo values
- Musical key or scale
- Song structure (verse/chorus/bridge)

This keeps prompts abstract enough for Suno to interpret freely, while still encoding a precise aesthetic direction.

---

## Data Architecture

### Catalog (`SS_CATALOG`)

The catalog is a hierarchy of **Containers → Artists**. Each container and each individual artist carries its own keyword set across three types:

| Keyword Type | What it encodes |
|---|---|
| `general` | High-level sonic character, production era, genre influences |
| `technical` | Specific instrumentation, mixing approach, arrangement techniques |
| `emotional` | Affective atmosphere, mood, listener experience |

A user can select either a **container** (broader, era-level keywords) or up to **two individual artists** (more specific). Containers and individual artists cannot be mixed in a single generation.

### Genre Words (`GENRE_WORDS`)

Each genre carries its own keyword set by type. Genres can be weighted:
- **1× (standard):** contributes 2 keywords per type
- **2× (dominant):** contributes 3 keywords per type
- Max 3 total genre weight across all selected genres

### Decades (`SS_DECADES`)

Decades add a production-atmosphere phrase to the output (e.g. "rooted in 1970s with 1980s production values"). Up to 2 decades can be selected. Selecting a decade that predates a genre's historical origin triggers the **Speculative Construct** flag in output.

---

## Selection Rules

| Parameter | Limit | Notes |
|---|---|---|
| Genres | Max 3 total weight (e.g. 1+1+1 or 2+1) | Click once = 1×, click again = 2×, click again = deselect |
| Decades | Max 2 | Oldest of the two anchors the timeline |
| Artists/Containers | Max 2 | Mixing 2 triggers blend mode selector |

---

## Blend Modes (two artists selected)

| Mode | Behaviour |
|---|---|
| **Blended** | Union of both artists' keywords, deduplicated, capped at 6 |
| **Combined** | First 3 from each artist concatenated |
| **Dominant** | First artist only (first-selected = dominant) |

---

## Output Modes

Three prompts are generated independently, each using the same selection but filtered to one keyword type:

- **General** — broad sonic description for Suno's style field
- **Technical** — instrumentation/production terms for more precise control
- **Emotional** — mood/atmosphere descriptors, useful as a secondary or override prompt

Each output block has a one-click **Copy** button. Speculative constructs (anachronistic combinations) are flagged inline.

---

## Catalog Contents (current)

### Containers and Artists

| Container | Artists |
|---|---|
| Motown | Berry Gordy, Holland-Dozier-Holland, Smokey Robinson |
| Singer-Songwriters | Barry Gibb, Stevie Wonder, Carole King, Billy Joel, Diane Warren |
| Theatrical / Cinematic | Irving Berlin, Bergman School |
| Chameleon Artists ✦ | Michael Jackson, Prince, Madonna |
| Producers / Architects | R. Kelly, Timbaland, Justin Timberlake, William Orbit |

**✦ Chameleon Artists** — genre selection strongly shapes the output; the app surfaces a notice when a chameleon artist is active.

### Genres

Ballad, R&B, Rock, Soul, Funk, Musical, Pop

### Decades

1920s through 2020s (11 options)

---

## Future Additions

When extending the catalog, maintain the three-type keyword structure (`general`, `technical`, `emotional`) for every new entry. Artists with broad stylistic ranges should be flagged `chameleon: true`. New genres require entries in both `SS_GENRES` (the tag list) and `GENRE_WORDS` (the keyword map), plus a `GENRE_ORIGIN` year for the speculative-construct check.

Potential expansion areas:
- Latin / Reggaeton production styles
- Electronic / Dance subgenres (House, Techno, Drum & Bass)
- Hip-Hop / Boom Bap / Trap producers
- Film score composers (Hans Zimmer, Ennio Morricone)
- Additional decade-specific production fingerprints (e.g. 2000s Pro Tools era)
- Export / history — saving past generations locally

---

## File Structure

```
Sound System/
├── index.html   — full standalone app (React + Babel + Tailwind, no build)
└── SPEC.md      — this document
```

---

*© 2026 Allmer Group — Internal Tool*
