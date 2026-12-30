# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.14] - 2026-12-30

### Changed
- Updated `axios` to `^1.23.0`, `typescript` to `^7.1.2`, and `vitest` to `^5.1.2`.

## [1.0.13] - 2026-10-22

### Security
- Bumped `axios` to `^1.20.0` and `vitest` to `^5.0.5` (via `npm audit fix` / `ncu -u`), resolving 8 advisories (axios prototype pollution/ReDoS/SSRF issues, follow-redirects header bypass, nanoid infinite loop, postcss source-map read, source-map-js DoS, and vite/launch-editor issues).

### Changed
- **Breaking (metadata):** `engines.node` raised from `>=20` to `>=22`, and CI matrix dropped Node 20, because Vitest 5 requires Node `^22.12.0 || ^24.0.0 || >=26.0.0`. Updated `README.md` peer-runtime note to Node 22+ and synced `package-lock.json`'s root `engines` field accordingly.

## [1.0.12] - 2026-07-22

### Added
- Tag-triggered npm publish workflow (`.github/workflows/publish.yml`). Pushing a `v*.*.*` git tag now builds, tests, and publishes to npm with provenance. The workflow verifies the tag matches `package.json` version before publishing.
- GitHub Actions CI workflow (`.github/workflows/ci.yml`) that runs `npm ci`, `npm run build`, and `npm test` on Node 20, 22, and 24 for every push and PR to `main`. Status badge added to the README.
- Full test coverage for every API module: **142 tests** across 22 test files, covering all endpoints in `accounts`, `attributes`, `authentication`, `batches`, `containers`, `documents`, `drawers`, `files`, `folders`, `images`, `instances`, `integration`, `licensing`, `marks`, `notes`, `objecttypes`, `overlays`, `pages`, `tasks`, `users`, and `workflows`, plus the top-level `Library` flow.
- Testing infrastructure with [Vitest](https://vitest.dev) and [`axios-mock-adapter`](https://github.com/ctimmerm/axios-mock-adapter). Run with `npm test` or `npm run test:watch`.

### Changed
- **Breaking (metadata):** `engines.node` raised from `>=18` to `>=20`. Node 18 is EOL (April 2025), and Vitest 4 requires Node 20.12+. Consumers on Node 18 should upgrade to a supported LTS.
- `tsconfig.json` now excludes `test/**/*` and `**/*.test.ts` from the build so tests never leak into `dist/` or the published tarball.

## [1.0.11] - 2026-07-22

### Added
- `LICENSE` file (MIT) — was declared in `package.json` but previously missing from the repo and tarball.
- `README.md` with installation, quickstart, and a summary of all supported API groups.
- `repository`, `bugs`, `homepage`, and `engines.node` (`>=18`) fields in `package.json`.
- `prepublishOnly` script that runs `npm run build` before every publish to guarantee a fresh `dist/`.

### Changed
- Expanded `description` and `keywords` in `package.json` for better discoverability on npm.

## [1.0.10] - 2026-07-22

### Changed
- Bumped `axios` dependency range from `^1.15.0` to `^1.18.1`.
- Bumped `typescript` dev dependency from `^5.8.3` to `^7.0.2`.

### Fixed
- Resolved a high-severity dependency vulnerability reported by `npm audit`.

### Removed
- Dropped stray test build artifacts (`dist/__tests__/library.test.js` and its `.d.ts`) that had been accidentally shipped in `1.0.9`.

## [1.0.9] - Prior release

- Baseline release prior to the 1.0.10 dependency and packaging cleanup.

## [1.0.2] – [1.0.8]

Earlier releases were not tracked in a changelog. See the git history for details:
<https://github.com/manikumarkv/imageright-apis/commits/main>.

[Unreleased]: https://github.com/manikumarkv/imageright-apis/compare/v1.0.14...HEAD
[1.0.14]: https://github.com/manikumarkv/imageright-apis/compare/v1.0.13...v1.0.14
[1.0.13]: https://github.com/manikumarkv/imageright-apis/compare/v1.0.12...v1.0.13
[1.0.12]: https://github.com/manikumarkv/imageright-apis/compare/v1.0.11...v1.0.12
[1.0.11]: https://github.com/manikumarkv/imageright-apis/compare/v1.0.10...v1.0.11
[1.0.10]: https://github.com/manikumarkv/imageright-apis/compare/v1.0.9...v1.0.10
[1.0.9]: https://www.npmjs.com/package/tmhcc-ir-apis/v/1.0.9
