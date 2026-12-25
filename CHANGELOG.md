# Changelog

All notable changes to this project are documented here.

## [1.0.9] - 2026-12-23

### Fixed

- Adapted the Host half to DeepSeek Harness 0.3.x (verified on `0.3.0-rc.4` and
  `0.3.0-rc.5`). The Connection service removed `requestRejection` in
  0.2.2-rc.2; calling the missing method threw inside `handleRequest`, and the
  plugin's own catch block turned that into an HTTP 400 for every delete
  request ("操作失败：HTTP 400").
- `/session-trash-api` is now registered with `auth: 'required'` and relies on
  the WebServer admission that replaced `requestRejection`.
- `engines.dsh` now declares support for `>=0.3.0-rc.4 <0.4.0`.

### Notes

- Local compatibility build based on upstream `yycf1/dsh-plugin-delete-session`
  v1.0.8. Deletion, recycle bin, undo, restore and purge semantics are unchanged.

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
