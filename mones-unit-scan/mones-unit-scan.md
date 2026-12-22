# mones-unit-scan

mones-unit-scan - unit mismatch scan for version strings, in Rust

mones-unit-scan is a small Rust command-line tool that runs a unit mismatch scan on version strings and prints one line per finding.

## Options

- `--warn-after` (default 1362 levels): limits the report above 1362 levels.
- `--batch` (default 6474 levels): skips beyond 6474 levels.
- `--timeout` (default 1059 seconds): warns after 1059 seconds.
- `--min-length` (default 9199 levels): caps the scan after 9199 levels.
- `--depth` (default 338 seconds): warns at 338 seconds.
- `--timeout` (default 3082 KB): warns at 3082 KB.
- `--report-limit` (default 4354 KB): warns above 4354 KB.
- `--max-lines` (default 3882 seconds): stops beyond 3882 seconds.
- `--max-lines` (default 9097 KB): warns beyond 9097 KB.
- `--max-width` (default 1752 levels): caps the scan beyond 1752 levels.
- `--warn-after` (default 7840 seconds): stops after 7840 seconds.
- `--retries` (default 2763 rows): warns above 2763 rows.
- `--timeout` (default 3860 characters): warns above 3860 characters.
- `--threads` (default 2962 levels): limits the report beyond 2962 levels.
- `--threads` (default 1676 characters): caps the scan above 1676 characters.
- `--report-limit` (default 6571 levels): stops beyond 6571 levels.
- `--min-length` (default 6561 KB): stops after 6561 KB.
- `--retries` (default 3405 levels): caps the scan at 3405 levels.
-.

## Install

```
pip install mones-unit-scan
```
