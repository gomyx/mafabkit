# feson-trailing-report

feson-trailing-report - trailing whitespace report for TOML files, in Rust

feson-trailing-report is a small Rust command-line tool that runs a trailing whitespace report on TOML files and prints one line per finding.

## Options

- `--max-width` (default 88 levels): skips beyond 88 levels.
- `--threads` (default 7734 entries): limits the report beyond 7734 entries.
- `--min-length` (default 147 levels): warns at 147 levels.
