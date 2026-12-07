# Breaking changes: 5 -> main

Compared: `5` (2dff0f1) -> `main` (0faa050), generated 2026-12-07.

## Summary

The module now requires Silverstripe framework 6 only, and its two build tasks were rewritten to the new Silverstripe 6 task API (CLI command names, `execute()` instead of `run()`).

## Breaking changes

### PHP

- `DeleteAllTablesTask` and `DeleteAllVersionedData`: `run($request)` was removed and replaced by `protected function execute(InputInterface $input, PolyOutput $output): int`. Code calling or overriding `run()` will break; call the task through the CLI instead (or override `execute()`).
- Both tasks: `$title` is now `protected string $title`, and `$description` is now `protected static string $description`. Subclasses that declare these as untyped or non-static properties will cause fatal errors; update their declarations.
- Both tasks: new static `$commandName` (`delete-all-tables` and `delete-all-versioned-data`). The tasks are now run as `sake tasks:delete-all-tables` / `sake tasks:delete-all-versioned-data` rather than via `dev/tasks/<ClassName>`. Update scripts, cron jobs and docs that use the old invocation (unconfirmed exact sake syntax).
- Both tasks: output now goes through `PolyOutput`, not `FlushNowImplementor::do_flush()` or `echo`. When not on the CLI, the tasks now return a failure exit code.
- Private helpers `deleteTable()` and `truncateTable()` changed signature. They are private, so only subclasses that copied them are affected.
- The `sunnysideup/flush` `FlushNowImplementor` is no longer used by this module.

### Composer

- `silverstripe/framework` constraint changed from `^4.0 || ^5.0` to `^6.0`. Silverstripe 4 and 5 sites can no longer install this branch. Upgrade the site to Silverstripe 6 first.
