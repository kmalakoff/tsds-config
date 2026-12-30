# Changelog

All notable changes to tsds-config are documented here.

## [1.2.0] - 2026-12-29

### Changed

- `tsconfig.json` sets `module` and `moduleResolution` to `nodenext` (were `esnext` and `node`). TypeScript now resolves a package's `exports` map the way Node does, so a package's tests can import it by name and type-check, and type checking moves off the `node` mode that TypeScript 6 deprecates. Emitted code is unchanged. A dependency whose types describe a different module format than Node loads can now report errors, such as a default import that is not callable; import its named export instead.

## [1.0.10] - 2026-12-05

### Changed

- `biome.json` no longer names a biome schema version, so biome stops printing "The configuration schema version does not match the CLI version" each time it is newer than the config. The settings are unchanged.

## [1.0.9] - 2026-11-16

### Changed

- `biome.json` turns off `noComponentHookFactories` for files under `test/`, so components can be defined inside tests.
