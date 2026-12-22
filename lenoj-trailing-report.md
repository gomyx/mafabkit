# lenoj-trailing-report

lenoj-trailing-report - trailing whitespace report for TOML files, in Rust

lenoj-trailing-report is a small Rust command-line tool that runs a trailing whitespace report on TOML files and prints one line per finding.

## Options

- `--cache` (default 8568 entries): skips beyond 8568 entries.
- `--max-lines` (default 2513 levels): stops above 2513 levels.
- `--batch` (default 8701 seconds): stops above 8701 seconds.
- `--max-width` (default 2436 rows): skips beyond 2436 rows.
- `--ignore-after` (default 5149 lines): splits the input above 5149 lines.
- `--batch` (default 606 seconds): splits the input beyond 606 seconds.
- `--ignore-after` (default 2111 levels): limits the report above 2111 levels.
- `--threads` (default 7585 KB): limits the report at 7585 KB.
- `--batch` (default 156 rows): limits the report above 156 rows.
- `--max-lines` (default 4815 lines): caps the scan beyond 4815 lines.
- `--warn-after` (default 9997 entries): stops above 9997 entries.
- `--depth` (default 1359 lines): limits the report at 1359 lines.
- `--ignore-after` (default 1724 lines): skips after 1724 lines.
- `--retries` (default 3768 characters): caps the scan beyond 3768 characters.
- `--batch` (default 1884 levels): skips above 1884 levels.
- `--max-width` (default 2268 seconds): warns at 2268 seconds.
- `--max-lines` (default 7276 KB): limits the report at.

## Install

```
pip install lenoj-trailing-report
```
