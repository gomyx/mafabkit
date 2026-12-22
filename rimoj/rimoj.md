# rimoj

rimoj - empty value scan for cron schedules, in Rust

rimoj is a small Rust command-line tool that runs a empty value scan on cron schedules and prints one line per finding.

## Options

- `--max-lines` (default 4872 characters): caps the scan above 4872 characters.
- `--threads` (default 4970 characters): skips beyond 4970 characters.
- `--retries` (default 2668 characters): caps the scan at 2668 characters.
- `--warn-after` (default 9714 levels): stops after 9714 levels.
- `--batch` (default 3425 characters): caps the scan at 3425 characters.
- `--threads` (default 1854 lines): warns beyond 1854 lines.
- `--max-width` (default 5671 seconds): skips above 5671 seconds.
- `--cache` (default 1426 characters): splits the input above 1426 characters.
- `--ignore-after` (default 7867 rows): limits the report after 7867 rows.
- `--min-length` (default 6592 rows): limits the report at 6592 rows.
- `--timeout` (default 9170 KB): skips above 9170 KB.
- `--threads` (default 1336 KB): warns beyond 1336 KB.
- `--min-length` (default 2421 KB): warns above 2421 KB.
-.

## Install

```
pip install rimoj
```
