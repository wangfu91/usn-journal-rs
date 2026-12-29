# Changelog

## [0.5.1] - 2026-12-30

### Added

- Set `JournalIterOptions::builder().create_if_missing(false)` to read an
  existing journal without creating one. Iterator construction returns
  `UsnError::JournalNotActive` if the journal is inactive. Automatic creation
  remains enabled by default ([#21](https://github.com/wangfu91/usn-journal-rs/pull/21)).

## [0.5.0] - 2026-10-13

API refinements for Windows USN journals, FSCTL enumeration, and live paths.
The 0.4.1 correctness fixes and shared handle ownership are retained.

### Added

- Strong `Usn`, `Fid`, `FileAttributes`, `UsnReason`, and `UsnSourceInfo`
  types, including 128-bit file IDs for V3/ReFS records.
- `Filetime` at the crate root, with checked `SystemTime` conversions.
- Validated `JournalIterOptions` and `MftIterOptions` builders, typed
  `UsnRecordVersion`, and a common `prelude`.
- Read-only getters for every journal and MFT iterator option, plus
  `into_builder()` to update existing settings and validate them again.
  The journal timeout getter returns the effective rounded `Duration`.
- Public `journal::DEFAULT_BUFFER_BYTES` and `DEFAULT_BUFFER_BYTES_NONZERO`
  constants for the default 64 KiB output buffer.
- `UsnJournal::query_or_create()` for explicit create-on-demand queries.
- `PathResolver::try_resolve_path()` preserves OS lookup errors;
  `resolve_path()` remains an optional-result convenience method.
- `Mft::iter_with_buffer()` and `UsnJournal::try_iter_with_buffer()` accept
  reusable buffers during construction, without allocating a replacement first.
- `UsnError::is_permission_denied()` recognizes the permission variant and
  underlying I/O/Win32 permission failures while preserving OS error sources.
- Compact `Display` formatting, flag predicates, benchmarks, and regression tests.

### Changed

- The new journal `try_iter()` reads currently available records without waiting
  at the tail. Explicit options continue to default to `wait_for_more(false)`.
  The existing `iter()` retains its 0.4.1 waiting behavior.
- `query()` only queries and returns `UsnError::JournalNotActive` when absent.
  Iterator construction retains create-on-demand behavior.
- Journal and MFT options now have crate-only fields, exposed through
  `JournalIterOptions` and `MftIterOptions` plus compatibility aliases.
  Use builders for configuration and getters for inspection.
- Options builders return `UsnResult<Options>`: buffer lengths must fit the
  8-byte cursor and Win32 u32 length; MFT lower bounds must not exceed upper bounds.
- `timeout(Duration)` rounds positive fractional seconds up. Zero remains an
  indefinite kernel wait when waiting is enabled; this is not a deadline for next().
- `PathResolver::new()` remains uncached; `with_directory_cache(n)` configures
  caching for stable trees. `resolve_path()` accepts `&self`.
- Volume metadata is private and exposed through accessors; mount points use
  `Path` rather than lossy string metadata. Opening a mount point preserves
  its original Windows UTF-16 code units and avoids duplicate trailing separators.
- Entry timestamps, identifiers, and flag fields use domain types; the USN
  fields in `UsnJournalData` also use `Usn` instead of `i64`.
- Library parser errors now use structured variants instead of generic diagnostics.
  `UsnError` remains non-exhaustive; external matches still need a fallback arm.
- Journal, MFT, and path implementations live in module directories.
- Replace the `chrono` dependency with FILETIME-based conversion and formatting;
  update `lru` from 0.16 to 0.18.
- Require Rust 1.88 or later. Track `Cargo.lock` for CI and release validation.
- ReFS journal tests exercise real 128-bit IDs. The ReFS enumeration test checks
  native FSCTL support: it verifies extended IDs when available and preserved
  OS errors when the filesystem rejects the operation.

### Compatibility

- `journal::EnumOptions` and `mft::EnumOptions` remain as deprecated type aliases.
  These retain the names, not the old public fields or struct literal layouts.
- `USN_REASON_MASK_ALL` remains as a deprecated raw constant. Prefer
  `UsnReason::ALL`, or `UsnReason::ALL.bits()` at integer boundaries.
- `UsnError::OtherError(String)` remains importable and matchable for callers
  that construct generic errors. New library errors use structured variants.
- Journal `iter()` still waits at the tail. `Mft::iter()` still constructs
  directly, and detailed formatting and opt-in cache constructors remain available.

### Migration from 0.4.1

| 0.4.1 API | 0.5.0 API |
| --- | --- |
| `journal::EnumOptions { ... }` | `JournalIterOptions::builder()...build()?` |
| `mft::EnumOptions { ... }` | `MftIterOptions::builder()...build()?` |
| Direct option field reads / assignments | Getter methods / `options.into_builder()...build()?`; clone first to retain the original. |
| `buffer_size: usize` | `.buffer_bytes(NonZeroUsize::new(bytes).unwrap())`; `build()?` validates the supported size. |
| `timeout: u64` (seconds) | `.timeout(Duration::from_secs(seconds))`; `timeout()` returns `Duration`. |
| `journal.query(false)` | `journal.query()` |
| `journal.query(true)` | `journal.query_or_create()` |
| `volume.drive_letter` / `volume.mount_point` | `drive_letter() -> Option<char>` / `mount_point() -> Option<&Path>` |
| Integer USNs and file IDs | `Usn::new(i64)`, `Fid::new(u64)`, or `Fid::from_u128(u128)` |
| Raw integer flags | Typed flags; use `from_bits_retain()` and `bits()` at integer boundaries. |
| `PathResolvableEntry` methods returning `u64` IDs and `&OsString` names | Return `Fid` IDs and `&OsStr` names. |
| `UsnEntry::time: SystemTime` | `Filetime`; convert with `SystemTime::try_from(entry.time)?`. |

Entry timestamps now use `usn_journal_rs::Filetime` instead of `SystemTime`.
`to_system_time()` and `from_system_time()` return `Option`; `TryFrom`
conversions return `UsnResult`. Conversion from `SystemTime` discards sub-100ns
precision toward the Unix epoch. Unix seconds/milliseconds truncate toward zero.
Detailed formatting uses local time, falling back to raw FILETIME for unformattable
values. Directory caching remains opt-in and must be rebuilt after topology changes.

```rust
use std::time::SystemTime;
use usn_journal_rs::{journal::UsnEntry, UsnResult};

fn timestamp(entry: &UsnEntry) -> UsnResult<SystemTime> {
    SystemTime::try_from(entry.time)
}
```

MFT iteration remains infallible to construct after options have been validated:
`mft.iter_with_options(options)` still returns `MftIter`, whose items are
`UsnResult<MftEntry>`. Journal construction still returns `UsnResult<UsnJournalIter>`.

## [0.4.1] - 2026-05-27

### Fixed
- Enforce Clippy lints for better code quality and improve LRU cache initialization
- Overflow checks in USN record header parsing with tests for truncated regions
- Handle root self-entry in cached path resolution
- Use backup semantics for `OpenFileById`
- Remove unaligned runtime buffer casts
- Fix mutable output pointers in journal query
- Fix MFT enumeration start file ID
- Close privilege token handles and path lookup handles on all paths

### Changed
- Redesign volume ownership API with safe handle management
- Simplify shared handle ownership model
- Simplify safe USN record parsing
- Add function to handle volume-relative path resolution
- Update `windows` crate to version 0.62.2

## [0.4.0] - 2025-08-02

### Added
- Enable test runs in CI workflows
- `IntoIterator` implementation for `Mft` and `&Mft`

### Fixed
- Fix a GitHub publish workflow bug
- Improve MFT iterator error handling
- Improve USN journal iterator error handling
- Make `filetime_to_systemtime` return `Result` and handle errors properly

### Changed
- Update `lru` crate to version 0.16
- Refactor test imports and mock volume handle
- Clarify iterator error handling in docs and examples
- Remove redundant and trivial unit tests

## [0.3.0] - 2025-06-04

### Added
- Pretty formatting for MFT and USN entries

### Changed
- Major refactoring of path resolution APIs for clarity and correctness
- Fix directory file-ID path caching
- Update examples

## [0.2.2] - 2025-05-16

### Changed
- Minor refactoring for the path module

## [0.2.1] - 2025-05-15

### Added
- Thin wrapper around the `USN_JOURNAL_DATA_V0` structure

### Fixed
- Fix doc test failures

### Changed
- Refactoring and test improvements

## [0.2.0] - 2025-05-15

### Changed
- Major refactoring to improve code readability and public API ergonomics
- Remove `FILE_FLAGS_AND_ATTRIBUTES` type from public APIs
- Update docs

## [0.1.1] - 2025-05-09

### Added
- Metadata for docs.rs targets in `Cargo.toml`

### Changed
- Documentation improvements

## [0.1.0] - 2025-05-09

### Added
- Initial release
- USN change journal iterator API
- MFT (Master File Table) enumeration iterator API
- Path resolution for MFT entries with LRU caching
- USN reason bitfield to human-readable string conversion
- Support for Windows NTFS and ReFS volumes
- CI workflow

[0.5.1]: https://github.com/wangfu91/usn-journal-rs/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/wangfu91/usn-journal-rs/compare/v0.4.1...v0.5.0
[0.4.1]: https://github.com/wangfu91/usn-journal-rs/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/wangfu91/usn-journal-rs/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/wangfu91/usn-journal-rs/compare/v0.2.2...v0.3.0
[0.2.2]: https://github.com/wangfu91/usn-journal-rs/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/wangfu91/usn-journal-rs/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/wangfu91/usn-journal-rs/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/wangfu91/usn-journal-rs/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/wangfu91/usn-journal-rs/releases/tag/v0.1.0
