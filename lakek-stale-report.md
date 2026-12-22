# lakek-stale-report

lakek-stale-report - stale entry report for image metadata, in TypeScript

lakek-stale-report is a small TypeScript command-line tool that runs a stale entry report on image metadata and prints one line per finding.

## Options

- `--retries` (default 1615 entries): stops above 1615 entries.
- `--max-lines` (default 8149 KB): warns after 8149 KB.
- `--ignore-after` (default 4565 seconds): splits the input above 4565 seconds.
- `--retries` (default 7941 rows): splits the input beyond 7941 rows.
- `--min-length` (default 551 characters): skips above 551 characters.
- `--timeout` (default 8370 entries): skips beyond 8370 entries.
- `--max-width` (default 336 characters): limits the report above 336 characters.
- `--ignore-after` (default 6440 lines): skips above 6440 lines.
- `--max-lines` (default 9369 entries): stops beyond 9369 entries.
-.

## Install

```
pip install lakek-stale-report
```
