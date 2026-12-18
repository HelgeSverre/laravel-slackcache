# Changelog

All notable changes to `laravel-slackcache` will be documented in this file.

## v0.11.1 - 2026-12-18

### Changed

- Dependency updates: `spatie/laravel-health` 1.40.4 to 1.42.0, `laravel/pint` 1.32.1 to 1.32.3, `laravel/pulse` 1.8.1 to 1.10.0, `nunomaduro/collision` 8.9.5 to 8.9.6, `larastan/larastan` 3.14.0 to 3.15.0.

## v0.11.0 - 2026-11-03

### Added

- `HelgeSverre\SlackCache\Health\SlackCacheCheck` for spatie/laravel-health: fails when the token or channels do not work, warns and fails on queued writes piling up, warns on slow responses. Thresholds are configurable.
- Laravel Pulse support: `SlackCacheRecorder` records Slack calls, rate limits, retries, errors and reloads; `<livewire:slackcache />` shows them.
- `SlackApiCalled` event for every Slack call, with its duration and error.
- `Keyspace::status()`: whether the replica is fresh, its generation, and how many keys have queued writes.
- Live test with a real queue worker in a separate process, over a database queue and a shared SQLite replica.
- Mutation testing (`composer mutate`, and a manually run `mutation` workflow), in four shards with minimum scores: keyspace 63%, store and Slack client 68%, commands, jobs and integrations 65%, codec and wiring 75%.
- Tests for exact retry counts per failure type, Redis hash tag edge cases, Slack timestamp ordering, token types and expiry at the exact deadline, found by mutation testing.

### Changed

- `composer.lock` is committed. PHPStan and Pint in CI install from it, so they run at the same versions as local.
- The Pint workflow runs the locked `vendor/bin/pint` instead of a third-party action.

## v0.10.0 - 2026-11-03

### Added

- `files` option: a value too large for a message is uploaded as a Slack file, not shared in any channel, and the message points to it (`@<file ID>:<sha256>`). Up to `max_bytes`, default 10 MB. Reloads download each file once and reuse it while the message is unchanged; a missing or tampered file is a miss. Replacing, forgetting, reaping and flushing a key delete its file. A failed post or upload deletes the file again.
- With `files` and `emoji` on, file-backed previews get `:paperclip:` and say how many bytes the file holds.
- `files:read` and `files:write` in the app manifest; `slackcache:doctor` checks them when `files` is on.
- `FakeSlack` emulates `files.getUploadURLExternal`, `files.completeUploadExternal`, `files.info`, `files.delete` and the upload and download URLs, with `fileOutage()` and `corruptFile()`.

### Changed

- `Codec::decode()` returns a fourth element: the file pointer, or null.
- With `history` on, a key whose old or new value is a file is reposted instead of edited.

## v0.9.0 - 2026-11-03

### Added

- `SlackCache::fake()`: swaps Slack for `FakeSlack` in your application's tests, rebuilding every slack store with a fresh in-process replica and a placeholder token.
- `FakeSlack` assertions: `assertStored($key, $value|callback)`, `assertNotStored()`, `assertStoredCount()`, `assertNothingStored()` and `stored()`. Keys are read without the cache prefix; values are unserialized, decrypted and inflated through the store.
- `slackcache:topic`: sets each channel's topic to its key count, keys expiring within the hour, and keys without a TTL. Unchanged topics are left alone; Slack's "set the channel topic" notice is deleted unless `--keep-notice`. `Keyspace::updateTopics()` takes a custom format.
- `FakeSlack` supports `conversations.info` and `conversations.setTopic`, and `topic()`.
- `slackcache:doctor` warns when neither `channels:manage` nor `channels:write.topic` is granted.
- Laravel Boost guidelines (`resources/boost/guidelines/core.blade.php`) and a `slackcache-development` skill.
- README: a failover recipe with `retries => 0` and a short timeout, and what failover does and does not do.

### Fixed

- Installing `FakeSlack` twice in one test left the first fake answering: Laravel keeps the first matching HTTP stub. The stub is now registered once per HTTP factory and answers with the latest fake.

## v0.8.0 - 2026-11-03

### Added

- `reactions` option and `slackcache:decorate`: reactions for hot (`:fire:`), expiring (`:hourglass:`) and expired (`:skull:`) keys, kept in sync with each key's state within a `--limit` call budget. Read counts live in the replica, per message, for a day. Only the driver's own reactions are touched.
- `reactions:write` in the app manifest; `slackcache:doctor` checks it when `reactions` is on.
- `FakeSlack` supports `reactions.add`, `reactions.remove` and `reactAs()`.

### Fixed

- `slackcache:doctor` reset its failure count between runs in the same process.

## v0.7.0 - 2026-11-03

### Added

- `emoji` option: each message's preview starts with Slack emoji for the kind of key: `:hourglass_flowing_sand:` (TTL), `:infinity:` (no TTL), `:lock:` (lock), `:label:` (tagged), `:closed_lock_with_key:` (encrypted), `:compression:` (compressed). No extra API calls; the message text is unchanged.

