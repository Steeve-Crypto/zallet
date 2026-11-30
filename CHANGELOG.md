# Zallet Changelog

All notable changes to the **`zallet` user interface** are documented in this
file: the JSON-RPC methods, the command-line interface, the configuration file,
the wallet database and which releases can open it, and the published release
artifacts. It is written for the people who run Zallet and integrate against it,
and it covers that surface no matter which crate implements it.

Changes with a narrower audience are documented alongside the component they
affect:

- [`zallet-core/CHANGELOG.md`](zallet-core/CHANGELOG.md) — the Rust API shared by
  the backend binaries, for anyone implementing a chain backend against it.
- [`backends/zebra/CHANGELOG.md`](backends/zebra/CHANGELOG.md) — the
  `zallet-zebra` binary, for operators running the Zebra read-state backend.

The removed `zallet-zaino` binary's changelog, as of its last release, is at
[`v0.1.0-beta.3`](https://github.com/zcash/zallet/blob/v0.1.0-beta.3/backends/zaino/CHANGELOG.md).

All packages move in release lockstep and share one version number, so the
same release heading appears in each file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Prior to the 1.0.0 release, no Semantic Versioning is followed; all releases should
be considered breaking changes.

## [Unreleased]

### Added

- A `database.max_connections` configuration option overrides the wallet
  database connection pool size. When unset (the default), Zallet sizes the
  pool automatically from the CPU count, floored so that foreground JSON-RPC
  and CLI work is never starved by the connections the sync engine retains.
  Setting it at or below that number starves wallet operations, so it is
  intended mainly for regression testing, not production use.

### Changed

- The wallet database file is now created with a protected owner-only ACL on
  Windows, matching the owner-only mode `0600` it already used on Unix
  (previously it inherited the data directory's access control there). An
  existing database file is still tightened on Unix only.

### Fixed

- JSON-RPC methods accept JSON escape sequences in string parameters, including
  Unicode escapes in account names.

- `z_listtransactions` no longer fails with `Data DB is corrupted: Invalid memo
  data` for an account whose history contains an output with a memo that is
  not valid UTF-8 text (#794). Any sender can attach such a memo, and it made
  the whole history of both the receiving and the sending account unreadable,
  including after a restart. Such an output is now listed with its `memo` as
  the hex of the full 512-byte memo, as `z_viewtransaction` reports it.
  Arbitrary (`0xff`-type) memos are now rendered the same way; they were
  previously rendered as 511 bytes of hex without the leading type byte.
