# Changelog

## v3.0.0 (2026-12-30)

### Breaking

- React 16 and 17 are no longer supported. The `react` and `react-dom` peer dependency range is now `^18.0.0 || ^19.0.0`. Applications on React 16 or 17 should stay on v2.x.
- The package is now built with the automatic JSX runtime and imports from `react/jsx-runtime`.

### Added

- Support for React 19

### Changed

- Update dependency @parallelmarkets/vanilla to version 3.0.0

### Fixed

- `getProfile` returned by `useParallel` now has a stable identity across renders. Previously a new function was created on every render, so using it as a `useEffect` dependency caused an infinite loop of `profile` requests

### Enhancements

- Replaced `babel-preset-react-app` with `@babel/preset-react` and `@babel/preset-typescript`, and upgraded Babel packages to their latest minor/patch versions
- Bumped transitive dependencies (cross-spawn, http-proxy-middleware, terser, ws) to address security vulnerabilities

## v2.1.4 (2026-12-30)

### Changed

- Update dependency @parallelmarkets/vanilla to version 2.1.4

### Enhancements

- Upgraded @types/node to v26 and Node.js to 26.15.1. No changes to the public API.

## v2.1.3 (2026-12-04)

### Changed

- Update dependency @parallelmarkets/vanilla to version 2.1.3

### Enhancements

- Upgraded development dependencies (Babel, ESLint, Jest, Rollup and its plugins, typescript-eslint v8, @types/node v24) and Node.js to 24.22.2. No changes to the public API.

## v2.1.2 (2024-10-10)

### Changed

- Update dependency @parallelmarkets/vanilla to version 2.1.2

## v2.1.1 (2024-05-02)

### Fixed

- A bug was fixed in our React package to ensure `getProfile` remains a function (#25)

## v2.1.0 (2024-04-26)

### Changed

- Updated types to ensure consistency with all supported options (#23). Some types (ProfileAPIResponse / IndividualProfile / BusinessProfile) are
  now exported from @parallelmarkets/vanilla instead of @parallelmarkets/react

### Enhancements

- Upgraded to pnpm 9 (#20)

## v2.0.1 (2024-03-07)

### Enhancements

- Update React library SDK to pass library context to the Parallel JS for logging/debugging purposes

## v2.0.0 (2023-10-06)

- Updates APIs to use [Case Management APIs](https://developer.parallelmarkets.com/docs/server/case-management-api/introduction).

### Enhancements

- Documentation updated with improved samples.
- Sample JavaScript app updated and improved.

### Removed

- Functions for getting Accreditation / Identity information directly (you should rely on server integrations for this information going forward)

## v0.0.7 (2022-11-01)

### Enhancements

- Add explicit peer support for React ^18.0.0 (#8)
- Remove test files from published package (#8)

## v0.0.6 (2022-10-31)

### Enhancements

- Minor documentation fixes (#7)
- Added the `getBlockchain` function for the new Blockchain API (#7)
