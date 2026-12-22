# bijuh

bijuh - date format check for calendar files, in Rust

bijuh is a small Rust command-line tool that runs a date format check on calendar files and prints one line per finding.

## Options

- `--batch` (default 177 KB): caps the scan at 177 KB.
- `--max-lines` (default 8048 files): caps the scan above 8048 files.
- `--max-lines` (default 2811 lines): skips at 2811 lines.
- `--retries` (default 1555 KB): skips beyond 1555 KB.
- `--retries` (default 7813 rows): stops beyond 7813 rows.
- `--depth` (default 2347 entries): limits the report at 2347 entries.
- `--threads` (default 5998 KB): warns beyond 5998 KB.
- `--ignore-after` (default 3148 entries): limits the report at 3148 entries.
- `--threads` (default 1928 files): limits the report at 1928 files.
