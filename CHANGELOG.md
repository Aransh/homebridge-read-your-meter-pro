# Changelog

All notable changes to this project are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Each released version has a matching `vX.Y.Z` git tag; the release workflow uses
the section below the matching heading as the GitHub release notes, so keep the
headings in the `## [x.y.z] - YYYY-MM-DD` form.

## [Unreleased]

## [1.0.5] - 2026-12-28

Development and test changes only. Nothing here alters the published plugin, so
these notes can ride along with whatever the next release turns out to be rather
than warranting one of their own.

### Fixed

- `package-lock.json` said `1.0.2` while `package.json` said `1.0.3`. The `1.0.3`
  bump edited `package.json` by hand instead of going through `npm version`, so
  the lock never caught up, and nothing complained: `npm ci` validates the
  dependency graph but not the root `version` field, and the lockfile is not part
  of the published tarball. Regenerated, so both now agree.

### Changed

- Dropped the `@homebridge/hap-nodejs` devDependency. The smoke test never wanted
  its own HAP — it wants the one Homebridge is running — and having both meant
  npm could resolve two copies at once. Homebridge pins HAP exactly, so a
  Renovate bump to the direct dependency left Homebridge on a nested older copy
  while the test loaded the newer one, built services from it, and handed them to
  a `PlatformAccessory` backed by the other. Nothing failed, but the seam is one
  where `instanceof` is false in both directions, and the test banner reported a
  version that was not really under test. HAP is now resolved from Homebridge's
  own location, so it is the same copy by construction on both the `homebridge@1`
  and `homebridge@2` CI legs.
- Dependency updates (dev): @types/node 26.6.5 → 26.6.12, eslint 10.13.0 → 10.17.0, homebridge 2.4.0 → 2.6.0, rimraf 6.1.3 → 6.1.6, typescript-eslint 8.72.1 → 8.79.0

## [1.0.4] - 2026-10-28

### Updated

- Updated dependencies

## [1.0.3] - 2026-08-22

### Added

