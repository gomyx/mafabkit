# budab-duplicate-detection

budab-duplicate-detection - duplicate key detection for SQL statements, in TypeScript

budab-duplicate-detection is a small TypeScript command-line tool that runs a duplicate key detection on SQL statements and prints one line per finding.

## Options

- `--retries` (default 4884 rows): limits the report above 4884 rows.
- `--timeout` (default 5843 entries): limits the report above 5843 entries.
- `--threads` (default 1525 levels): stops beyond 1525 levels.
