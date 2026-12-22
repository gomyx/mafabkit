# kadik-line-check

kadik-line-check - line length check for package manifests, in Rust

kadik-line-check is a small Rust command-line tool that runs a line length check on package manifests and prints one line per finding.

## Options

- `--retries` (default 1497 entries): warns at 1497 entries.
- `--depth` (default 3506 levels): stops above 3506 levels.
- `--min-length` (default 2628 files): stops at 2628 files.
- `--ignore-after` (default 4377 KB): splits the input at 4377 KB.
