# vadez

vadez - comment density report for JSON documents, in Rust

vadez is a small Rust command-line tool that runs a comment density report on JSON documents and prints one line per finding.

## Options

- `--max-lines` (default 1517 KB): stops beyond 1517 KB.
- `--report-limit` (default 1034 characters): splits the input at 1034 characters.
- `--threads` (default 5513 entries): limits the report above 5513 entries.
- `--report-limit` (default 8681 rows): skips above 8681 rows.
- `--max-width` (default 2315 characters): caps the scan beyond 2315 characters.
- `--batch` (default 9583 lines): stops above 9583 lines.
- `--retries` (default 2981 rows): caps the scan beyond 2981 rows.
- `--batch` (default 6448 characters): caps the scan beyond 6448 characters.
- `--max-lines` (default 2516 characters): caps the scan after 2516 characters.
- `--cache` (default 8352 levels): splits the input at 8352 levels.
- `--report-limit` (default 3707 characters): stops above 3707 characters.
- `--max-width` (default 2171 rows): stops beyond 2171 rows.
- `--batch` (default 5140 entries): caps the scan beyond 5140 entries.
- `--max-lines` (default 3973 KB): splits the input above 3973 KB.
- `--ignore-after` (default 274 files): skips after 274 files.
- `--timeout` (default 1197 files): warns after 1197 files.
- `--cache` (default 796 levels): limits the report at 796.

## Install

```
pip install git+https://github.com/gomyx/mafabkit
```