- [GitHub Sponsors](https://github.com/sponsors/Aransh) link added alongside the
  existing PayPal donation link in `package.json`, README, and FUNDING.yml. Both
  options now appear in the Homebridge UI donate button and the repository
  sponsor interface.

## [1.0.2] - 2026-08-22

### Added

- A `funding` field in `package.json` pointing at PayPal, which puts a *Donate*
  button on the plugin's tile in the Homebridge UI. Only takes effect once
  published to NPM.

### Documentation

- Added the *Verified by Homebridge* badge and a Support section to the README.
  The plugin was verified on 2026-08-22
  ([homebridge/plugins#1176](https://github.com/homebridge/plugins/issues/1176)).

## [1.0.1] - 2026-08-22

### Fixed

- `config.schema.json` is valid JSON Schema again. Four properties carried
  `"required": true`, which is not a thing in JSON Schema — `required` is an
  array of property names on the enclosing object. The Homebridge UI happens to
  honour the boolean form, so the form behaves the same either way, but the
  plugin-verification checks rejected the schema. `name`, `email`, `password`
  and `weeklyWindow` are now listed in a `required` array on the schema object.

## [1.0.0] - 2026-08-21

First stable release. Everything in the `1.0.0-beta.*` series below is included;
this section covers only what changed since `1.0.0-beta.6`.

### Fixed

- A `401` from a data endpoint no longer stops the plugin for good. It shared an
  error type with a rejected email/password, so a single stray `401` that
  survived a fresh login was reported as "check your email and password" and
  killed the poll loop until Homebridge was restarted. Rejected credentials still
  stop polling — retrying those on a timer only risks an account lockout — but
  anything else now faults the sensors and keeps polling, so it recovers on its
  own.
- The timer-driven poll no longer risks an unhandled rejection. Request failures
  were already caught, but the recovery work in the handler could in principle
  throw on its own with nothing attached to catch it.

### Changed

- CI now also runs the full smoke suite against `homebridge@1`. `engines`
  advertises `^1.8.0 || ^2.0.0` but only 2.x was ever exercised, so the 1.x half
  was an unverified claim — Homebridge 1.11 still supports Node 22 and 24, so it
  is a configuration this plugin can genuinely land in. It passes.

### Documentation

- README caught up with the 90-minute default poll interval, which still said 60
  in the options table and the example config.
- Added GitHub issue templates that collect the Homebridge, Node and plugin
  versions up front.

## [1.0.0-beta.6] - 2026-08-21

### Changed

- Default poll interval increased from 60 to 90 minutes to avoid API rate
  limiting. The portal can return `HTTP 429` under sustained polling, and the
  90-minute default provides better headroom while the meter itself only updates
  hourly anyway. Existing configurations are unaffected; only new installs or
  configs that rely on the default will see the change.

## [1.0.0-beta.5] - 2026-08-20

### Added

- `weeklyWindow: rolling` makes the weekly sensor and its alert cover the **last
  7 days** — always the seven days ending today — instead of the calendar week.
  It never resets, so it reads roughly steady from day to day and a threshold on
  it means the same thing whenever it trips, where a calendar-week threshold can
  only trip late in the week. It is correspondingly not "this week": a heavy day
  keeps counting until it ages out a week later. Still summed from the daily
  window already fetched, so it adds no requests.

### Changed

- **`weekStart` is now `weeklyWindow`.** The setting took `sunday` or `monday`,
  and `rolling` is not a day, so "week starts on" no longer described it. A
  `weekStart` left in `config.json` is ignored and the weekly figure falls back
  to the Sunday calendar week — rename the key to keep a `monday` week.
- The setting is required in the settings form, so the dropdown no longer offers
  the Homebridge UI's blank "None" entry. It never meant anything: leaving it
  selected wrote no value and the weekly figure fell back to the Sunday week.
  Anything unrecognised in `config.json` still falls back the same way.
- The weekly documentation now covers both windows and when to prefer each,
  rather than only the calendar week.

## [1.0.0-beta.4] - 2026-08-20

### Added

- Weekly sensors, both off by default: `Water Usage This Week` (a light sensor,
  `exposeWeekly`) and `Water Weekly Alert` (a leak sensor, `weeklyThreshold`).
  The figure is the **current calendar week to date**, not a rolling seven days,
  and it resets on the `weekStart` day — `sunday` by default, `monday` optional.
  It is summed from the daily window the plugin already fetches, so it adds no
  requests. The publication lag applies: the total covers only the days the
  portal has published, and the debug log reports how many that is
  (`week=911L (3 of 5 days from 2026-08-16)`). A week with nothing published yet
  holds the previous week's total rather than showing zero, so at a week boundary
  both the sensor and its alert can lag by a day or two.
- `nameWeekly` and `nameWeeklyAlert` join the other name overrides.

### Fixed

- `Water Usage Daily` could sit at `0.0001 lux` indefinitely. The daily lookup
  only ever asked the portal about today, but the portal publishes a day's figure
  a day or more after that day starts — measured on a real account, both today
  and yesterday came back `cons: null` and the newest published figure was two
  days old — so no value was ever reported and the sensor never left HomeKit's
  floor. The lookup now asks for a seven-day window and uses the most recent
  published day, preferring today's figure when it exists. The day a figure
  belongs to is logged at debug level (`daily=140L (for 2026-08-18)`) so a
  lagging portal is distinguishable from a stuck reading.
- A `null` consumption figure reaching the numeric conversion would have become
  `0` rather than "no reading", because `Number(null)` is `0`. The daily path
  guarded against this before converting; the monthly and forecast paths did not,
  so a null there was reported as zero consumption — and would have cleared a
  tripped monthly alert.
- The daily lookup no longer picks a row by position. It selects by `consDate`,
  which the range query makes load-bearing: the portal happens to return days in
  ascending order, but nothing documents that.

- A rate-limited cold start no longer retries every minute. Before the first
  successful poll the retry delay was a flat 60 seconds, including when the
  failure was `HTTP 429` — and since the portal limits logins per account, each
  of those retries re-attempted a login and held open the limit it was waiting
  on. A poll throttled past its retry budget now backs off 15 minutes, and says
  so in the log.
- `npm run probe` no longer registers a new device on every run. It generated a
  fresh `deviceId` per invocation, so each run was a new device registration plus
  a new login; a handful of runs could exhaust the account's login limit and lock
  out the plugin as well. It now caches a device id and session token in
  `.probe-state.json` (mode 0600, gitignored), reuses the token until it expires,
  and can borrow the running plugin's session instead via `RYM_STATE_FILE`.
- The probe reports an `HTTP 429` as a rate limit, with the `Retry-After` the
  portal sent and what to do about it, instead of `code=429` and an opaque
  message. It also spaces its requests like the plugin does.

### Changed

- `npm run probe` also dumps the daily endpoint over a seven-day window and
  prints which days came back published, which is what identifies a publication
  lag on a given account.
- Docs and the settings form no longer describe the daily sensor as today's
  consumption. It is the latest day the portal has published, which is not always
  today, and the daily alert is correspondingly a verdict on a completed day
  rather than a live figure.
- The daily sensor's default name is `Water Usage Daily`, since `Water Usage
  Today` promised something the portal does not reliably deliver. A sensor that
  already exists keeps whatever name it is currently showing; rename it in the
  Home app if you want the new one.

## [1.0.0-beta.3] - 2026-08-20

### Added

- Rate-limit handling. An `HTTP 429` from the portal is now retried inside the
  same poll — three retries backing off roughly 2s, 8s and 30s with jitter,
  honouring a `Retry-After` header when the portal sends one (and giving up
  rather than stalling when it asks for more than a minute). Previously a single
  429 cost a whole poll interval of stale readings. Retries are logged at debug
  level.

### Changed

- A poll now issues its requests one at a time, spaced apart, instead of firing
  the daily, monthly and forecast requests in parallel. The burst was the likely
  trigger for the 429s in the first place, and a poll has an hour to finish.
- A single failed poll no longer faults the sensors. The last known readings are
  held and the failure is logged with a count; `StatusFault` is raised once three
  consecutive polls have failed. A failed *first* poll after a restart still
  faults immediately, since there is nothing to hold.
- Shutdown now cancels an in-flight request or a pending retry backoff instead of
  letting it run to completion.

## [1.0.0-beta.2] - 2026-08-19

### Added

- Every sensor can now be switched off individually. `Today's consumption` and
  `This month's consumption` join the forecast and total sensors as toggles
  (`exposeDaily`, `exposeMonthly`), and a sensor switched off is removed from
  HomeKit on the next restart.
- Sensor names can be changed. A rename in the Home app is remembered across
  restarts, and the six `name*` settings (`nameDaily`, `nameMonthly`,
  `nameForecast`, `nameTotal`, `nameDailyAlert`, `nameMonthlyAlert`) pin a name
  from config.json, overriding both the default and a Home app rename. Names
  that HomeKit would reject are ignored with a warning.
- A warning at startup when every sensor is switched off, since the accessory
  would otherwise appear in HomeKit with nothing on it.
- Manual `release` workflow: validates the requested tag against
  `package.json`, re-runs the full build matrix, publishes to npm with
  provenance via trusted publishing (no npm token), and creates the tag and
  GitHub release. Supports prereleases, npm dist-tag overrides and dry runs.

### Changed

- Default sensor names are clearer and consistent: `Water Usage Today`,
  `Water Usage This Month`, `Water Monthly Forecast`, `Water Meter Total`,
  `Water Daily Alert`, `Water Monthly Alert`. Existing installs keep the name
  currently shown in the Home app rather than being reset.
- The settings form groups sensors and names into their own sections, and the
  threshold descriptions now suggest concrete starting values (roughly 400 L per
  person per day; 3500 L per person per month, the subsidised Israeli household
  allocation).
- `build` runs on `develop` as well as `main`, and is callable from other
  workflows so a release can be gated on exactly those checks.
- Non-ASCII characters (`m³`, em dashes) in the settings form are written
  literally instead of escaped.
- README documents the sensor table, the per-sensor toggles and the naming
  rules.

### Fixed

- The physical meter serial number is reported again. It was only applied when
  the daily reading was present, because the update was nested inside the
  daily-reading branch.

## [1.0.0-beta.1] - 2026-08-19

First public prerelease.

### Added

- Homebridge dynamic platform plugin exposing water consumption from the
  Israeli Read Your Meter Pro portal (ARAD meters) in HomeKit.
- Consumption as light sensors — today, this month, the portal's month-end
  forecast, and the cumulative meter reading (opt-in, always m³) — because HAP
  has no volume or metering service. Values can be reported in litres or m³.
- Daily and monthly threshold alerts as leak sensors, so HomeKit notifications
  and automations work; a threshold of `0` removes the sensor.
- Polling with a configurable interval, floored at 15 minutes, and a
  `StatusFault` / `StatusActive` signal when the portal cannot be reached.
- Login and reading state persisted in a single dot-prefixed file at the
  Homebridge storage root, so a restart does not force a fresh login.
- A cold-start failure is logged and retried rather than leaving the platform
  silently dead.
- Homebridge UI settings form (`config.schema.json`) covering credentials,
  unit, poll interval, thresholds and the optional sensors.
- `npm run probe`: a standalone, dependency-free script that dumps the raw shape
  of every API endpoint the plugin uses, with sensitive fields redacted on
  stdout, for verifying field names against a real account.
- No runtime dependencies, which keeps installation on a Raspberry Pi to a
  single request.
- CI on Node.js 22 and 24 running lint, build and smoke tests, plus a packing
  check that fails if the published tarball loses `dist/` or
  `config.schema.json`.

[Unreleased]: https://github.com/Aransh/homebridge-read-your-meter-pro/compare/v1.0.5...HEAD
[1.0.5]: https://github.com/Aransh/homebridge-read-your-meter-pro/compare/v1.0.4...v1.0.5
[1.0.3]: https://github.com/Aransh/homebridge-read-your-meter-pro/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/Aransh/homebridge-read-your-meter-pro/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/Aransh/homebridge-read-your-meter-pro/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/Aransh/homebridge-read-your-meter-pro/compare/v1.0.0-beta.6...v1.0.0
[1.0.0-beta.6]: https://github.com/Aransh/homebridge-read-your-meter-pro/compare/v1.0.0-beta.5...v1.0.0-beta.6
[1.0.0-beta.5]: https://github.com/Aransh/homebridge-read-your-meter-pro/compare/v1.0.0-beta.4...v1.0.0-beta.5
[1.0.0-beta.4]: https://github.com/Aransh/homebridge-read-your-meter-pro/compare/v1.0.0-beta.3...v1.0.0-beta.4
[1.0.0-beta.3]: https://github.com/Aransh/homebridge-read-your-meter-pro/compare/v1.0.0-beta.2...v1.0.0-beta.3
[1.0.0-beta.2]: https://github.com/Aransh/homebridge-read-your-meter-pro/compare/v1.0.0-beta.1...v1.0.0-beta.2
[1.0.0-beta.1]: https://github.com/Aransh/homebridge-read-your-meter-pro/releases/tag/v1.0.0-beta.1
