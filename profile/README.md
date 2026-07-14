# OpenSyria

[![Website](https://img.shields.io/badge/website-opensyria.org-007f69)](https://opensyria.org)
[![API Docs](https://img.shields.io/badge/API-docs-0b5fff)](https://api.opensyria.org/docs)
[![GitHub](https://img.shields.io/badge/GitHub-Open--Syria-24292f?logo=github)](https://github.com/Open-Syria)

OpenSyria is an open source public data commons for Syria.

The project builds reliable, structured, reusable public reference datasets and a documented read-only API so developers, researchers, students, journalists, civic technologists, and community projects do not have to rebuild the same foundations from scattered PDFs, maps, directories, spreadsheets, and public databases.

OpenSyria focuses on public, non-personal, source-backed reference data.

## Live Services

| Service | URL |
| --- | --- |
| Website | <https://opensyria.org> |
| API documentation | <https://api.opensyria.org/docs> |
| OpenAPI document | <https://api.opensyria.org/openapi.json> |
| GitHub organization | <https://github.com/Open-Syria> |

## Active Repositories

| Repository | Purpose |
| --- | --- |
| [`website`](https://github.com/Open-Syria/website) | Public OpenSyria website |
| [`datasets-api`](https://github.com/Open-Syria/datasets-api) | Public read-only API for released datasets |
| [`data-geography`](https://github.com/Open-Syria/data-geography) | Syrian administrative geography dataset |
| [`data-universities`](https://github.com/Open-Syria/data-universities) | Syrian universities and higher education reference dataset |
| [`data-transport`](https://github.com/Open-Syria/data-transport) | Syrian transport locations, dated status snapshots, and route observations dataset |
| [`data-telecom`](https://github.com/Open-Syria/data-telecom) | Syrian telecom numbering reference dataset |

Planned or future dataset areas may include cultural and heritage references, public institution directories, and other reusable civic reference datasets when source and licensing requirements are clear.

## Data Flow

OpenSyria separates canonical data repositories from the public API.

```text
dataset repositories -> versioned release artifacts -> verified imports/read models -> datasets API -> public users
```

Dataset repositories own canonical JSON files, schemas, validation scripts, source attribution, generated artifacts, and release manifests.

The API consumes pinned versioned releases. It does not read live `main` branches at runtime.

## Current Status

The production website and public API documentation are live.

Current active dataset work:

- `data-geography` has a released public source-backed dataset for governorates, districts, subdistricts, and localities.
- `data-universities` has a released public higher education reference dataset with reviewed university identity data and related artifacts.
- `data-transport` has a released public transport reference dataset with source-reviewed transport and trade locations, dated status snapshots, and high-level route observations.
- `data-telecom` has an initial source-backed telecom numbering dataset for Syria country code `+963`, fixed area codes, public operator references, mobile prefixes, and reserved or private numbering ranges.
- `datasets-api` serves released dataset metadata, geography endpoints, university endpoints, transport endpoints, source attribution, OpenAPI documentation, and localized response envelopes from pinned dataset releases. Telecom endpoints are not exposed yet.

OpenSyria remains maintainer-led while dataset models, review policy, release workflow, and contribution quality gates stabilize.

## Data Principles

- **Public and non-personal**: OpenSyria publishes reference data, not private records.
- **Source-backed**: important values should be traceable to reviewable public sources.
- **Legally reusable**: data must come from sources that allow redistribution and reuse.
- **Stable IDs**: public IDs should not change because names, spellings, or sources improve.
- **Multilingual**: Arabic names, English names, transliterations, aliases, and local variants can coexist.
- **Explicit uncertainty**: conflicts and gaps should be represented honestly.
- **Generated exports**: JSON is canonical; CSV, SQL, YAML, XML, NDJSON, GeoJSON, SQLite, and API responses can be generated from it.

## Source and Licensing Policy

Publicly visible information is not automatically open data.

OpenSyria should only import, derive, or redistribute data from sources with clear reuse rights, such as public domain, CC0, CC BY, official open data publications, Wikidata-compatible sources, OpenStreetMap-compatible workflows, GeoNames-compatible data, humanitarian data portals, or other sources whose license and attribution requirements can be honored.

OpenSyria should not import from:

- Google Maps or other commercial map databases,
- proprietary directories,
- sources with unclear licensing,
- no-redistribution or permission-required sources,
- non-commercial-only sources when broad reuse is required,
- scraped websites whose terms do not allow dataset redistribution.

## Out of Scope

OpenSyria does not collect or publish:

- personal data about individuals,
- private addresses, phone numbers, IDs, student records, or account data,
- security, military, checkpoint, or surveillance-related datasets,
- unsourced political claims,
- restricted or proprietary datasets that cannot be legally redistributed.

## Contributing

Public contribution is intended primarily for dataset repositories.

Good dataset contributions include:

- fixing incorrect records,
- adding missing records within an approved dataset scope,
- improving source attribution,
- improving names, aliases, coordinates, relationships, and metadata,
- reporting source conflicts or uncertainty,
- improving documentation and examples.

Website and API implementation work is maintainer-led. Public issues and small corrections are welcome, but broad changes should be discussed before a pull request is opened.

For a normal dataset contribution:

1. Choose the dataset repository that owns the record.
2. Read that repository's `CONTRIBUTING.md` and detailed `contributions/README.md`.
3. Keep changes focused on canonical files under `data/` and source attribution unless a maintainer approved broader work.
4. Use only public, legally reusable sources and include source links or source IDs in the pull request.
5. Run the repository validation command before opening the pull request.
6. Explain what changed, why it changed, which files were edited, and which sources support the change.

Start with the repository-specific contribution guide:

| Repository | Start here | Detailed workflow |
| --- | --- | --- |
| `data-geography` | [`CONTRIBUTING.md`](https://github.com/Open-Syria/data-geography/blob/main/CONTRIBUTING.md) | [`contributions/README.md`](https://github.com/Open-Syria/data-geography/blob/main/contributions/README.md) |
| `data-universities` | [`CONTRIBUTING.md`](https://github.com/Open-Syria/data-universities/blob/main/CONTRIBUTING.md) | [`contributions/README.md`](https://github.com/Open-Syria/data-universities/blob/main/contributions/README.md) |
| `data-transport` | [`CONTRIBUTING.md`](https://github.com/Open-Syria/data-transport/blob/main/CONTRIBUTING.md) | [`contributions/README.md`](https://github.com/Open-Syria/data-transport/blob/main/contributions/README.md) |
| `data-telecom` | [`CONTRIBUTING.md`](https://github.com/Open-Syria/data-telecom/blob/main/CONTRIBUTING.md) | [`contributions/README.md`](https://github.com/Open-Syria/data-telecom/blob/main/contributions/README.md) |
| `datasets-api` | [`CONTRIBUTING.md`](https://github.com/Open-Syria/datasets-api/blob/main/CONTRIBUTING.md) | [`docs/pull-request-workflow.md`](https://github.com/Open-Syria/datasets-api/blob/main/docs/pull-request-workflow.md) |
| `website` | [`CONTRIBUTING.md`](https://github.com/Open-Syria/website/blob/main/CONTRIBUTING.md) | [`docs/pull-request-workflow.md`](https://github.com/Open-Syria/website/blob/main/docs/pull-request-workflow.md) |

## Public API

The public API is maintained in [`datasets-api`](https://github.com/Open-Syria/datasets-api).

It provides:

- dataset discovery,
- release metadata,
- geography endpoints,
- university endpoints,
- transport endpoints for locations, dated status snapshots, and route snapshots,
- stable record IDs,
- source attribution,
- search, filtering, and pagination,
- localized response messages,
- OpenAPI documentation.

Documentation is available at <https://api.opensyria.org/docs>.

Telecom data is currently prepared in `data-telecom` release artifacts but is
not yet exposed through public API endpoints.

## Roadmap

Near-term priorities:

1. Keep the production website and API deployment stable.
2. Expand released geography, university, transport, and telecom coverage through reviewed source-backed updates.
3. Improve contributor workflows for dataset corrections and missing records.
4. Add more generated export formats where useful.
5. Publish clearer Arabic and English contributor guidance.
6. Evaluate the next dataset areas only after source and licensing policy is clear.

## License

Each repository defines its own license.

The general project direction is:

- code under a permissive open source license,
- data under an explicit open data license,
- documentation under a permissive documentation license.

Always check the license file in the repository you are using.

## Vision

OpenSyria is an attempt to make Syrian public reference data easier to verify, improve, translate, connect, and reuse.

The long-term goal is a stable open data foundation that others can build on with confidence.
