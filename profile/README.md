# OpenSyria

OpenSyria is an open source data initiative for Syria. The goal is to build reliable, structured, reusable public datasets for Syrian geography, education, administrative divisions, and other non-personal reference data.

The project will provide both raw datasets and a public API so developers, researchers, students, civic technologists, journalists, and community projects can use Syrian reference data without rebuilding the same foundations from scratch.

## Current Status

OpenSyria is in its early seed phase.

Before opening the project for broad public contribution, the first version will be built through a maintainer-led seed effort to prepare several core datasets, define the data standards, and make sure the contribution process is clear.

The initial target is to prepare around five foundational dataset repositories:

- **Administrative geography**: governorates, districts, subdistricts, cities, towns, villages, and localities
- **Universities**: public and private universities, campuses, faculties, and related higher education institutions
- **Civil transport nodes**: public airports and seaports first, with railway stations and major bus terminals added only when licensing is clear
- **Cultural and heritage sites**: World Heritage records, museums, archaeological sites, landmarks, and other public cultural references from reusable sources
- **Telecom dialing metadata**: country code, area dialing codes, and public mobile/network prefixes from official numbering references

The universities dataset will be collected and reviewed manually because institutional information often requires careful checking across official websites, public records, and historical context.

Administrative geography belongs in a single dataset because governorates, districts, subdistricts, and localities are tightly connected. This dataset may use a more automated collection workflow. Possible inputs include OpenStreetMap, Wikidata, GeoNames, public statistical references, official publications, humanitarian data portals, and AI-assisted extraction or normalization. AI may help with discovery, cleaning, deduplication, and translation, but it should not be treated as a source by itself. Every record should ultimately be traceable to reviewable sources.

## Why This Matters

Reliable Syrian reference data is scattered across many places: PDFs, maps, old government pages, university websites, public databases, humanitarian portals, spreadsheets, and community knowledge.

OpenSyria aims to make this data:

- **Structured**: every dataset follows a documented schema.
- **Reusable**: data can be consumed through files, packages, and an API.
- **Sourceable**: important values can be traced back to credible sources.
- **Stable**: public IDs remain consistent even when names or metadata improve.
- **Multilingual**: Arabic, English transliterations, local names, and aliases can coexist.
- **Community-maintained**: contributors can help improve coverage, accuracy, and translations.

## Project Scope

OpenSyria focuses on public, non-personal reference data about Syria.

Planned dataset areas include:

| Dataset | Description |
| --- | --- |
| Administrative geography | Governorates, districts, subdistricts, cities, towns, villages, and localities |
| Universities | Public and private universities, campuses, and related institutions |
| Civil transport nodes | Public airports and seaports first; rail and bus nodes later where licensing allows |
| Cultural and heritage sites | Museums, landmarks, World Heritage records, archaeological sites, and public cultural references |
| Telecom dialing metadata | Country code, area dialing codes, and public mobile/network prefixes |
| Geographic metadata | Coordinates, external IDs, and optional map-ready data where appropriate |

Out of scope:

- Personal data about individuals
- Private addresses, phone numbers, IDs, or student records
- Security, military, checkpoint, or surveillance-related datasets
- Unsourced political claims
- Restricted datasets that cannot be legally redistributed

## Principles

OpenSyria will be built around a few simple principles.

### Canonical Data First

Each dataset should have one canonical source format. Other formats, such as CSV, SQL, GeoJSON, TypeScript types, or API responses, should be generated from that source.

### Sources Matter

Data should be backed by sources whenever possible. A public web page, official publication, OpenStreetMap object, Wikidata item, GeoNames record, or other reference should be recorded so future contributors can verify the information.

### Human Review Stays Important

Automation can help collect and normalize data, but maintainers should review sensitive changes, duplicates, uncertain names, coordinates, and administrative relationships.

### Stable IDs

Records should have stable IDs that do not change simply because a display name, spelling, transliteration, or source improves.

### Uncertainty Should Be Explicit

If sources conflict, the project should record that uncertainty instead of pretending the data is more certain than it is.

### Open Contribution, Clear Standards

The project should be easy to contribute to, but contributions need clear schemas, validation rules, source requirements, and review expectations.

## Repository Plan

OpenSyria will likely be organized as a small group of focused repositories under the GitHub organization.

| Repository | Purpose |
| --- | --- |
| `open-syria` | Organization overview, roadmap, and public project information |
| `api` | Public NestJS API for released datasets |
| `schemas` | Shared schemas, validation rules, and data conventions |
| `data-geography` | Governorates, districts, subdistricts, cities, towns, villages, localities, coordinates, and external IDs |
| `data-universities` | University and higher education dataset |
| `data-transport` | Civil transport nodes, starting with airports and seaports from clearly reusable sources |
| `data-heritage` | Cultural, heritage, archaeological, museum, and landmark records |
| `data-telecom` | Dialing codes, area codes, and public telecom prefix metadata |

Detailed implementation plans, contribution rules, data schemas, and validation workflows will live inside the relevant repositories.

