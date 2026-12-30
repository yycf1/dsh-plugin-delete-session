# Changelog

All notable changes to this project are documented here.

## [1.0.9] - 2026-12-30

### Fixed

- Restored compatibility with DSH 0.4.x (verified on 0.4.0-rc.2), where the
  Host `connection` service removed `requestRejection(req)` in favour of
  `connection.admit(request)` and the webserver now admits every named route
  itself before handlers run. The old fence call threw on every request and
  the plugin answered HTTP 400 ("操作失败：HTTP 400") for delete, list, and
  the silent startup `info` probe.
- The trust fence is now version-tolerant: it calls `requestRejection` where
  it exists (older DSH), `admit` where that exists (0.4.x, after declaring the
  `connection:authentication` sub-service in the route scope, as its Cordis
  accessors require), and otherwise leaves admission to the webserver layer
  with a one-time warning. A fence that throws is treated as a rejection
  (fail-closed). Rejection responses now also carry `Cache-Control: no-store`.
- Widened `engines.dsh` from `>=0.2.1-rc.2 <0.3.0` to `>=0.2.1-rc.2`; the old
  range made DSH 0.3+/0.4 refuse to load the plugin at all.

### Verified

- On DSH 0.4.0-rc.2 with a signed browser credential: `info` and `list`
  return 200, an unauthenticated request is refused 401, a forged cross-site
  `Origin` is refused 403, and `delete` with an unknown id reaches the
  business dispatch (200 + `not-found`).

## [1.0.8] - 2026-10-18

### Fixed

- Deleting a session restored into the **Ungrouped** bucket no longer leaves a
  ghost row in the sidebar. After the log is moved to the recycle bin, the plugin
  unregisters the exact live Session and idle Agent from the Host registries;
  `session/disposed` removes the row from the API/sidebar and releases the JSONL
  writer.
- Purging a deleted session, purging expired entries, and restoring an expired
  entry now clean up the same stale live/archive state when no durable log
  remains.
- A successful delete no longer depends on restarting DSH to make an ungrouped
  row disappear.

### Verified

- `node test/host.test.mjs` covers the reported flow: delete, restore, delete
  again while the restored session is live, plus archive/detach/flush rollback.
- `node test/trash.test.mjs` covers copy/restore/conflict/expiry/path and
  metadata validation.

## [1.0.0] - 2026-10-18

- Initial public release: delete confirmation, immediate removal, 7-day recycle
  bin, undo, restore, permanent delete, and running-turn refusal.
