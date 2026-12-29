[![Crates.io](https://img.shields.io/crates/v/usn-journal-rs.svg)](https://crates.io/crates/usn-journal-rs)
[![Docs.rs](https://docs.rs/usn-journal-rs/badge.svg)](https://docs.rs/usn-journal-rs)
[![CI](https://github.com/wangfu91/usn-journal-rs/actions/workflows/rust.yml/badge.svg)](https://github.com/wangfu91/usn-journal-rs/actions)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

# usn-journal-rs

Safe, ergonomic Rust APIs for the Windows NTFS/ReFS USN change journal and FSCTL MFT enumeration.

Raw NTFS `$MFT` reading now lives in the independent
[ntfs-mft](https://github.com/wangfu91/ntfs-mft) repository.

## Overview

**usn-journal-rs** reads the USN change journal and enumerates MFT entries via
Windows FSCTL APIs. It exposes Rust iterators and builder options over
`DeviceIoControl`, plus live path resolution. These operations require Windows
and Administrator privileges.

## Features

- Read and iterate `USN_RECORD_V2` / `USN_RECORD_V3` journal records with a configurable reason mask and start USN
- Enumerate MFT entries via `FSCTL_ENUM_USN_DATA`, decoding V2/V3 IDs where the filesystem supports this operation
- Resolve current file IDs to full paths with optional LRU directory caching
- Lightweight `Filetime(u64)` newtype with standard-library conversions
- Strong `Usn`, `Fid`, `UsnReason`, and `FileAttributes` types throughout (`Fid` supports both 64-bit NTFS and 128-bit ReFS file IDs)
- `usn_journal_rs::prelude` for the common high-level types and bitflags

## Quick start

Requires Windows and Rust 1.88 or later. The examples use the 0.5.1 API:

```toml
[dependencies]
usn-journal-rs = "0.5.1"
```

Iterate the USN change journal on drive `C:`:

```rust
use usn_journal_rs::errors::UsnError;
use usn_journal_rs::journal::{JournalIterOptions, UsnEntry, UsnJournal};
use usn_journal_rs::volume::Volume;
use usn_journal_rs::{Usn, UsnReason};
use std::num::NonZeroUsize;

fn main() -> Result<(), UsnError> {
    let volume = Volume::from_drive_letter('C')?;
    let journal = UsnJournal::new(&volume);

    let opts = JournalIterOptions::builder()
        .start_usn(Usn::ZERO)
        .reason_mask(UsnReason::ALL)
        .only_on_close(false)
        .buffer_bytes(NonZeroUsize::new(64 * 1024).unwrap())
        .build()?;

    for result in journal.try_iter_with_options(opts)? {
        let entry: UsnEntry = result?;
        println!("{}", entry); // compact one-line Display
    }
    Ok(())
}
```

By default, constructing an iterator creates the journal if it is inactive.
To read only an existing journal, add `.create_if_missing(false)` before
`.build()?` in the example above. If the journal is inactive,
`try_iter_with_options` returns `UsnError::JournalNotActive`.

### Watch for live changes

This example calls `query_or_create()` before constructing the iterator.
To avoid creating a journal at either step, use `journal.query()?` to get
the tail and set `.create_if_missing(false)` on the builder.

`Volume` exposes convenience accessors — `journal()`, `mft()`, and
`path_resolver()` — so you rarely need to import the reader types directly. To
follow the journal tail and resolve each change to a full path:

```rust
use usn_journal_rs::errors::UsnError;
use usn_journal_rs::journal::JournalIterOptions;
use usn_journal_rs::volume::Volume;

fn main() -> Result<(), UsnError> {
    let volume = Volume::from_drive_letter('C')?;
    let journal = volume.journal();
    let resolver = volume.path_resolver(); // resolve_path takes &self

    // Start at the current tail, then block waiting for new records.
    let tail = journal.query_or_create()?.next_usn;
    let opts = JournalIterOptions::builder()
        .start_usn(tail)
        .wait_for_more(true)
        .build()?;

    for result in journal.try_iter_with_options(opts)? {
        let entry = result?;
        // Named predicates make change classification read naturally:
        let kind = if entry.reason.is_file_create() {
            "created"
        } else if entry.reason.is_file_delete() {
            "deleted"
        } else if entry.reason.is_rename() {
            "renamed"
        } else {
            "modified"
        };
        match resolver.resolve_path(&entry) {
            Some(path) => println!("{kind}: {}", path.display()),
            None => println!("{kind}: {}", entry.file_name.to_string_lossy()),
        }
    }
    Ok(())
}
```

## Examples

| Example                   | Description                                                      | Run                                            |
| ------------------------- | ---------------------------------------------------------------- | ---------------------------------------------- |
| `read_journal`            | Iterate all USN journal records on a volume                      | `cargo run --example read_journal` |
| `enum_mft`                | Enumerate every MFT entry via FSCTL                              | `cargo run --example enum_mft` |
| `change_monitor`          | Watch for live filesystem changes via USN                        | `cargo run --example change_monitor` |
| `journal_pretty_print`    | Multi-line formatted output for USN entries                      | `cargo run --example journal_pretty_print` |

The examples require Windows and Administrator privileges. `read_journal`,
`enum_mft`, and `change_monitor` accept a drive letter such as `C` or `C:`
as the first argument (default `C`).

## Development

See [CONTRIBUTING.md](CONTRIBUTING.md) for validation, live-volume testing,
and the tag-only release procedure. CI and release checks use the committed
`Cargo.lock`; downstream applications still resolve their own dependencies.

Cloned volumes and iterators share handle ownership; an iterator can outlive
the volume value that created it.

## Benchmarks

```text
cargo bench --bench journal
cargo bench --bench path_resolver
```

## Privileges and filesystem support

Journal, FSCTL enumeration, and live path operations require Windows and an
Administrator process. Journal reads support NTFS/ReFS. FSCTL enumeration
supports NTFS; availability on ReFS depends on the Windows/filesystem implementation.
An unsupported ReFS enumeration yields `UsnError::WinApiError` with the original
OS error, such as `ERROR_INVALID_FUNCTION` or `ERROR_NOT_SUPPORTED`.

ReFS journal records and supported V3 enumeration records expose 128-bit file IDs via
`Fid::is_extended()`, `Fid::as_u128()`, and `Fid::as_bytes()`.

## API behavior

Journal `iter()?` retains the 0.4.1 behavior: read from USN zero and wait for
new records at the tail. Use `try_iter()?` to read available records and finish.
Explicit options default to `wait_for_more(false)`; set it to `true` for monitoring.
A positive fractional timeout rounds up to whole seconds; zero means an
indefinite kernel wait.
Options builders validate their inputs and return `Result` from `build()`.
MFT `iter()` constructs an iterator directly; each item is still a `Result`.

Use `error.is_permission_denied()` to recognize permission failures, including
underlying Win32 errors. Use `resolver.try_resolve_path(&entry)` when you need
the lookup error; `resolve_path(&entry)` returns `None` on failure.

`entry.pretty_format(resolved_path)` produces detailed output; `Display`
produces a compact summary. Custom `PathResolvableEntry` implementations remain
supported. `new_with_cache()` and `path_resolver_with_cache()` retain their
4096-entry default; enable caching only for stable trees.

## Migrating from 0.4.x

See the [0.4.1 to 0.5.0 migration guide](CHANGELOG.md#migration-from-041)
and [release history](CHANGELOG.md).
The old `EnumOptions` names and `USN_REASON_MASK_ALL` remain as deprecated aliases
or constants; `UsnError::OtherError(String)` remains available. Options fields
and struct literals still require migration to the validated builders.

## License

MIT License. See [LICENSE](LICENSE) for details.
