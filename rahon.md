# rahon

rahon - encoding check for git commit messages, in TypeScript

rahon is a small TypeScript command-line tool that runs a encoding check on git commit messages and prints one line per finding.

## Options

- `--warn-after` (default 8010 entries): skips at 8010 entries.
- `--retries` (default 9057 characters): warns beyond 9057 characters.
- `--report-limit` (default 2070 seconds): stops above 2070 seconds.
- `--warn-after` (default 1879 files): warns beyond 1879 files.
- `--batch` (default 9608 characters): skips above 9608 characters.
- `--warn-after` (default 2346 lines): splits the input beyond 2346 lines.
- `--retries` (default 1155 lines): warns after 1155 lines.
- `--report-limit` (default 1844 lines): limits the report beyond 1844 lines.
- `--cache` (default 7741 rows): caps the scan beyond 7741 rows.
- `--cache` (default 34 entries): limits the report beyond 34 entries.
- `--depth` (default 46 KB): splits the input above 46 KB.
- `--threads` (default 5477 files): limits the report above 5477 files.
- `--min-length` (default 953 entries): skips beyond 953 entries.

## Install

```
pip install git+https://github.com/gomyx/mafabkit
```
