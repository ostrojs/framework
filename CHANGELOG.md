# Changelog

All notable changes to **@ostro/framework** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.1.1] - 2027-01-02

### Security
- Updated minimum dependency versions to include `lodash.set` removal/replacement (`@ostro/config@^2.0.1`, `@ostro/container@^2.0.1`, `@ostro/cookie@^2.0.1`) and `bcrypt@^6.0.0` (`@ostro/encryption@^2.0.1`, #30).

### Changed
- Updated minimum dependency versions for `@ostro/router@^2.1.0` (`router.fallback()`), `@ostro/support@^2.2.0` (`mask`, `squish`, regex-safe replace), and `@ostro/validation@^2.1.0` (`uuid`, `json`).

## [2.0.1] - 2026-12-19

### Changed
- Standardized `LICENSE.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `CHANGELOG.md`, and `package.json` metadata.

## [2.0.0] - 2026-12-17

### Added
- Full TypeScript support with strict type definitions and `@ostro/contracts` integration.
- Comprehensive unit test suite targeting 100% statement, branch, function, and line coverage.
- Open-source community documentation (`CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `LICENSE.md`).

### Changed
- Standardized build pipeline, Jest configuration, and dependency versions across the OstroJS 2.x ecosystem.
