# OpenSyria

[![Website](https://img.shields.io/badge/website-opensyria.org-0f766e)](https://opensyria.org)
[![Stars](https://img.shields.io/github/stars/Open-Syria/open-syria?style=flat&logo=github&label=stars)](https://github.com/Open-Syria/open-syria/stargazers)
[![Sponsor](https://img.shields.io/badge/sponsor-OpenSyria-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/Open-Syria)
[![Datasets API](https://img.shields.io/badge/API-datasets--api-2563eb)](https://github.com/Open-Syria/datasets-api)
[![Geography Dataset](https://img.shields.io/badge/data-geography-16a34a)](https://github.com/Open-Syria/data-geography)

OpenSyria is an open source data initiative for Syria.

The project builds reliable, structured, reusable public datasets for Syrian geography, education, administrative divisions, transport references, cultural heritage, telecom metadata, and other non-personal reference data.

OpenSyria exists so developers, researchers, students, journalists, civic technologists, and community projects can use shared Syrian reference data without rebuilding the same foundations from scattered PDFs, maps, directories, spreadsheets, and public databases.

## Table of Contents

- [Current Status](#current-status)
- [Project Model](#project-model)
- [Initial Dataset Areas](#initial-dataset-areas)
- [Data Principles](#data-principles)
- [Source and Licensing Policy](#source-and-licensing-policy)
- [Out of Scope](#out-of-scope)
- [Public API](#public-api)
- [Contribution Model](#contribution-model)
- [Roadmap](#roadmap)
- [License](#license)
- [Vision](#vision)

## Current Status

OpenSyria is in a maintainer-led seed phase.

The first phase focuses on preparing high-quality foundational datasets, defining schemas, validating sources, and building the public read-only datasets API. Public contribution will open gradually in the dataset repositories once the data model, review process, and validation rules are stable.

## Project Model

OpenSyria is organized around focused repositories:

| Repository | Purpose |
| --- | --- |
| `open-syria` | Organization overview, public roadmap, and project information |
| `datasets-api` | Public read-only API for released datasets |
| `data-geography` | Governorates, districts, subdistricts, cities, towns, villages, localities, coordinates, and external IDs |
| `data-universities` | Public and private universities, campuses, faculties, and higher education institutions |
| `data-transport` | Civil transport nodes, starting with airports and seaports from reusable sources |
| `data-heritage` | Cultural, heritage, archaeological, museum, landmark, and World Heritage references |
| `data-telecom` | Country code, area dialing codes, and public mobile/network prefix metadata |

Each dataset repository owns its canonical source files, schema, validation scripts, source attribution, contribution rules, and generated release artifacts. The API consumes versioned releases from those repositories rather than reading live branches.

## Initial Dataset Areas

| Dataset | Scope |
| --- | --- |
| Administrative geography | Governorates, districts, subdistricts, cities, towns, villages, localities, coordinates, administrative relationships, and external IDs |
| Universities | Public and private universities, campuses, faculties, institutional names, locations, and source-backed metadata |
| Civil transport nodes | Public airports and seaports first; railway and major bus nodes only when reusable sources are confirmed |
| Cultural and heritage sites | World Heritage records, museums, archaeological sites, landmarks, and public cultural references |
| Telecom dialing metadata | Country code, area dialing codes, and public mobile/network prefixes from official numbering references |

The universities dataset will be collected and reviewed manually because institutional information often needs careful checking across official websites, public records, and historical context.

The geography dataset can use more automation, but every record still needs reviewable source attribution. Automation and AI may help with discovery, cleaning, matching, translation, and deduplication; they are not accepted as sources by themselves.

## Data Principles

- **Public and non-personal**: OpenSyria focuses on reference data, not private or personal records.
- **Source-backed**: important values should be traceable to reviewable sources.
- **Legally reusable**: data must come from sources that allow redistribution and reuse.
- **Stable IDs**: public IDs should not change because a name, spelling, or source improves.
- **Multilingual**: Arabic names, English names, transliterations, aliases, and local variants can coexist.
- **Explicit uncertainty**: conflicting or incomplete sources should be recorded honestly.
- **Generated exports**: JSON is the canonical source format, while CSV, SQL, YAML, XML, GeoJSON, SQLite, and API responses can be generated from it.

## Source and Licensing Policy

Publicly visible data is not automatically open data. OpenSyria should only import or derive data from sources with clear reuse rights.

Preferred sources include public domain, CC0, CC BY, and other clearly open licenses. Sources such as OpenStreetMap, Wikidata, GeoNames, official publications, humanitarian data portals, and public statistical references may be used only when their licenses and attribution requirements are respected.

OpenSyria should not import from:

- Google Maps or other commercial map databases
- proprietary directories
- sources with unclear licensing
- no-redistribution or permission-required sources
- non-commercial-only sources when the resulting data needs broad reuse
- scraped websites whose terms do not allow dataset redistribution

No external dataset should be imported unless its license allows the intended redistribution and reuse.

## Out of Scope

OpenSyria does not collect or publish:

- personal data about individuals
- private addresses, phone numbers, IDs, student records, or account data
- security, military, checkpoint, or surveillance-related datasets
- unsourced political claims
- restricted or proprietary datasets that cannot be legally redistributed

## Public API

The public datasets API is maintained in `datasets-api`.

It provides read-only access to released datasets, including:

- dataset discovery
- release metadata
- search and filtering
- pagination
- stable record IDs
- source attribution
- multilingual response support
- OpenAPI documentation
- download metadata for released artifacts

The API uses versioned dataset releases as its data contract. In production, released JSON artifacts are verified and imported into a PostgreSQL/PostGIS read model before being served.

## Contribution Model

Public contribution is intended primarily for dataset repositories.

Normal dataset contributions should focus on:

- fixing incorrect records
- adding missing records within an approved dataset scope
- improving source attribution
- improving names, aliases, coordinates, relationships, and metadata
- reporting source conflicts or uncertainty

Schema expansions, such as adding a new field to a dataset, should go through maintainer review first. A useful field may be accepted when it has a clear public use case, available sources, validation rules, and a migration path for existing records.

The API repository is public but maintainer-led. Feature work for the API, website, admin tools, and platform backend is managed by the maintainers.

## Roadmap

Near-term priorities:

1. Complete the initial `data-geography` seed dataset.
2. Publish the first versioned geography release.
3. Import the geography release into `datasets-api`.
4. Prepare the first universities dataset manually.
5. Seed transport, heritage, and telecom reference datasets from reusable sources.
6. Publish clear contribution guides for dataset corrections and missing data.
7. Add generated exports such as CSV, SQL, YAML, XML, GeoJSON, SQLite, and TypeScript types.
8. Launch public documentation and contributor guidance in Arabic and English.

## License

Each repository defines its own license.

The likely structure is:

- **Code**: MIT or Apache-2.0
- **Data**: an explicit open data license
- **Documentation**: a permissive documentation license

Dataset licenses will be finalized before the first public data release.

## Vision

OpenSyria is an attempt to make Syrian public reference data easier to verify, improve, translate, connect, and reuse.

The long-term goal is a stable open data foundation that others can build on with confidence.
