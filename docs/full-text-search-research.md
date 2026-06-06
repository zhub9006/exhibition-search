# Full-Text Search Research: Exhibition Search Upgrade

## Executive Summary

This document summarizes research into full-text search libraries for querying large archival finding aids on our museum platform. After evaluating **Lunr.js** and surveying real-world implementations across the heritage, archive, and library sector, we recommend a **hybrid approach**: use **Lunr.js for client-side search** on curated exhibition subsets, while relying on a **server-side Solr index** (as demonstrated by ArcLight) for full-scale archival finding-aid discovery.

---

## 1. Lunr.js — Capabilities & Scaling Considerations

**Repository:** [olivernn/lunr.js](https://github.com/olivernn/lunr.js)  
**Current Version:** 2.3.9  
**License:** MIT  
**Stars:** 9,200+  

### 1.1 Core Features

| Feature | Details |
|---|---|
| Full-text search | 14 languages supported via stemmer plugins |
| Field-level indexing | Define multiple fields with per-field boosts |
| Document boosting | Boost entire documents at index time (v2.3.0+) |
| Nested field extraction | Index nested document fields using custom extractors (v2.3.0+) |
| Fuzzy matching | Wildcards (`*`) and edit-distance matching (`~1`) |
| Term presence | Required (`+`) and prohibited (`-`) terms (v2.2.0+) |
| Search-time field boosts | Boost specific fields at query time |
| Pipeline architecture | Pluggable pipeline: trimmer → stop-word filter → stemmer |
| Serialization | JSON serialization/deserialization of built indexes |
| Immutable indexes | Built indexes are frozen; enables space efficiency & advanced queries |

### 1.2 Indexing Workflow

```javascript
var idx = lunr(function () {
  this.field('title', { boost: 10 })
  this.field('description', { boost: 5 })
  this.field('subjects')
  this.ref('id')

  // Document-level boost
  this.metadataWhitelist = ['position']

  documents.forEach(function (doc) {
    this.add(doc)
  }, this)
})
```

### 1.3 Search API

```javascript
// Simple search
idx.search('love')

// Field-scoped search with boost
idx.search('title:Shakespeare^5 body:play')

// Fuzzy matching (edit distance 1)
idx.search('play~1')

// Wildcard
idx.search('play*')

// Required and prohibited terms
idx.search('+Shakespeare -Hamlet')

// Boost at query time
idx.search('Shakespeare^3')
```

Results include:
- `ref` — document reference
- `score` — relevance score (TF-IDF based)
- `matchData` — metadata about which terms matched which fields (enables hit highlighting)

### 1.4 Scaling Limitations & Mitigations

| Concern | Detail | Mitigation |
|---|---|---|
| **Index size** | Entire index lives in browser memory; ~5-10× raw data size | Pre-build indexes server-side, serialize to JSON, lazy-load per collection |
| **Build time** | Indexing is synchronous; blocks main thread for large corpora | Build indexes at build-time/deploy-time; use Web Workers for incremental updates |
| **Corpus size** | Practical limit ~10K-50K documents depending on field count | Partition indexes by collection/exhibition; only load relevant index |
| **No real-time updates** | Indexes are immutable after `build()` | Rebuild and hot-swap serialized indexes; or use smaller per-section indexes |
| **Wildcard performance** | Leading wildcards on long tokens can pin the thread (fixed v2.3.3) | Avoid leading wildcards; use trailing wildcards or fuzzy matching instead |

### 1.5 Key Bug Fixes (Relevant to Our Use Case)

- **v2.3.3**: Wildcard searches over long tokens could pin the thread indefinitely
- **v2.3.6**: Fuzzy matching failed for deletions at end of a word
- **v2.3.5**: Fuzzy matching failed for insertions at end of a word
- **v2.3.0**: Added build-time field and document boosts, nested field extractors
- **v2.1.6**: Improved pipeline performance for large fields

---

## 2. Heritage/Archive Sector — Real Implementations

### 2.1 ArcLight (projectblacklight/arclight)

| Attribute | Detail |
|---|---|
| **URL** | https://github.com/projectblacklight/arclight |
| **Description** | Rails engine for discovery of archival materials, built on Blacklight + Solr |
| **Language** | Ruby |
| **Search Engine** | **Apache Solr** (via Blacklight) |
| **Indexing** | Traject-based EAD2 → Solr indexing pipeline |
| **Stars** | 50 |

**Key Insight:** ArcLight uses Solr for full-text search across EAD finding aids. The Traject indexer parses EAD XML and maps fields to Solr schema fields. This is the sector standard for large-scale archival discovery.

**Relevant Open Issues:**
- [#1524](https://github.com/projectblacklight/arclight/issues/1524): "All fields" and "keyword" search options offer the same functionality — discusses search field scoping
- [#1585](https://github.com/projectblacklight/arclight/issues/1585): Change fallback sort from title to component order for relevance — relevance tuning discussion
- [#1625](https://github.com/projectblacklight/arclight/issues/1625): Display finding aid metadata from `<eadheader>` — metadata indexing completeness
- [#1626](https://github.com/projectblacklight/arclight/issues/1626): Display identifier, bibliography, and date at all levels of description — hierarchical search requirements
- [#37](https://github.com/projectblacklight/arclight/issues/37): View and navigate the Finding Aid as a complete document — holistic document navigation

### 2.2 ArchivesSpace (archivesspace/archivesspace)

| Attribute | Detail |
|---|---|
| **URL** | https://github.com/archivesspace/archivesspace |
| **Description** | The archives management tool — manages archival description, accessions, digital objects |
| **Language** | Ruby (JRuby) + JavaScript frontend |
| **Search Engine** | Built-in Solr for PUI (Public User Interface) search |
| **Stars** | 427 |
| **Topics** | archives, cultural-heritage, EAD, libraries, MARC21 |

**Key Insight:** ArchivesSpace uses Solr on the backend for its public search interface. The PUI supports full-text search across finding aids with faceted filtering.

**Relevant Open Issues/PRs:**
- [PR #4067](https://github.com/archivesspace/archivesspace/pull/4067): **"ANW-2718 draft of search refactoring plan"** — Active draft PR for search refactoring (open, 17 commits, 405 additions). This is directly relevant to our work.
- [PR #3804](https://github.com/archivesspace/archivesspace/pull/3804): **"ANW-2441 finding aid filing title not searchable in PUI"** — Merged fix ensuring filing titles are included in the search index.
- [PR #4113](https://github.com/archivesspace/archivesspace/pull/4113): Fix performance of classification show action — search performance concerns.

### 2.3 Omeka S (omeka/omeka-s)

| Attribute | Detail |
|---|---|
| **URL** | https://github.com/omeka/omeka-s |
| **Description** | Web publication system for universities, galleries, libraries, archives, and museums |
| **Language** | PHP (Laminas/Doctrine) |
| **Search Engine** | MySQL full-text search (native) |
| **Stars** | 491 |

**Key Insight:** Omeka S uses MySQL's native full-text search rather than a dedicated search engine. This works for small-to-medium collections but encounters relevance and performance issues at scale.

**Relevant Open Issues/PRs:**
- [PR #2152](https://github.com/omeka/omeka-s/pull/2152): **"Separate record and text in full text search"** — Open PR to improve full-text search by separating metadata from text content
- [Issue #1973](https://github.com/omeka/omeka-s/issues/1973): **"Sorting issues when querying with full-text search"** — Relevance/sorting problems with MySQL full-text
- [PR #1800](https://github.com/omeka/omeka-s/pull/1800): **"Feature/search property"** — Adding property-level search capabilities
- [Issue #2444](https://github.com/omeka/omeka-s/issues/2444): **"Broken advanced search"** — Advanced search UI bugs

### 2.4 Congregational Library Finding Aid Repository

| Attribute | Detail |
|---|---|
| **URL** | https://github.com/CongregationalLibrary/Finding-Aid-Repository |
| **Description** | Online repository for XML-based finding aid documents |
| **Relevance** | Demonstrates XML-first approach to finding aid management |

---

## 3. Recommended Approach for Exhibition Search

### 3.1 Architecture: Hybrid Client + Server Search

```
┌──────────────────────────────────────────────────────┐
│                    Browser Client                     │
│  ┌─────────────────────────────────────────────────┐ │
│  │  Lunr.js Index (per-exhibition, pre-built)      │ │
│  │  • Instant, offline-capable search              │ │
│  │  • Fuzzy matching for typos                     │ │
│  │  • Field-scoped queries (title, subject, date)  │ │
│  │  • Hit highlighting via matchData               │ │
│  └─────────────────────────────────────────────────┘ │
│                         │                             │
│                    (fallback)                         │
│                         ▼                             │
│  ┌─────────────────────────────────────────────────┐ │
│  │  Solr API (full archival corpus)                │ │
│  │  • Cross-collection finding aid search          │ │
│  │  • Faceted browsing (repo, date, subject)       │ │
│  │  • Relevance tuning (field boosts, TF-IDF)      │ │
│  │  • EAD-aware field mapping (cf. ArcLight)       │ │
│  └─────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────┘
```

### 3.2 Implementation Plan

#### Phase 1: Lunr.js for Exhibition-Level Search
1. **Define the document schema** mapping finding-aid fields to Lunr fields:
   ```javascript
   const idx = lunr(function () {
     this.ref('id')
     this.field('title', { boost: 10 })
     this.field('description', { boost: 5 })
     this.field('subjects', { boost: 3 })
     this.field('names')
     this.field('dates')
     this.field('extent')
     this.field('repository')
   })
   ```

2. **Build indexes at deploy time** — serialize to JSON and serve as static assets per exhibition/collection.

3. **Lazy-load indexes** — only fetch the Lunr index when the user navigates to a specific exhibition's search.

4. **Implement hit highlighting** using `matchData.metadata` to show which fields matched.

#### Phase 2: Solr Integration for Full-Corpus Search
1. Adopt ArcLight's **Traject-based EAD indexing pipeline** as a reference for mapping EAD fields to Solr.
2. Follow ArchivesSpace's **search refactoring plan** (PR #4067) for lessons on improving search relevance.
3. Implement **faceted search** (repository, date range, subject, name) following ArcLight patterns.
4. Address **finding-aid filing title** searchability (cf. ArchivesSpace PR #3804).

#### Phase 3: Unified Search Experience
1. Client-side Lunr search for current exhibition → instant results.
2. "Search all collections" fallback → Solr API query with faceted results.
3. Merge result sets with deduplication.
4. Consistent relevance scoring across both backends.

### 3.3 Key Lessons from Sector Research

| Lesson | Source | Application |
|---|---|---|
| Solr is the sector standard for archival finding aids | ArcLight, ArchivesSpace | Use Solr for full-corpus search; Lunr.js for exhibition-level subsets |
| Search field scoping matters | ArcLight #1524 | Clearly differentiate "all fields" vs. "keyword" search in UI |
| Filing titles must be indexed | ArchivesSpace #3804 | Include all EAD title variants in the search index |
| Relevance tuning is ongoing | ArcLight #1585, ArchivesSpace #4067 | Plan for iterative relevance tuning with field boosts and sort strategies |
| MySQL full-text has scaling limits | Omeka S #1973 | Don't rely on database full-text for large finding aid corpora |
| Separating metadata from text improves relevance | Omeka S PR #2152 | Index metadata fields and full-text content separately with different boosts |

---

## 4. References

### Libraries
- **Lunr.js**: https://github.com/olivernn/lunr.js — v2.3.9, MIT license
- **ArcLight**: https://github.com/projectblacklight/arclight — Blacklight + Solr for archival discovery
- **Blacklight**: https://github.com/projectblacklight/blacklight — Solr-powered discovery interface

### Sector Projects
- **ArchivesSpace**: https://github.com/archivesspace/archivesspace — Archives management tool (Solr-backed PUI)
- **Omeka S**: https://github.com/omeka/omeka-s — GLAM web publication system (MySQL full-text)
- **Congregational Library Finding-Aid-Repository**: https://github.com/CongregationalLibrary/Finding-Aid-Repository

### Key Issues & PRs
- ArchivesSpace [PR #4067](https://github.com/archivesspace/archivesspace/pull/4067) — Search refactoring plan
- ArchivesSpace [PR #3804](https://github.com/archivesspace/archivesspace/pull/3804) — Finding aid filing title not searchable
- ArcLight [Issue #1524](https://github.com/projectblacklight/arclight/issues/1524) — Search field scoping
- ArcLight [Issue #1585](https://github.com/projectblacklight/arclight/issues/1585) — Relevance sort tuning
- Omeka S [PR #2152](https://github.com/omeka/omeka-s/pull/2152) — Separate record and text in full-text search
- Omeka S [Issue #1973](https://github.com/omeka/omeka-s/issues/1973) — Sorting issues with full-text search
