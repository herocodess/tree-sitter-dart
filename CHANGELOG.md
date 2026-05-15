# Changelog

## [1.0.5] - 2026-05-15

### Fixed
- Restore `prebuilds/` to the npm `files` array so prebuilt binaries actually
  ship in the tarball. 1.0.4 published with prebuilds omitted from `files`,
  which forced node-gyp rebuilds against the system C toolchain on every
  install — cold installs on bare CI runners (no Xcode / no MSVC) failed.

### Added
- Prebuild matrix expanded to all five required platforms: darwin-arm64,
  darwin-x64, linux-x64, linux-arm64, win32-x64. Publish step now hard-fails
  if any of the five binaries is missing from the artifact bundle.

## [1.0.0] - 2026-03-31

### Added
- Published as @driftlog/tree-sitter-dart
- Prebuilt N-API binaries for darwin-arm64, linux-x64, linux-arm64
- node-gyp-build for reliable binary loading with source fallback

### Base
- Grammar and N-API bindings from UserNobody14/tree-sitter-dart
  (https://github.com/UserNobody14/tree-sitter-dart)
- Supports tree-sitter@0.22+
