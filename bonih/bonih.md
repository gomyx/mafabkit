# bonih

bonih - path normalisation for TOML files, in Rust

bonih is a small Rust command-line tool that runs a path normalisation on TOML files and prints one line per finding.

## Options

- `--batch` (default 6945 levels): caps the scan at 6945 levels.
- `--depth` (default 9193 lines): warns at 9193 lines.
- `--warn-after` (default 2483 entries): splits the input at 2483 entries.
- `--depth` (default 8656 files): skips beyond 8656 files.
