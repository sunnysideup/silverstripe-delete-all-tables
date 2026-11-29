# tl;dr

There are two tasks here:

- delete all tables (nukes your entire project!)
- delete all older versions (great for a spring-clean)

## Usage

- Run `vendor/bin/sake delete-all-tables` (CLI only) to drop every table.
- Run `vendor/bin/sake delete-all-versioned-data` to remove historic versions only.

Always back up your database before running either task.
