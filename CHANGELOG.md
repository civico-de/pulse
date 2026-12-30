# Changelog

## [Unreleased]

## [1.0.1] - 2026-12-30

### Fixed

- Changing the CMS update mode or system severity threshold takes effect without waiting for cached results to expire.
- On Drupal, the fatal error check reads only the latest watchdog entry after counting errors.
- Disk warnings show a single percent sign for each value.

## [1.0.0] - 2026-12-05

### Changed

- First stable release. The monitoring guide includes a first endpoint check and screenshots of the endpoint response and duplicate-contact warning.

## [0.11.2] - 2026-12-02

### Fixed

- The fatal errors check on Drupal shows type, function, file and line of the latest watchdog entry instead of its raw placeholders. The error text itself is left out, since it may carry request data.

## [0.11.1] - 2026-11-19

### Changed

- The manual lives in `docs/handbook/`. CiviCRM shows it with handbook 0.5.0 or newer.

## [0.11.0] - 2026-11-14

### Changed

- Requires CiviCRM 6.16 or newer.

## [0.10.2] - 2026-10-26

### Fixed

- The `pulse_jobs` check no longer reports jobs as late or never run outside the Production
  environment when CiviCRM refuses to run them there.

## [0.10.1] - 2026-10-26

### Fixed

- The host status check never judges a job named `health`, the host's own health run, so one
  failed run no longer keeps the check failing.

## [0.10.0] - 2026-10-26

### Added

- A token-protected endpoint at `civicrm/pulse` for HTTP uptime monitors: HTTP 200 when the web
  server, PHP, the CMS, CiviCRM and the database answer and cron ran recently, 503 otherwise.
- Status checks on the system status page for pending updates, stuck jobs and queues, failed
  payment webhooks, disk space, PHP fatal errors, broken CiviRules configuration and duplicate
  contacts.
- A host status file through which a host reports backups and other host-side jobs.
- Support for Standalone, Drupal and WordPress.

[Unreleased]: https://github.com/civico-de/pulse/compare/v1.0.1...HEAD
[1.0.1]: https://github.com/civico-de/pulse/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/civico-de/pulse/compare/v0.11.2...v1.0.0
[0.11.2]: https://github.com/civico-de/pulse/compare/v0.11.1...v0.11.2
[0.11.1]: https://github.com/civico-de/pulse/compare/v0.11.0...v0.11.1
[0.11.0]: https://github.com/civico-de/pulse/compare/v0.10.2...v0.11.0
[0.10.2]: https://github.com/civico-de/pulse/compare/v0.10.1...v0.10.2
[0.10.1]: https://github.com/civico-de/pulse/compare/v0.10.0...v0.10.1
[0.10.0]: https://github.com/civico-de/pulse/releases/tag/v0.10.0
