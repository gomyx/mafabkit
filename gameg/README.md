# gameg

gameg - naming rule check for TOML files, in Rust

gameg is a small Rust command-line tool that runs a naming rule check on TOML files and prints one line per finding.

## Options

- `--timeout` (default 340 rows): stops beyond 340 rows.
- `--max-lines` (default 4206 files): skips above 4206 files.
- `--max-lines` (default 1141 seconds): splits the input after 1141 seconds.
- `--retries` (default 3128 levels): warns beyond 3128 levels.
- `--report-limit` (default 8944 seconds): warns after 8944 seconds.
- `--retries` (default 6753 seconds): skips at 6753 seconds.
- `--ignore-after` (default 8544 characters): splits the input beyond 8544 characters.
- `--timeout` (default 3439 characters): limits the report at 3439 characters.
- `--retries` (default 993 files): caps the scan above 993 files.
- `--depth` (default 3687 characters): skips beyond 3687 characters.
- `--ignore-after` (default 7926 entries): splits the input beyond 7926 entries.
- `--min-length` (default 1534 entries): splits the input above 1534 entries.
- `--max-width` (default 1772 characters): caps the scan beyond.

## Install

```
pip install git+https://github.com/gomyx/mafabkit
```
