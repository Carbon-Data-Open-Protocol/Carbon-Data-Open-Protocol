# Changelog

All notable changes to the CDOP JSON schemas are in this file.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
The versions follow [Semantic Versioning](https://semver.org/) from `2.1.0`.

## [Unreleased]

## [3.0.0] - 2026-12-04

This release has breaking changes.
A payload that was valid against `2.1.0` can be invalid against `3.0.0`: many fields moved to new paths, and new objects and fields are required.
The "Changed" section lists where each moved field is now.

### Added

- New schemas: `Additionality`, `Methodology_Metadata`, `Registry_Metadata`, `Validation_Metadata`, `Verification_Metadata`, and `VVB`.
- `Full_List`: the required objects `additionality`, `methodology_version`, `project_methodology_history`, `project_registry_history`, and `vvb`, and the optional object `standard`.
- `project.validation[]` in `Validation_Metadata` and `Full_List`. Each item is one validation event, with its dates, stages, status history, report, and life-cycle assessment (`lca[]`).
- `project.verification[]` in `Verification_Metadata` and `Full_List`. Each item is one verification event, with its reporting period, verified quantity, deductions, report links, credential issuer, and status history.
- `registry.registry_id`, `registry.registry_name`, and `registry.registry_website`, and `project_registry_history` with `registrations[]` and a status history, in `Registry_Metadata` and `Full_List`.
- Keys that join entities:
  - A `project_id` in most entity objects, for example `issuance.project_id` and `cobenefits.project_id`, and `estimations.estimation_project_id`. Each references `project.project_id`.
  - `crediting_program.crediting_program[].crediting_program_id` (required).
  - `issuance.issuance[].verification_id`: the verification event of each batch.
  - `unit.registry_project_id` (required): the project's identifier on its registry. References `registrations[].registry_project_id`.
  - `estimations.validation_id`: the validation event of the estimation.
  - `methodology_version.methodology_id`: References `methodology.methodology_id`
  - `project_methodology_history.methodology_id`: References `methodology.methodology_id`
  - `project_methodology_history.methodology_version_id`: References `methodology_version.methodology_version_id`
  - `project_registry_history.registrations[].registry_id`: References `registry.registry_id`
  - `project_registry_history.registrations[].crediting_program_id`: References `crediting_program.crediting_program[].crediting_program_id`
- The `x-cdop-references` annotation on key fields.
  When the `associated_entity` of a field is not the first segment of its field path, the field is a key to that entity.
  The annotation gives the field path of the referenced field, for example `issuance.project_id` references `project.project_id`.
- `crediting_program.previous[]` for the project's previous crediting programs.
- New enum values:
  - `cobenefits.cobenefit_target[]`: `unit_type` `Length`, `unit_symbol` `km`, and `unit_monitoring_frequency` `Quarterly` and `Semi-annually`.
  - `crediting_program.crediting_program[].crediting_program_name`: `Woodland Carbon Code`.
  - `unit.descriptor[].type`: `PCU` and `WCU`.
  - `agreement.project_financing_stage`: `Completed`, `De-registered`, `Inactive`, `Rejected`, and `Withdrawn`.
- Examples for the new schemas: `examples/additionality.json`, `examples/methodology_metadata.json`, `examples/registry_metadata.json`, `examples/validation_metadata.json`, `examples/verification_metadata.json`, and `examples/vvb.json`.
  `scripts/validate_examples.py` validates them.

### Fixed

- Enum values that joined two values are now separate values:
  - `unit.descriptor[].type`: `VER, CER` is now `VER` and `CER`, and `A6.4 ER, MCU` is now `A6.4 ER` and `MCU`.
  - `unit.status[].status`: `Deposited Released` is now `Deposited` and `Released`.
- The Enum value for `unit.status[].status`: `Accepted Pending Payment` is now `Pending Payment`.
- `agreement.project_financing_stage`: `Feasability` is now `Feasibility`, and `Pre-feasability` is now `Pre-feasibility`.
- The description of `project.project_id` says that it is the globally unique identifier for the project.

### Changed

- Fields moved to new paths. Put these fields at their new paths:
  - Validation: the `validation` object (`validation.validation[]`, `validation.event[]`, `validation_body_name`, `validation_date`, and `validation_report`) is now `project.validation[]`.
    `validation_id` is a string, not an integer.
  - Verification: `project.audits[]`, and `date_of_verification`, `verification_period_start`, and `verification_period_end` in `issuance.issuance[]`, are now `project.verification[]`.
  - Labels and certifications: `project.project_level[]` is now `project.accreditation[]` and `project.compliance[]`, and `project.other[]` is now part of `project.accreditation[]`.
    `unit.unit_level[]` is now `unit.accreditation[]` and `unit.compliance[]`, and `unit_level_accreditation_id` is in each `unit.accreditation[]` item.
  - Standard: `crediting_program.standard[]`, `initial_standard_version`, and `current_standard_version` are now `standard.standard[]` and `standard.version[]`.
    `crediting_program.carbon_standard_level_accreditation` is now `standard.carbon_standard_level_accreditation`.
  - Methodology: `methodology.versions[]` is now `methodology.details`, `methodology_version`, and `project_methodology_history`.
  - Estimations: `estimation_id`, `estimation_event_date`, and `estimated_issuance_date` moved from `estimations.estimation_event[]` to `estimations`.
    `estimation_id` is a string, not an integer.
    `estimated_annual_emissions_mitigation` and `estimated_total_emissions_mitigation` moved from `project.mitigation[]` to `estimations.mitigation[]`.
    `project.estimated_total_years` is now `estimations.estimation_event[].estimated_total_years`.
  - Registry: `project.current_registry_project_id` is now `unit.registry_project_id` and `project_registry_history.registrations[].registry_project_id`.
    `registry.current_registry` and `registry.current_project_issuance_registry` are now `registry.registry_name` and `project_registry_history.registrations[]`.
  - Previous crediting programs: `project.previous_project_crediting_program` and `registry.previous[].previous_project_crediting_program_name` are now in `crediting_program.previous[]`.
- Schemas that contain only part of `Full_List` follow the moves above:
  - `Crediting_Period` no longer contains `validation`.
  - `Disclosures` contains `crediting_program.previous[]` in place of `registry`.
  - `Estimations` contains only `estimations`.
  - `Issuances` no longer contains `project`.
  - `Labels_Certifications` contains `standard` in place of `crediting_program`.
  - `Project_Approach_Details` contains `standard` and no longer contains `methodology`, `registry`, or `validation`.
  - `Unit_Description` no longer contains `project`.
- Required objects:
  - `Full_List` requires `additionality`, `crediting_program`, `methodology`, `methodology_version`, `project_methodology_history`, `project_registry_history`, `registry`, and `vvb`, and no longer requires `validation`.
  - `Project_Approach_Details` requires `crediting_program`.
  - `Estimations` requires only `estimations`, and `Unit_Description` requires only `unit` and `vintage`.
  - `Crediting_Period` and `Issuances` require no object.
- `is_current` is optional in `project.status[]`, `estimations.status[]`, and `unit.status[]`.
- The `x-cdop-field-id` numbers are renumbered, and the values of the other `x-cdop-*` annotations are in lowercase (except `x-CDOP-schema` itself).
- The examples describe one project at the current schema paths, and their CDOP identifiers are UUIDs.

### Removed

- `project.activity_type`, `project.project_id_type`, and `project.project_identifier`.
  Use `project.project_id` for the project's globally unique identifier.
- `registry.origin_registry`, and `previous_project_registration_id`, `previous_project_rejection_date`, and `previous_project_rejection_reason` in `registry.previous[]`.
- `issuance.issuance[].issuance_status`.
- `auditor_name`, `auditor_site_visit_start_date`, `auditor_site_visit_end_date`, and `verification_report_date` in `project.audits[]`.
  Use `vvb` and `project.verification[]`.

## [2.1.0] - 2026-11-05

The first release that uses this release process.

### Added

- A versioned `$id` in each schema.
- The `VERSION` file and a release workflow.
- `scripts/validate_examples.py` and a workflow that validates the examples on each pull request.
- A link to the latest release in the README.
- An example for Labels and Certifications: `examples/labels_certifications.json`.

### Fixed

- `scripts/generate_json_schemas.py` handles typos and letter case in field paths (#44). This changes two schemas:
  - `Co_Benefits` and `Full_List`: `overview_of_the_projects_approach_to_ track_and_quantify` (with a space) is now `overview_of_the_projects_approach_to_track_and_quantify`.
  - `Full_List`: the array `crediting period` is merged into `crediting_period`.
  - `Full_List`: the required field `unit.credit_blockblock_start` is now `unit.credit_block[].block_start`, the same as in `Unit_Description`.
    If you validate against `Full_List`, put `block_start` in each `credit_block[]` item.
- `Project_Approach_Details` and `Full_List`: the `standard_name` value `Verificed Carbon Standard (VCS)` is now `Verified Carbon Standard (VCS)`.
- `Full_List`: `carbon_crediting_standard.carbon_standard_level_accreditation` is now `crediting_program.carbon_standard_level_accreditation`, the same as in `Labels_Certifications`.
- The README link to the Co-Benefits schema points to `Co_Benefits.schema.json`.
- The migration guide says that legacy arrays of objects stay arrays of objects.
- The examples use only values from the enumerated values lists, and they are valid against their schemas.
- Each example field is at its schema path, so the validator checks it.
  Before, 65 fields were at other paths, and `additionalProperties: true` let the validator skip them.

### Changed

- `project.compliance_market_id` is optional (`0..*`) in `Labels_Certifications` and `Full_List`.
  A project that is not in a compliance scheme can leave it out.
- The migration guide moved to `docs/MIGRATION-v1-to-v2.md`.

### Removed

The `json_schema_legacy/` and `examples_legacy/` folders are removed from `main`.
The legacy files are available from the `v1.0.0` release.

## [2.0.0] - 2026-09-17

Version 2, announced at Climate Week NYC 2026.
This release has breaking changes.
Read the [migration guide](https://github.com/Carbon-Data-Open-Protocol/Carbon-Data-Open-Protocol/blob/main/docs/MIGRATION-v1-to-v2.md) before you update.

The `v2.0.0` tag was made later, from commit `eff6ca3` (2026-09-16), the last schema update before the announcement.
The `$id` of each schema in this release does not contain a version.

### Added

- Schemas that `scripts/generate_json_schemas.py` makes from `docs/CDOP_SCHEMA.xlsx`.
- New schemas:
  `Unit_Description`, `Crediting_Period`, `Estimations`, `Co_Benefits`,
  `Durability_Permanence`, `Project_Finance`, `Labels_Certifications`, and `Full_List`.
- `enum` constraints from `docs/CDOP Enumerated Values Lists.xlsx`.
- `x-cdop-*` annotations with CDOP metadata for each field.

### Changed

- New file names with the `.schema.json` suffix.
- Fields are in entity objects, for example `project`, `project_stakeholder`, `registry`, `issuance`, and more.
- Many fields have new names, for example `project.name` is now `project.project_name`.
- Top-level entity objects that contain required fields are required.
- `additionalProperties` is `true`.
- Forecast data moved from `Issuances` to `Estimations`.

## [1.0.0] - 2025-09-23

Version 1, announced at Climate Week NYC 2025.
These legacy schemas are deprecated. Use `2.0.0` or later.

The `v1.0.0` tag was made later, from commit `1b61e58`.
The schemas are in the root folder of this release.

### Added

Schemas `location_details`, `project_approach_and_details`, `issuances`, and `disclosures` and an example for each schema.

[Unreleased]: https://github.com/Carbon-Data-Open-Protocol/Carbon-Data-Open-Protocol/compare/v3.0.0...HEAD
[3.0.0]: https://github.com/Carbon-Data-Open-Protocol/Carbon-Data-Open-Protocol/releases/tag/v3.0.0
[2.1.0]: https://github.com/Carbon-Data-Open-Protocol/Carbon-Data-Open-Protocol/releases/tag/v2.1.0
[2.0.0]: https://github.com/Carbon-Data-Open-Protocol/Carbon-Data-Open-Protocol/releases/tag/v2.0.0
[1.0.0]: https://github.com/Carbon-Data-Open-Protocol/Carbon-Data-Open-Protocol/releases/tag/v1.0.0
