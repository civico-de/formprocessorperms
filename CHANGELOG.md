# Changelog

## [Unreleased]

## [2.0.1] - 2026-12-30

### Changed

- The manual lives in `docs/handbook/`. CiviCRM shows it with handbook 0.5.0 or newer.

### Security

- Form processors now preserve built-in permission definitions, including implied permissions and restrictions for disabled components.

## [2.0.0] - 2026-11-14

### Added

- User handbook in English and German, shown by the handbook extension and published as the
  documentation site.

### Changed

- Licensed under AGPL-3.0-or-later.
- Requires CiviCRM 6.16 or newer.

## [1.0.1] - 2026-10-30

### Added

- Registers every permission string configured on a Form Processor instance through
  `hook_civicrm_permission`, so it can be assigned to Standalone roles and appears in the Drupal
  permissions UI.
- Declares `form-processor` and `action-provider` as required extensions.
- Supports PHP 8.2 and later.

### Fixed

- A failing query for the configured permission strings is reported instead of being silently
  ignored.

[Unreleased]: https://github.com/civico-de/formprocessorperms/compare/v2.0.1...HEAD
[2.0.1]: https://github.com/civico-de/formprocessorperms/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/civico-de/formprocessorperms/compare/v1.0.1...v2.0.0
[1.0.1]: https://github.com/civico-de/formprocessorperms/releases/tag/v1.0.1
