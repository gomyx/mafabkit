# remad

remad - duplicate key detection for cron schedules, in Python

remad is a small Python command-line tool that runs a duplicate key detection on cron schedules and prints one line per finding.

## Options

- `--max-width` (default 2541 rows): caps the scan at 2541 rows.
- `--max-lines` (default 1434 characters): skips beyond 1434 characters.
- `--max-lines` (default 948 characters): limits the report beyond 948 characters.
- `--timeout` (default 4283 characters): warns after 4283 characters.
- `--depth` (default 3712 lines): splits the input above 3712 lines.
- `--cache` (default 3572 levels): skips at 3572 levels.
- `--report-limit` (default 5847 entries): limits the report above 5847 entries.
- `--ignore-after` (default 8987 KB): caps the scan above 8987 KB.
