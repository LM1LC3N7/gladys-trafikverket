# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.2] - 2026-12-04

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

### Changed

- Declared for Sweden only (`countries: ["SE"]`): the Gladys catalog of an
  instance located elsewhere no longer lists it in its browse views (the
  search still finds it). Requires Gladys 5.3.0 or later.

## [0.1.1] - 2026-10-24

### Added

- The road weather stations of Trafikverket (Sweden) in Gladys, read only
  through the official open API with your own free key: air and road
  temperature, dew point, humidity, visibility, wind, gusts, precipitation,
  rain and snowfall, ice, snow and water on the road. Up to five stations,
  by name or id, one request per interval (10 minutes by default).
- Only fresh measurements are published (newer than the last one, at most
  one hour old); a clean restart does not publish the last one again (a
  hard stop within the minute after a read may publish it once more, never
  past the age limit).
- A refused key stops the reads until the key changes or the test button
  succeeds; 429/5xx pause the reads (1 minute to 6 hours). The key is never
  logged nor written under `/data`.

[Unreleased]: https://github.com/LM1LC3N7/gladys-trafikverket/compare/v0.1.2...HEAD
[0.1.2]: https://github.com/LM1LC3N7/gladys-trafikverket/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-trafikverket/releases/tag/v0.1.1