## v0.6.0 - 2026-11-03

### Added

- `sync => 'background'`: a stale replica keeps serving reads while a queued `ReloadKeyspace` job re-reads the channel. One job at a time; a cold replica still loads inline.
- `async => true` (write-behind): writes and deletes update the replica at once and reach Slack through queued `WriteToSlack` and `DeleteFromSlack` jobs. Sequence numbers make stale, repeated or out-of-order jobs skip themselves, and a flush drops writes queued before it.
- `queue_connection` and `queue` options for those jobs.
- Queued writes and deletes stay in the replica for up to a day while their jobs wait, and re-syncs carry them over, including keys Slack has not seen yet.
- Write order is decided by wall-clock sequence numbers, comparable across processes and servers. Re-syncs keep each key's sequence number, so a late retry of an older write stays stale.
- Jobs hold the key's lock only around replica bookkeeping, not during Slack calls, and reconcile writes or deletes that landed while they posted. A retried job does not post twice.
- `async` and `sync => 'background'` require a replica; `slackcache:doctor` warns when it cannot be shared with queue workers.
- A background re-sync that cannot be queued no longer fails the read.

### Changed

- Requires `illuminate/bus` and `illuminate/queue` (part of every Laravel app).
- The per-key replica lock is reentrant within a process.
- With `sync => 'background'`, replica entries live at least an hour, so a slow queue serves older data instead of misses.

## v0.5.0 - 2026-11-03

### Added

- `encrypt` option: values encrypted with Laravel's encrypter (`APP_KEY`). Previews and history replies show `(encrypted)`. Undecryptable values are cache misses.
- `compress` option: values gzip-compressed when that makes them smaller, so larger values fit in one message. Applied before encryption.
- `slackcache:doctor`: checks the token, scopes, channels, posting, history, replica, encryption and compression.
- Retries for Slack server errors and dropped connections, with exponential backoff (1, 2, 4 … seconds, at most 30), within the existing `retries` limit.
- Events: `SlackRateLimited`, `SlackRequestRetrying`, `KeyspaceReloaded`, `HistoryReplyFailed`.
- `FakeSlack::serverError()` and `FakeSlack::disconnect()`. FakeSlack now sends `x-oauth-scopes` headers like Slack does.

### Changed

- A failed history reply dispatches `HistoryReplyFailed` instead of calling `report()`.

## v0.4.1 - 2026-11-03

### Fixed

- `slackcache:keys` reads its pattern argument without a cast PHPStan rejects in CI.

## v0.4.0 - 2026-11-03

### Added

- `history` option: overwrites edit the key's message in place and post the previous value as a reply in its thread. Deleting a key deletes its thread first, so Slack leaves no placeholder.
- `slackcache:keys {pattern}`: list live keys matching a glob pattern, like Redis `KEYS`, read from the channel.
- `slackcache:reap` also reaps expired locks in `lock_channel`. `slackcache:load` and `slackcache:info` include the lock channel.
- `TextMismatchException`, thrown when Slack stores different text than was sent.
- `FakeSlack` supports `chat.update`, thread replies (`replies()`), `conversations.replies` and Slack's deleted-parent placeholders.
- Live smoke test for version history.

### Notes

- With `history` on, a key whose message is past half of `retention_days` is reposted on its next write, so rewritten keys outlive the free plan. Its thread starts over.

## v0.3.0 - 2026-11-03

### Added

- Cache tags: `Cache::store('slack')->tags([...])`. Tags appear in each message's preview. Flushing tags deletes the messages of keys stored under exactly those tags.
- `section($name)`, the Laravel 4.0 name for a single tag.
- `lock_channel` option: locks in a channel of their own. `flushLocks()` and `hasSeparateLockStore()` (Laravel 13's `CanFlushLocks`, polyfilled on Laravel 12), so `php artisan cache:clear --locks` works on Laravel 13.
- Live smoke test for tags and the lock channel.

## v0.2.0 - 2026-11-03

### Added

- `slack` session driver (`SESSION_DRIVER=slack`), using the cache store named in `session.store` (default `slack`).
- SlackCache section in `php artisan about`, read from config. Slack is not called.
- Documentation and tests for `Cache::flexible()`, `Cache::memo()`, rate limiting, `cache:clear`/`cache:forget` and the `failover` driver.

## v0.1.0 - 2026-11-03

- `slack` cache driver: one Slack message per key, read from a local replica, wire-compatible with the original Python SlackCache.
- Full cache contract, including `add`, `touch` and atomic locks.
- Free-plan retention as an eviction policy (`retention_days`), Redis Cluster hash-slot sharding (`shards`).
- `slackcache:load`, `slackcache:reap`, `slackcache:info` and `slackcache:manifest` commands.
- `FakeSlack` testing helper.
