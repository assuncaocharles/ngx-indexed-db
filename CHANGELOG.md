# Changelog

All notable changes to `ngx-indexed-db` are listed here. From 23.2.0 on, entries are generated from
[Conventional Commits](https://www.conventionalcommits.org/) by
[release-please](https://github.com/googleapis/release-please), and each version also has a
[GitHub Release](https://github.com/assuncaocharles/ngx-indexed-db/releases).

## 23.2.0 (2026-12-06)

### Features

* `find()`: read a store or an index with a single cursor, narrowed by `query` or `prefix`, with an optional `filter` and `offset`/`limit` pagination ([#568](https://github.com/assuncaocharles/ngx-indexed-db/pull/568))

### Bug Fixes

* `find()` with `prefix` includes every key that starts with the prefix ([#572](https://github.com/assuncaocharles/ngx-indexed-db/pull/572))

## 23.1.1 (2026-11-26)

### Documentation

* The READMEs point to the [documentation site](https://assuncaocharles.github.io/ngx-indexed-db/) instead of a hand-written API section ([#567](https://github.com/assuncaocharles/ngx-indexed-db/pull/567))

## 23.1.0 (2026-11-26)

### Features

* `ready(databaseName?)`: a Promise that resolves once the database has been created or upgraded, for example in `provideAppInitializer()` ([#565](https://github.com/assuncaocharles/ngx-indexed-db/pull/565))
* Indexes declared in a store's `storeSchema` are created on existing stores when `version` increases ([#564](https://github.com/assuncaocharles/ngx-indexed-db/pull/564))

### Bug Fixes

* Write methods (`add`, `update`, `bulkAdd`, `bulkPut`, `deleteAllByIndex`) emit only after their transaction commits ([#562](https://github.com/assuncaocharles/ngx-indexed-db/pull/562))
* `bulkAdd` errors instead of hanging when an insert fails ([#562](https://github.com/assuncaocharles/ngx-indexed-db/pull/562))
* `bulkPut([])` completes instead of never emitting ([#562](https://github.com/assuncaocharles/ngx-indexed-db/pull/562))
* A browser database version newer than the config is adopted instead of failing every operation with `VersionError` ([#565](https://github.com/assuncaocharles/ngx-indexed-db/pull/565))

## 23.0.0 (2026-11-26)

### ⚠ BREAKING CHANGES

* Requires Angular 16 or newer, and declares `rxjs` (`^6.5.3 || ^7.4.0`) as a peer dependency ([#555](https://github.com/assuncaocharles/ngx-indexed-db/pull/555))

### Features

* Support Angular 22 ([#555](https://github.com/assuncaocharles/ngx-indexed-db/pull/555))
