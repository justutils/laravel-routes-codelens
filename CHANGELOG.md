# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [0.2.4] - 2026-12-18

### Security

- Replace deprecated `vsce` and unused `vscode` dev packages with `@vscode/vsce`
- Refresh the lockfile to clear critical and high `npm audit` findings
- Pin `ovsx` as a dev dependency and run publish steps from local binaries with `npm ci --ignore-scripts`

### Added

- `CI` workflow that builds, tests and packages the extension on pull requests to master
- `Release` workflow that tags and publishes automatically when a merge to master changes the version in `package.json`
- GitHub release with the `.vsix` attached and notes taken from this changelog

### Changed

- Point repository links to the justutils organization

## [0.2.3] - 2026-04-29

### Added

- Resolve Laravel actions declared on child controllers back to the declaring parent method, including alias imports and trait-provided methods
- 100% test coverage gate

## [0.2.2] - 2026-04-27

### Fixed

- Improve CodeLens reliability across marketplace installs by resolving routes from the current document workspace folder
- Use safer `php artisan route:list --json` execution with explicit extension output logging for runtime diagnostics

### Added

- GitHub Actions workflow to publish extension releases to VS Code Marketplace and Open VSX on version tags

## [0.2.1] - 2025-02-27

### Added

- Extension icon (icon.png) in package and details view

## [0.2.0] - 2025-02-27

### Added

- When a controller method is linked to multiple routes (e.g. GET and POST to the same URI), all routes are now shown on separate CodeLens lines above the method instead of only the last one
- Pure `buildCodeLensItems` module and unit tests for multi-route CodeLens logic (100% coverage)

### Changed

- Route list is stored as one array of route info per action, so multiple routes per action are preserved
- `RouteService.getRoutesForAction(action)` now returns an array of route info (replaces `getRouteForAction` which returned a single route)

## [0.1.2] - 2025-02-27

### Fixed

- Add `@types/vscode` so `vsce package` compiles successfully (vscode@0.9.9 types were outdated)

## [0.1.1] - 2025-02-27

### Added

- Check for `artisan` in workspace root before running `php artisan route:list`; skip command and return empty routes in non-Laravel projects to avoid errors and console noise

## [0.1.0] - 2025-02-27

### Added

- CodeLens above Laravel controller methods showing route method, URI, and route name
- Command "Laravel Routes: Refresh route list" to reload routes after editing `routes/*.php`
- Unit tests with full coverage for route parsing and controller parsing logic
