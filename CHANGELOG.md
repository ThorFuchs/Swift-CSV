# Changelog

This project follows [Semantic Versioning](https://semver.org). From 1.0.0 on, only a
major release changes the public API.

## Unreleased

- Qualify Swift-JSON 2.0.1 next to 2.0.0 (`Tools/qualify-json.sh` and the CI matrix).
  No source or dependency range change.

## 1.0.0

First stable release. The public API, error codes and format semantics are those of 0.1.2.

- Require Swift-JSON 2.0.0..<3.0.0 and qualify 2.0.0. Swift-JSON 1.x is no longer
  admitted; the code builds against Swift-JSON 2.0 without source changes.
- The public API is stable: from now on only a major release changes it. Depend on the
  package with `from: "1.0.0"` instead of `.upToNextMinor(from:)`.
- Apple floors (macOS 15, iOS 18), Linux (x86_64, arm64) and WebAssembly
  (`wasm32-unknown-wasip1`) support are unchanged.

## 0.1.2

- Lower the Apple deployment floors from macOS 27 and iOS 27 to macOS 15 and iOS 18,
  matching Swift-JSON. The code uses no newer API; CI builds and tests at these floors.
- Admit Swift-JSON 1.9.0..<2.0.0; qualify 1.9.0, 1.10.0, 1.11.0 and 1.12.1, so the
  package resolves together with consumers on Swift-JSON 1.11 and 1.12.
- Linux (x86_64, arm64) and WebAssembly (`wasm32-unknown-wasip1`) support is unchanged.

## 0.1.1

- Admit Swift-JSON 1.9.0..<1.11.0; qualify 1.9.0 and 1.10.0.
- Preserve the public API, format semantics and deployment floors.

## 0.1.0

First public release.

- `CSVParser` parses RFC 4180 CSV into a `CSVTable` of UTF-8 string fields:
  - LF and CRLF records, an optional final line break and a skipped UTF-8 BOM;
  - quoted fields with delimiters, line breaks and `""` escapes;
  - comma, semicolon, tab or pipe delimiters;
  - a required header by default (non-empty, unique names, exact field counts), or
    header-less records;
  - each record's 1-based starting line.
- No type guessing, trimming, padding or repair: malformed input fails.
- `CSVLimits` bounds input bytes, records, fields per record and field bytes.
  Cancellation is supported.
- `CSVError` reports 15 stable codes with a 1-based line and column.
- `CSVJSON` (optional product, Swift-JSON 1.9.0) converts records to header-keyed
  `JSONObject`s of strings with an explicit `CSVEmptyCell` policy: `missing`, `null` or
  `emptyString`.
- All 12 csv-spectrum 2.0.0 cases are run: 11 match, 1 documented rejection.
- Tested on macOS, Linux x86_64 and arm64, and WebAssembly (WASI).
