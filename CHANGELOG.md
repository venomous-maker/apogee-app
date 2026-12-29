# Changelog

Every release of apogee-app, newest first. Each is a `vX.Y.Z` tag with a GitHub
release carrying its section; the `grav` line in `grav.toml` says which
compiler versions it builds with.

## Unreleased

## 0.5.2 (2026-12-29)

- Needs grav 1.25.0 or later, and the new releases of the packages it depends on.

## 0.5.1 (2026-12-29)

### Security

- Uses apogee-framework 0.9.1, so its apps get the sign-in fix below.

## 0.5.0 (2026-12-29)

Needs grav 1.24.0 or later.

- `main` takes the arguments and returns the exit code: `fn main(args: Array<string>) -> int`.
- `bootstrap/app.grav` lists its providers and seeders one after the other, with no casts:
  `.withSeeders(new DatabaseSeeder(), new UserSeeder(), new ProductSeeder())` (apogee-framework 0.9.0).

## 0.4.5 (2026-12-19)

- apogee-framework 0.8.0, with the fixes to the issues reported by @Steiner-254.
- The order mail escapes product names (`MailText.escape`): its Markdown is the app's
  own, what goes into it is not.
- Build it with grav 1.21.1 or later, not 1.21.0: built with that one, it crashes at start.

## 0.4.4 (2026-12-16)

- apogee-framework 0.7.3: Telescope no longer writes through the main thread's
  SQLite connection, which could crash `migrate` on a new database.

## 0.4.3 (2026-12-15)

- apogee-framework 0.7.2: rate limits count each route on its own.

## 0.4.2 (2026-12-15)

- Dependencies moved to their new releases: apogee-framework 0.7.1. A POST that timed out over a reused
  connection could be sent twice; it no longer can.

## 0.4.1 (2026-12-15)

- Dependencies moved to their new releases: apogee-framework 0.7.0.

## 0.4.0 (2026-12-15)

- Needs grav 1.18.1 or later; uses apogee-framework 0.6.0.
- `/api/notifications` reads the user's inbox with `user.notifications()`
  (notifications now come from apogee-notifications, through the framework).

## 0.3.5 (2026-12-09)

- Needs grav 1.15.0 or later: with 1.14, the standard library's `Pool` and
  `Locale` hid names of the packages' own.
- Dependencies moved to their new releases: apogee-framework 0.4.3.

## 0.3.4 (2026-11-28)

### Fixes

- A Redis connection shared by several threads (the cache, session and queue-dashboard stores, used by a multi-threaded server or queue worker) no longer mixes up replies or stalls: every command is one locked round trip (grav-redis 0.2.2). Uses the new releases of apogee-framework.

## 0.3.3 (2026-11-27)

### Fixes

- Database connections that the server dropped while idle (MySQL's `wait_timeout`, a restart, a proxy's idle limit) reconnect on their next use instead of failing with "server has gone away" (grav-db 0.2.1). Uses the new releases of apogee-framework.

## 0.3.2 (2026-11-25)

### Dependencies

- Uses apogee-framework 0.4.0 (from their GitHub tags).

## 0.3.1 (2026-11-21)

- On apogee-framework 0.3.1 (cheaper feature checks, Telescope and Pulse).
- Laid out by `grav fmt` and tidied as grav 1.11's lints suggest; no change in
  behaviour.

## 0.3.0 (2026-11-21)

- On apogee-framework 0.3.0, with its new modules.
- Products are searchable with Scout: `/api/search?q=`.
- Sign-in with GitHub, Google and the rest at `/auth/{provider}`.
- The dashboards (Telescope, Pulse, the queue's) for admins outside local
  development; `.env.example` lists the new settings.

## 0.2.2 (2026-11-21)

### Requirements

- Uses apogee-framework v0.2.2.

## 0.2.1 (2026-11-20)

### Requirements

- Uses the 0.2.1 release of apogee-framework.

## 0.2.0 (2026-11-20)

### Requirements

- Needs grav 1.9.0 or later, and uses the 0.2.0 releases of the packages it
  depends on.

## 0.1.1 (2026-11-19)

- Uses the newer releases of apogee-framework, apogee-queue, grav-cache, grav-orbit, grav-db, apogee-console, apogee-scheduler, apogee-mail (faster row loading and query building in grav-orbit and grav-db).

## 0.1.0 (2026-11-19)

The first tagged release. Needs grav 1.7.0 or newer.

A small shop built on [Apogee](https://github.com/venomous-maker/apogee-framework), the web framework for [Grav](https://github.com/venomous-maker/grav). It's an example that uses every module, from routes, form requests and policies to queued jobs, mail, the scheduler and the console. The test suite drives all of it through the app.
