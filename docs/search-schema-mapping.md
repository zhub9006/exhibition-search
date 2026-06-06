# EAD → Search Index Field Mapping

This document maps EAD (Encoded Archival Description) elements to Lunr.js and Solr search fields, informed by ArcLight's Traject indexing configuration and ArchivesSpace's search schema.

## Lunr.js Field Mapping (Client-Side Exhibition Search)

| EAD Element | Lunr Field | Boost | Notes |
|---|---|---|---|
| `<unittitle>` | `title` | 10 | Primary finding aid title |
| `<unitid>` | `identifier` | 8 | Call number / accession number |
| `<unitdate>` | `dates` | 4 | Date expression |
| `<scopecontent>` | `description` | 5 | Scope and content note |
| `<bioghist>` | `biography` | 3 | Biographical/historical note |
| `<subject>` | `subjects` | 3 | Subject headings |
| `<persname>` | `names` | 3 | Personal names |
| `<corpname>` | `names` | 3 | Corporate names (merged with persname) |
| `<geogname>` | `places` | 3 | Geographic names |
| `<genreform>` | `formats` | 2 | Genre/format terms |
| `<physdesc>` / `<extent>` | `extent` | 1 | Physical description |
| `<repository>` | `repository` | 2 | Holding repository |
| `<abstract>` | `abstract` | 4 | Collection abstract |
| `<note>` | `notes` | 1 | General notes |
| Filing title | `filingTitle` | 6 | Per ArchivesSpace PR #3804 |

## Solr Field Mapping (Server-Side Full-Corpus Search)

Follows ArcLight's `ead2_config.rb` Traject configuration pattern:

| Solr Field | EAD Source | Type | Facetable |
|---|---|---|---|
| `title_ssim` | `<unittitle>` | string | Yes |
| `identifier_ssim` | `<unitid>` | string | Yes |
| `date_ssim` | `<unitdate>` | string | Yes |
| `scopecontent_tesim` | `<scopecontent>` | text | No |
| `bioghist_tesim` | `<bioghist>` | text | No |
| `subject_ssim` | `<subject>` | string | Yes |
| `names_ssim` | `<persname>`, `<corpname>`, `<famname>` | string | Yes |
| `geogname_ssim` | `<geogname>` | string | Yes |
| `genreform_ssim` | `<genreform>` | string | Yes |
| `repository_ssim` | `<repository>` | string | Yes |
| `level_ssim` | `@level` attribute | string | Yes |
| `parent_ssim` | Parent component ref | string | No |
| `collection_ssim` | Collection identifier | string | Yes |
| `text` | All text content | text | No |

## Implementation Notes

1. **Filing title**: Must be included per the ArchivesSpace finding aid filing title fix (PR #3804). This is a common oversight.
2. **Hierarchical context**: EAD components inherit context from parent elements. Solr should store `parent_ssim` for breadcrumb navigation.
3. **Field scoping**: ArcLight issue #1524 highlights the need to differentiate "all fields" from "keyword" search — our Lunr queries should support explicit field scoping.
4. **Relevance tuning**: Per ArcLight #1585, component-order should be a fallback sort, not title. We should tune field boosts iteratively.
