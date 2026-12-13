# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [0.3.2] - 2026-12-13

### Security

- `mint` (`~> 1.12`) and `hpax` (`>= 1.1.1`) are now declared as direct
  requirements, so applications can no longer resolve versions with known
  advisories. Both arrive through `req` -> `finch`, and the firmware
  downloads made by this package go through them over HTTPS.
  - `mint` 1.12.0 fixes six advisories, including EEF-CVE-2026-144982
    (CRITICAL: a `partial_chain` handler could skip the TLS hostname
    check) and EEF-CVE-2026-140329 (HIGH), plus EEF-CVE-2026-134902,
    -144881, -143856 and -142018.
  - `hpax` 1.1.1 fixes EEF-CVE-2026-129527, -139970 and -144493.
- The development lockfile also pins `plug` 1.20.6 (test-only here, never
  shipped), which fixes EEF-CVE-2026-120287.

### Changed

- Dependency locks refreshed within existing requirements, including the
  dev/test tool `argus_beam` 0.28.0. No API or behaviour changes.

## [0.3.1] - 2026-11-03

### Security

- The development lockfile now pins `plug_crypto` 2.2.1, which fixes
  EEF-CVE-2026-105963. `plug_crypto` is only a test-time dependency here
  (through `plug`), so this package never ships it; applications that
  use it should run `mix deps.update plug_crypto` themselves.

### Changed

- Dependency locks refreshed within existing requirements: `req` 0.7.5,
  `nimble_options` 1.2.0, `phoenix_pubsub` 2.4.1 (optional), plus the
  dev/test tools `sobelow` 0.18.1 and `argus_beam` 0.25.0. No API or
  behaviour changes.
- The getting-started guide now shows the current `~> 0.3` requirement.

### Internal

- CI: the Argus job no longer installs Souffle.

## [0.3.0] - 2026-10-05

### Changed

- **Requires Elixir 1.19.** The minimum Elixir version moves from 1.18
  to 1.19, hence the minor bump. There are no API or behaviour changes.

### Security

- The development lockfile now pins `mint` 1.11.0, which fixes the
  security advisories against earlier releases. `mint` arrives through
  `req`/`finch`, so it is not constrained by this package; applications
  should run `mix deps.update mint` to pick up the fix themselves.

### Internal

- Credo `--strict` refactors in `Fwup`, `GithubClient`, `Signature` and
  `Updater` (extracted helpers, implicit `try`); no behaviour change.
- CI now runs credo, dialyzer, sobelow, `mix hex.audit` and Argus
  alongside the test suite.

## [0.2.0] - 2026-08-15

### Changed

- **Installing the version already running is now refused.** The version
  gate gated only `:lt`, so an `:eq` comparison fell through and
  re-downloaded, re-flashed and rebooted into the same firmware. That
  achieves nothing while costing a download, a flash-cycle of wear and a
  reboot — and it is a replay vector, because the busy guard rejects only
  *concurrent* installs and never repeats, so any caller able to reach
  `install_latest/1` could loop a device indefinitely. `:eq` now fails as
  `{:reinstall_refused, tag}`.

  Set the new `:allow_reinstall` opt (default `false`) to keep the old
  behaviour, or for a deliberate re-flash such as recovering a corrupted
  partition. It is a mutable opt, so `update_config/2` can flip it at
  runtime like `:allow_downgrade`. `:gt`, `:missing` and `:incomparable`
  are unaffected.

  This is a behaviour change for anyone relying on same-version
  reinstall, hence the minor bump.

## [0.1.1] - 2026-07-16

### Fixed

- Isolate the `fwup` port in a monitored worker process so an fwup
  process that dies mid-stream (broken pipe / `:epipe`) surfaces as
  `{:error, {:fwup_port_exit, reason}}` instead of propagating an exit
  signal that crashes the caller. Adds host-safe unit coverage for the
  port-streaming path via a fake fwup executable.
- `Updater.state/1` and `update_config/2` no longer crash a caller that
  polls during a long check/install (the loop blocks by design): they
  return a busy snapshot / `{:error, :busy}` on call timeout.
- Bound the manifest (4 MiB) and signature (64 KiB) downloads so an
  oversized pre-verification asset can't exhaust device memory.

### Changed

- `Signature.verify_manifest/3` returns `:invalid_public_key_size`
  (distinct from `:missing_public_key`) for a wrong-length key.
- Drop the unused `nerves_runtime` dependency — KV/reboot/target are all
  opts-injected — which also removes the `libmnl` build requirement in CI.
- Bump `aws-actions/configure-aws-credentials` and `actions/cache` to v6.

## [0.1.0] - 2026-07-16

### Added

- Signed release-manifest verification: Ed25519 signature over a
  `sha512` digest of the manifest, per-target asset/`sha256`/size
  pinning, and a monotonic rollback counter persisted via host-supplied
  `:kv_get`/`:kv_put`. See `NervesGithubUpdater.Manifest` and
  `NervesGithubUpdater.Signature`, and `guides/manifest-format.md` for
  the wire contract.
- Legacy unverified install path (`verification_required: false`) for
  bootstrapping fleets before a signing key is provisioned, gated by an
  audit-trail `Logger.warning` on every unverified install.
- `:channel` support (`:stable` / `:prerelease`) and a downgrade gate
  (`:allow_downgrade`, default `false`) comparing release tags against
  the running firmware version.
- Streamed, incrementally-hashed asset downloads
  (`NervesGithubUpdater.GithubClient`) with atomic `.part` → rename,
  a hard size ceiling against runaway/malicious responses, and
  `If-None-Match`/ETag support to avoid burning GitHub API rate limit.
- `NervesGithubUpdater.Fwup`: a length-framed `fwup --apply --framing`
  wrapper over an Erlang Port, with progress callbacks and a documented
  caller-must-serialize contract.
- `NervesGithubUpdater.Updater` GenServer state machine
  (`:idle`/`:checking`/`:verifying`/`:downloading`/`:flashing`/`:error`)
  with PubSub progress broadcasts and runtime `update_config/2` for
  mutable opts.
- `NervesGithubUpdater.VersionCompare` for semver-aware
  "update available" / "up to date" comparisons independent of the
  install flow.
- `NervesGithubUpdater.Supervisor` as the library's single public
  entry point for host supervision trees.