## API Plan

The public API will be built with NestJS and will expose read-only access to released datasets.

Expected API capabilities:

- Dataset discovery
- Search and filtering
- Pagination
- Stable record IDs
- Multilingual names and aliases
- Dataset version metadata
- OpenAPI documentation
- Download links for released data files

The API should be useful for both simple use cases, such as filling a city dropdown, and more advanced use cases, such as linking universities to cities and administrative divisions.

## Data Sources

OpenSyria may use a mix of manual research, automated collection, and community contributions.

Potential sources include:

- Official university and institution websites
- Official administrative or statistical publications
- [OpenStreetMap](https://www.openstreetmap.org/copyright)
- [Wikidata](https://www.wikidata.org/wiki/Wikidata:Licensing)
- [GeoNames](https://www.geonames.org/export/)
- [OurAirports](https://ourairports.com/data/) and other open transport references where licensing allows reuse
- [World Port Index](https://developer.openepi.io/data-catalog/resource/23c218fc-dfeb-4dc1-98db-70b89ee41f99) and other public domain or openly licensed transport references
- [World Bank World Heritage Sites](https://datacatalog.worldbank.org/search/dataset/0040655/world-heritage-sites), Wikidata, and other reusable cultural heritage references
- [ITU national numbering references](https://www.itu.int/ITU-T/inr/nnp/) and public telecom numbering references
- Public humanitarian or open data portals
- Historical and academic references where licensing allows reuse
- Community review and corrections

All imported or derived data must respect source licenses. Publicly visible data is not automatically open data.

## Data Availability and Licensing

OpenSyria should only seed datasets from sources that are legally reusable, carefully cited, and practical to maintain.

Current source feasibility:

| Dataset | Feasibility | Safe starting approach |
| --- | --- | --- |
| Administrative geography | Feasible, but license-sensitive | Start with openly licensed sources such as [geoBoundaries](https://www.geoboundaries.org/), GeoNames, Wikidata, and carefully attributed OpenStreetMap extracts. Avoid sources that prohibit redistribution. |
| Universities | Feasible with manual review | Record basic facts from official university pages, ministry pages, and reputable education directories. Do not copy website text, images, logos, or full page content. |
| Civil transport nodes | Feasible if scoped carefully | Start with airports from OurAirports and seaports from World Port Index. Add railway and bus nodes later if a reusable source is confirmed. |
| Cultural and heritage sites | Feasible if sourced cautiously | Prefer reusable datasets such as World Bank World Heritage data and Wikidata. Treat UNESCO pages as references unless their reuse terms clearly permit redistribution. |
| Telecom dialing metadata | Feasible as a small reference dataset | Use official ITU and regulator numbering references. Record source version dates and avoid copying large tables verbatim. |

Source acceptance rules:

- Prefer public domain, CC0, CC BY, and other clearly open licenses.
- Record the source URL, license, access date, and imported fields for every source-backed record.
- If OpenStreetMap data is used, preserve attribution and follow ODbL share-alike requirements for derived databases.
- Do not import from sources marked non-commercial only, no-redistribution, unclear license, or permission required.
- Avoid boundary sources such as GADM unless explicit redistribution permission is obtained.
- Do not use Google Maps, commercial map databases, proprietary directories, or scraped websites as data sources.
- Do not treat AI output as a source. AI may assist with extraction, cleanup, matching, translation, and review notes, but records still need reviewable sources.
- Keep source-specific attribution files in each dataset repository.

## Contribution Status

Public contributions are not fully open yet.

The first phase is focused on preparing seed datasets, defining schemas, and building the foundation for validation and review. Once the first datasets and contribution standards are ready, each dataset repository will include:

- A dataset-specific README
- A contribution guide
- A clear schema
- Example records
- Source requirements
- Validation commands
- Pull request templates

The goal is for contributors to improve data without needing to understand the entire API or export pipeline.

## Roadmap

Near-term milestones:

1. Define the first shared data conventions.
2. Prepare the initial universities dataset manually.
3. Build the first `data-geography` seed dataset for governorates, districts, subdistricts, cities, towns, villages, and localities.
4. Seed three additional bounded datasets: civil transport nodes, cultural and heritage sites, and telecom dialing metadata.
5. Add source tracking and review notes to the datasets.
6. Create validation rules for each dataset.
7. Build the first version of the NestJS API.
8. Publish the first versioned data release.
9. Open the repositories for public contribution.
10. Add generated exports such as CSV, GeoJSON, SQLite, and TypeScript types.
11. Add Arabic and English contributor documentation.

## License

The final license structure will be defined before the first public data release.

The likely approach is:

- **Code**: MIT or Apache-2.0
- **Data**: an explicit open data license
- **Documentation**: a permissive documentation license

No external dataset should be imported unless its license allows redistribution and reuse.

## Vision

OpenSyria is not just a database project. It is an attempt to make Syrian public reference data easier to verify, improve, translate, connect, and reuse.

The long-term goal is a stable open data foundation that others can build on with confidence.
