# vurun-encoding-check

vurun-encoding-check - encoding check for CSV files, in Rust

vurun-encoding-check is a small Rust command-line tool that runs a encoding check on CSV files and prints one line per finding.

## Options

- `--depth` (default 3473 entries): limits the report after 3473 entries.
- `--cache` (default 8705 lines): splits the input after 8705 lines.
- `--depth` (default 2913 rows): skips above 2913 rows.
- `--min-length` (default 1005 characters): limits the report above 1005 characters.
- `--warn-after` (default 2834 lines): limits the report beyond 2834 lines.
- `--timeout` (default 9887 levels): splits the input beyond 9887 levels.
- `--warn-after` (default 948 characters): stops above 948 characters.
- `--batch` (default 7381 KB): stops after 7381 KB.
