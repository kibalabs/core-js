# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) with some additions:
- For all changes include one of [PATCH | MINOR | MAJOR] with the scope of the change being made.

## [Unreleased]

### Added

### Changed

### Removed

## [0.8.1] - 2026-12-10

### Added

### Changed
- [PATCH] Replaced `date-fns-tz` (no longer maintained) with `@date-fns/tz`. `dateToString(date, format, true)` now formats in UTC directly, which also fixes an hour shift it had around daylight saving changes
- [PATCH] Updated `@kibalabs/build` to 0.15.2, extended its base tsconfig and fixed the type errors from `noUncheckedIndexedAccess`

### Removed

## [0.8.0] - 2026-12-10

### Added
- [MAJOR] Added `@kibalabs/core/react` (all of `@kibalabs/core-react`) and `@kibalabs/core/web3` (all of `@kibalabs/web3-react`) with their libraries as optional peer dependencies
- [MINOR] Added `@kibalabs/core/node` with `copyFileSync` and `copyDirectorySync`
- [MINOR] Added streaming functions to Requester and ServiceClient

### Changed
- [PATCH] Updated `@kibalabs/build` to 0.14.2-next.27 and fixed the new floating-promise and import-cycle lint findings
- [PATCH] Updated `@kibalabs/build` to 0.15.1 and fixed its new lint findings (a redundant `| undefined` on optional parameters and an `await` on `URL.createObjectURL`)

- [MINOR] `@kibalabs/core/web3` loads reown and the base account sdk (most of an app's web3 code) only when they're needed: when restoring a session that uses them, when they're used to log in, or in the background once no account was restored. `web3Initialize` no longer creates the reown AppKit straight away and `useIsReownInitialized` means reown has been configured

### Removed
- [MAJOR] Removed `copyFileSync` and `copyDirectorySync` from the main entry (use `@kibalabs/core/node`)

## [0.7.1] - 2026-01-29

### Added
- [MINOR] Small fix to externalize node modules

### Changed

### Removed

## [0.7.0] - 2026-01-29

### Added
- [MINOR] Use module-rolldown from build-js to build with rolldown
- [MAJOR] Converted package into an es-module
- [MINOR] Added `additionalHeaders` to `ServiceClient`.`makeRequest`
- [MINOR] Added `exceptionType` and `fields` to `KibaException`

### Changed

### Removed

## [0.6.2] - 2024-08-29

### Changed
- [MINOR] Added `shouldRemoveTrailingDecimals` and `shouldAddCommas` to `longFormatEther`

## [0.6.1] - 2023-04-11

### Changed
- [MAJOR] Fix for lack of exported files in package

## [0.6.0] - 2023-04-11

### Added
- [MINOR] Added `updateQueryString` to `urlUtil`
- [MINOR] Added `arrayWithRange` to `listUtil`
- [MINOR] Added `getChunks` to `listUtil`
- [MINOR] Added `base64DecodeUnicode` to `stringUtil`
- [MINOR] Added `startOfDay` and `endOfDay` to `dateUtil`

### Changed
- [MAJOR] Updated `chainUtil` to use BigInt instead of BigNumber
- [MINOR] Updated `longFormatNumber` to have new parameters `fractionDigits`, `shouldRemoveTrailingDecimals` and `shouldAddCommas`

## [0.5.10] - 2022-10-11

### Added
- [MINOR] Added `createSearchParams` to `urlUtil`

### Changed
- [MINOR] Updated `Requester` to support multiple values for query params
- [MINOR] Updated `ServiceClient` to expose baseUrl

## [0.5.9] - 2022-06-22

### Added
- [MINOR] Added `makeFormPutRequest` to `requester`
- [MINOR] Added `getRequest`, `posttRequest`, `puttRequest`, `deleteRequest` to `requester`

## [0.5.8] - 2022-04-05

### Added
- [MINOR] Added `dateToRelativeString`, `dateToRelativeShortString` to `dateUtil`
- [MINOR] Added `etherToNumber`, `shortFormatEther`, `longFormatEther` to `chainUtil`
- [MINOR] Added `etherToNumber`, `shortFormatNumber`, `longFormatNumber` to `numberUtil`
- [MINOR] Added `truncateEnd` to `stringUtil`
- [MINOR] Added `resolveUrl` to `urlUtil`

### Changed
- [MINOR] Remove reference to `window` in `Requester` (#22)

## [0.5.7] - 2021-12-26

### Added
- [MINOR] Added `isSameDay`, `isToday`, `isYesterday` to `dateUtil`
- [MINOR] Added `numberWithCommas` to `numberUtil`

### Changed
- [MINOR] Updated `numberUtil.numberWithCommas` to not use regex lookbehind

## [0.5.6] - 2021-11-21

### Added
- [MINOR] Created `browserUtil`, `stringUtil` and `urlUtil`
- [MINOR] Added `copyFileSync`, `copyDirectorySync` to `fileUtil`

### Changed

- [MINOR] Fixed `browserUtil` for SSR

## [0.5.5] - 2021-07-23

### Changed
- [MINOR] Updated `Requester` to not set content-type header for formdata request

## [0.5.4] - 2021-07-06

### Changed
- [MINOR] Updated `Requester` to set `content-type` if not set

## [0.5.3] - 2021-01-07

### Changed
- [MINOR] Updated `serviceClient` typing

## [0.5.2] - 2020-12-31

## [0.5.1] - 2020-12-29

### Changed
- [PATCH] Updated type-check in `classNameUtil` and `dateUtil`

## [0.5.0] - 2020-11-25

### Added

Initial Commit - extracted from everypage
