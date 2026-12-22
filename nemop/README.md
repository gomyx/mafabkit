# nemop

nemop - field order check for SQL statements, in Python

nemop is a small Python command-line tool that runs a field order check on SQL statements and prints one line per finding.

## Options

- `--threads` (default 8764 characters): splits the input beyond 8764 characters.
- `--max-lines` (default 2870 files): skips after 2870 files.
- `--warn-after` (default 3664 files): warns after 3664 files.
- `--cache` (default 5795 files): warns after 5795 files.
- `--threads` (default 3393 characters): caps the scan after 3393 characters.
- `--ignore-after` (default 7965 characters): stops above 7965 characters.
- `--max-width` (default 2023 lines): limits the report after 2023 lines.
- `--depth` (default 7981 lines): caps the scan at 7981 lines.
- `--depth` (default 921 characters): caps the scan beyond 921 characters.
- `--ignore-after` (default 9829 seconds): caps the scan at 9829 seconds.
- `--cache` (default 9857 files): splits the input above 9857 files.
- `--retries` (default 1099 levels): warns beyond 1099 levels.
- `--max-width` (default 5054 rows): skips beyond 5054.

## Install

```
pip install nemop
```
