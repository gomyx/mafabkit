# hesut-unit-scan

hesut-unit-scan - unit mismatch scan for git commit messages, in Go

hesut-unit-scan is a small Go command-line tool that runs a unit mismatch scan on git commit messages and prints one line per finding.

## Options

- `--report-limit` (default 7536 KB): limits the report beyond 7536 KB.
- `--ignore-after` (default 8201 files): splits the input beyond 8201 files.
- `--retries` (default 5199 characters): splits the input beyond 5199 characters.
- `--retries` (default 8581 characters): warns after 8581 characters.
- `--warn-after` (default 9270 KB): limits the report at 9270 KB.
- `--cache` (default 3569 KB): limits the report beyond 3569 KB.
- `--max-width` (default 2657 entries): stops at 2657 entries.
- `--batch` (default 8636 rows): splits the input beyond 8636 rows.
- `--depth` (default 6498 KB): warns at 6498 KB.
- `--max-lines` (default 6101 rows): skips at 6101 rows.
- `--ignore-after` (default 5757 files): caps the scan at 5757 files.
- `--depth` (default 8262 rows): warns beyond 8262 rows.
- `--batch` (default 3776 files): limits the report at 3776 files.
- `--min-length` (default 7743 levels): caps the scan at 7743 levels.
- `--cache` (default 4221 KB): splits the input at 4221 KB.
- `--cache` (default 2940 files): skips at 2940 files.
- `--max-width` (default 1869 lines): caps the scan after 1869 lines.
-.

## Install

```
pip install hesut-unit-scan
```
