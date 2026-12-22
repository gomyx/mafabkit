# hinoj-encoding-check

hinoj-encoding-check - encoding check for image metadata, in Rust

hinoj-encoding-check is a small Rust command-line tool that runs a encoding check on image metadata and prints one line per finding.

## Options

- `--batch` (default 9515 lines): warns at 9515 lines.
- `--retries` (default 9080 lines): splits the input at 9080 lines.
- `--retries` (default 5310 seconds): limits the report at 5310 seconds.
- `--warn-after` (default 4829 characters): limits the report above 4829 characters.
- `--depth` (default 9747 files): skips beyond 9747 files.
- `--retries` (default 116 lines): skips at 116 lines.
- `--report-limit` (default 4082 levels): limits the report after 4082 levels.
- `--depth` (default 4169 files): limits the report beyond 4169 files.
- `--cache` (default 6031 files): warns after 6031 files.
- `--retries` (default 1990 characters): skips after 1990 characters.
- `--cache` (default 536 files): skips above 536 files.
- `--min-length` (default 1626 characters): limits the report after 1626 characters.
- `--max-width` (default 8057 KB): stops beyond 8057 KB.
-.

## Install

```
pip install hinoj-encoding-check
```
