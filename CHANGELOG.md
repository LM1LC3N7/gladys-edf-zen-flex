# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.4] - 2026-12-08

### Fixed

- French trademark notice: elision ("d'") before the owner's name

## [0.1.3] - 2026-12-08

### Changed

- Trademark notice for EDF in the documentation

## [0.1.2] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.1] - 2026-11-11

### Added

- The type of each EDF Zen Flex day (Éco, Sobriété, Bonus), read from the public
  page of the EDF website the day before (no account, the module's own
  User-Agent), fed to the `zen-flex` tariff calendar of Gladys. A day not
  announced stays unknown; an answer of an unexpected form is refused as a
  whole and shown in the status.
- The "EDF Zen Flex" contract template, priced by the Gladys rule engine:
  Éco and Sobriété days, peak hours 08:00-13:00 and 18:00-20:00, prices and
  subscription pre-filled from the EDF grid of 2026-09-15.
- The scene trigger "EDF Zen Flex day announced", with the type and the date
  of tomorrow, once per announced day.
- Readings at fixed Paris times only while something is missing (3 a normal
  day), never closer than 10 minutes, restarts included; pauses on 429 and 403.
- The status names the days of the Sobriété season never read (priced as Éco
  days, never caught up: EDF answers for today and tomorrow only).

[Unreleased]: https://github.com/LM1LC3N7/gladys-edf-zen-flex/compare/v0.1.4...HEAD
[0.1.4]: https://github.com/LM1LC3N7/gladys-edf-zen-flex/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-edf-zen-flex/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-edf-zen-flex/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-edf-zen-flex/releases/tag/v0.1.1
