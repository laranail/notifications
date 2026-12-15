# Changelog

All notable changes to `laranail/notifications` are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.1] - 2026-12-15

### Changed -- `laravel/framework` floor raised to 13.46

- `laravel/framework` now requires `^13.46`. Releases from 13.0.0 to 13.45.x are named by security
  advisories published on 2026-11-17, 2026-11-24, 2026-12-02 and 2026-12-09, and Composer's security
  blocking refuses them, so no installation could resolve to them anyway; the constraint now says so.

### Fixed

- The README sent vulnerability reports to `opensource@simtabi.com`, the community inbox. It now names
  `security@simtabi.com`, the dedicated disclosure address.
- **The Code Quality job could not run Rector at all.** `rector.php` skipped
  `AddOverrideAttributeToOverriddenMethodsRector`, a rule Rector 2.9 deleted, and Rector validates
  every `skip()` entry and exits 1 on one naming no existing class -- before inspecting a file, which
  is why the failure named no rule. Removing the entry unskips nothing: the rule no longer ships.
  Verified against the 2.9.2 CI resolves, in both directions.

- **`ConsoleChannel` sent error-level lines to stdout when handed a command's output.**
  `Illuminate\Console\Command::run()` wraps the terminal output in an `OutputStyle`, which is not a
  `ConsoleOutputInterface`, so the `instanceof` check never found the error stream. The channel now
  unwraps the style first, a local copy of `laranail/console`'s `ErrorOutput::unwrap()` since this
  module carries no `laranail/*` dependency. Nothing in the package passes it an `OutputStyle`
  today; an application that injected `$this->output` from a command did. `require` now names
  `illuminate/console` for `OutputStyle`; `laravel/framework` already replaces it, so an
  application installs nothing new.

### Changed

- The local credential guard is ported to package-tools' 0.1.10 rules, which it had fallen behind:
  it now also fails on a compound `TestCredentials` purpose, a strong-looking `new Password()`
  literal and a dotted credential key, and leaves alone the false positives 0.1.10 excludes (route
  names, casts, single validation rules, metadata keys). It declares itself (`@credential-guard-copy
  reason=php-floor-below-package-tools mirrors=0.1.10`), so package-tools' scheduled
  `verify-credential-guard-copies.py` can catch the next drift.
- **Test credentials are generated at run time.** The one literal API key in the tests is now
  generated with `random_bytes()`, since secret scanning reported such literals as leaks, and a
  guard test fails on any literal left behind. The guard is a minimal local copy of
  `laranail/package-tools`' check: package-tools requires PHP `^8.4.1`, and this package still
  supports 8.3, so it is not added as a dependency.
- `require` declares what `src/` uses directly: `illuminate/filesystem` and `illuminate/log`
  (the `File` and `Log` facades in `FileChannel` and `LogChannel`), and `laravel/framework`, for
  `Illuminate\Foundation\Bus\Dispatchable` and the `config_path()`/`now()` helpers, none of which
  has a split package. `laravel/framework` replaces every `illuminate/*` split, so an application installs nothing
  new. `tests/Unit/DeclaredRequirementsTest.php` now fails when `src/` uses an Illuminate component,
  facade or global helper that `require` does not name.

## [0.1.0] - 2026-08-15

### Changed

- **The config key is `laranail.notifications`,** published to `config/laranail/notifications.php`;
  `config('notifications.channels')` is now `config('laranail.notifications.channels')`. Laravel's
  config repository is a flat map and `notifications` is a name an application would very plausibly
  use for its own file.

- **The publish tag follows the org shape:** `laranail-notifications` → `laranail::notifications-config`.

The `notifications` database table and queue name are unchanged — they are not config keys and share
the word by coincidence.

Initial public release.

### Added

- Multi-channel notification service extracted from `laranail/laranail` v2.
- 13 channels: log, email, database, cache, slack, discord, push, sms, webhook, file, console, apple-business-messages, plus an extensible `AbstractNotificationChannel` base.
- `NotificationService` with a channel registry, broadcast, queueable dispatch, and a fluent API.
- `NotificationResult` value object with success / partial-success introspection.
- Auto-discovered `NotificationsServiceProvider` and a publishable `config/notifications.php`.

[Unreleased]: https://github.com/laranail/notifications/compare/v0.1.1...HEAD
[0.1.1]: https://github.com/laranail/notifications/compare/v0.1.0...v0.1.1
