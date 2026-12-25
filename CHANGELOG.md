# Changelog

All notable changes to this package are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/), and versions follow
[Semantic Versioning](https://semver.org/).

## [0.1.0-alpha.3] — 2026-12-25

### Fixed

- The published tarball carried only `lib/index.js` while that file imports
  eleven siblings, so importing the package failed with `ERR_MODULE_NOT_FOUND`.
  The `files` list now ships every compiled module under `lib/`.

## [0.1.0-alpha.2] — 2026-12-17

### Changed

- Published by the release workflow over npm OIDC trusted publishing; the
  version carries a provenance attestation. No functional change since
  `0.1.0-alpha.1`.

## [0.1.0-alpha.1] — 2026-12-17

### Added

- The first standalone release: the session-query service, split out of the
  `astra-harness` tree with the corpus, sources, filters, tracing, extraction
  and cold-read paths.
