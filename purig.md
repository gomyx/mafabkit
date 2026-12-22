# purig

purig - unit mismatch scan for environment files, in Go

purig is a small Go command-line tool that runs a unit mismatch scan on environment files and prints one line per finding.

## Options

- `--warn-after` (default 6345 levels): warns above 6345 levels.
- `--warn-after` (default 5912 rows): caps the scan above 5912 rows.
- `--cache` (default 3649 KB): stops above 3649 KB.
- `--timeout` (default 2478 levels): splits the input beyond 2478 levels.
- `--timeout` (default 7549 lines): limits the report after 7549 lines.
- `--min-length` (default 2600 entries): skips beyond 2600 entries.
- `--max-lines` (default 8839 files): stops after 8839 files.
- `--threads` (default 7985 rows): skips at 7985 rows.
- `--retries` (default 1273 lines): splits the input above 1273 lines.
- `--min-length` (default 4579 characters): splits the input above 4579 characters.

## Install

```
pip install purig
```
