# Changelog

All notable changes to this specification are listed here.
The format follows [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/),
and versions follow [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.0] - 2026-12-16

### Added

- Shared definitions DAT-090 to DAT-098, on a new page in English and French: one home for the small types, code lists and classes that several FPSOT models copied until now. DAT-090 asks each model to import them and to keep no copy of its own.
- The model `model/data-types.yaml`, now version 0.2.0, adds the types `JurisdictionCode`, `OpaqueId`, `SemanticVersion`, `Sha256Digest`, `MonthDay` and `LanguageTag`, the enumerations `Verification` and `VisibilityClass`, and the classes `Any`, `ProfileSource` and `LegalSource`. The patterns and values are those of the copies in the registry, decisions, fees, applications, case and data models specifications.
- `ProfileSource` takes the registry shape, with `version` optional. Where the copies differed, it takes the least restrictive form: `url` is optional, as in the fees copy (the registry and applications copies required it), and `date` is any non-empty string, as in the registry copy (the fees and applications copies required a calendar date).
- `LegalSource` joins the two copies: `uri` is required, `citation` (registry) and `otherLanguageUris` (decisions) are optional.
- `VisibilityClass` carries only the four codes of REG-070, with no meaning of its own; an informative sentence points at REG-070, which still defines them. `AGENTS.md` records this pointer as the one exception to the layer rule.
- One valid example uses every shared definition, and nine broken copies each fail on one of them.
- A `model` job in the continuous integration runs `model/test-model.sh` with the tools of the hash-pinned lock of `fpsot-org/GitHub-Actions`, so a change of a shared definition that breaks an example fails before other models copy it. The script now stops at once, with that reason, when `linkml-validate` is missing.

## [0.1.2] - 2026-11-07

### Fixed

- Links to the time zone data now name the Time Zone Database, instead of words such as "database" or "base".
- DAT-030 is split into two sentences so that each stays short. Its meaning is the same.
- The archived copy of RFC 7946 is now a snapshot of the `/info/rfc7946` page that the text links, instead of the `/rfc/rfc7946` page.

## [0.1.1] - 2026-11-04

### Changed

- Each RFC, ISO standard, Unicode annex and the time zone database now links to its source where the text names it.
- Each page that cites outside sources has a References section, with an archived copy where one exists.
- English text uses US spelling: "centimeters", "meters", "modeled", "License", "Summarize".
- The repository turns on the `references` and `us-spelling` checks in `.fpsot-checks`.

## [0.1.0] - 2026-11-04

### Added

- Text rules DAT-001 to DAT-006: UTF-8, Normalization Form C, I-JSON, multilingual text keyed by language tag, with English and French for FPSOT text.
- Date and time rules DAT-010 to DAT-016: instants in UTC with Z, fractional and leap seconds, no epoch numbers, dates, local times with a time zone, times of day.
- Duration and interval rules DAT-020 to DAT-024.
- Time zone rules DAT-030 to DAT-034: IANA names and fixed database releases.
- Number rules DAT-040 to DAT-043: large integers and exact decimals as strings, units.
- Money rules DAT-050 to DAT-055: amount and currency object, minor units, rounding, no binary floating point.
- Identifier rules DAT-060 to DAT-067: opaque strings, UUID version 7, identifiers from other bodies.
- Boolean and code value rules DAT-070 to DAT-073.
- Coordinate rules DAT-080 to DAT-082: WGS 84 and GeoJSON.
- LinkML model `model/data-types.yaml`, with examples and a test script.
- Comparison data for eight topics, with Canada and Québec rows.
- How-to guide on modelling a record with these types.

[Unreleased]: https://github.com/fpsot-org/fpsot-spec-data-types/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/fpsot-org/fpsot-spec-data-types/compare/v0.1.2...v0.2.0
[0.1.2]: https://github.com/fpsot-org/fpsot-spec-data-types/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/fpsot-org/fpsot-spec-data-types/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/fpsot-org/fpsot-spec-data-types/releases/tag/v0.1.0
