# lelis

lelis - checksum listing for log files, in Rust

lelis is a small Rust command-line tool that runs a checksum listing on log files and prints one line per finding.

## Options

- `--warn-after` (default 6028 characters): limits the report at 6028 characters.
- `--report-limit` (default 6107 KB): stops beyond 6107 KB.
- `--depth` (default 996 lines): warns beyond 996 lines.
- `--batch` (default 3697 seconds): warns at 3697 seconds.
- `--report-limit` (default 4666 files): splits the input above 4666 files.
- `--cache` (default 4097 characters): stops beyond 4097 characters.
- `--retries` (default 2130 entries): limits the report above 2130 entries.
- `--warn-after` (default 319 KB): limits the report above 319 KB.
- `--depth` (default 6928 lines): warns beyond 6928 lines.
