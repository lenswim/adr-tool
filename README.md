# ADR Publishing Platform

Professional Architecture Decision Records publishing system met timeline, zoeken en relaties.

## 🎯 Setup Overzicht

Dit project is een **Hugo SSG** setup voor ADR publishing met:

- **Hugo 0.146.0** - Static Site Generator
- **PaperMod Theme** - Moderne, schone UI
- **Markdown ADRs** - In `content/adr/` 
- **Lokale server** - Hot reload on changes
- **Git-based** - Version control friendly
- **Timeline view** - Chronologisch overzicht met status badges
- **Individual pages** - Met Context/Decision/Consequences secties

### Huidige inhoud
- **3 voorbeeld ADRs** in `content/adr/`:
  - 001-use-hugo-for-publishing.md (Accepted)
  - 002-implement-search-functionality.md (Accepted)
  - 003-add-timeline-visualization.md (Accepted)

## 🚀 ADR Toevoegen - Snelle Handleiding

### Stap 1: Nieuw ADR bestand aanmaken
Maak een bestand in `/home/wim/projects/adr-tool/content/adr/` met naam:
```
NNN-short-slug-title.md
```
Bijvoorbeeld: `004-implement-postgres-caching.md`

### Stap 2: ADR template kopïeren
```markdown
---
title: "Implementeer PostgreSQL Caching"
date: 2026-04-05
status: "Pending"
context: "Beschrijving van het probleem/vraag"
decision: "Wat je besloten hebt"
consequences: "De gevolgen/impact van deze beslissing"
author: "Je naam of team"
relatedTo: ["001", "002"]
---

## Context
Wat is de achtergrond?

## Decision  
Wat is precies de beslissing?

## Consequences
Welke gevolgen heeft dit?

### Subpunten
- Voordeel 1
- Voordeel 2
```

### Stap 3: Verplichte velden
- `title` - Titel van het ADR
- `date` - Datum (YYYY-MM-DD)
- `status` - `"Pending"`, `"Accepted"` of `"Deprecated"`
- `context` - 1-2 zinnen wat het gaat
- `decision` - De eigenlijke beslissing
- `consequences` - Impact ervan
- `author` - Wie schreef dit

### Optionele velden
- `relatedTo` - Array van ADR nummers: `["001", "003"]`

## 💾 Workflow

### Lokaal testen
```bash
cd /home/wim/projects/adr-tool
~/.local/bin/hugo server --port 1313
# Open http://localhost:1313/adr/ in browser
```

### ADR toevoegen
1. Vul `content/adr/NNN-slug.md` in (template hierboven)
2. Save bestand
3. Server hot-reloads automatisch
4. Refresh browser

### Publiceren
```bash
cd /home/wim/projects/adr-tool
~/.local/bin/hugo --minify
# Dit genereert `public/` folder klaar voor deployment
```

## 📊 Status Badges
Hugo rendert automatisch de juiste kleuren:
- **Accepted** 🟢 Groen
- **Pending** 🟡 Geel  
- **Deprecated** 🔴 Rood

## 🔗 Relaties tussen ADRs
Voeg `relatedTo` toe voor links:
```yaml
relatedTo: ["001", "003"]
```
Dit maakt op ADR pagina linkjes naar gerelateerde ADRs (zal in volgende iteratie beter werken).

## 📁 Structuur
```
adr-tool/
├── content/adr/          ← ADR bestanden hier!
├── layouts/              ← HTML templates
│   └── _default/
│       ├── index.html    ← Homepage
│       ├── single.html   ← ADR detail pagina
│       └── section.html  ← ADR list pagina
├── themes/PaperMod/      ← UI theme
├── hugo.toml             ← Configuration
└── public/               ← Build output
```

## 🎨 Aanpassingen
- Layout templates: `layouts/_default/*.html`
- Styling: Inline CSS in templates
- Config: `hugo.toml`

## 💡 Tips
- Nummering begin bij `001`, tel omhoog
- Zet datum realistische waarde
- Context/Decision/Consequences moeten beknopt zijn (max 1-2 zinnen)
- Content after frontmatter is optioneel extra detail
- Git-commit na nieuw ADR voor history

---

**Klaar voor meer?** Je ADR platform is live en klaar voor professioneel gebruik! 🚀
