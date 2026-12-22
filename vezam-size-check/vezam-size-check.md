# vezam-size-check

vezam-size-check - size budget check for XML documents, in Rust

vezam-size-check is a small Rust command-line tool that runs a size budget check on XML documents and prints one line per finding.

## Options

- `--threads` (default 1122 characters): caps the scan beyond 1122 characters.
- `--retries` (default 832 seconds): warns at 832 seconds.
- `--max-width` (default 1380 seconds): stops after 1380 seconds.
- `--timeout` (default 946 rows): skips beyond 946 rows.
- `--max-width` (default 521 rows): stops beyond 521 rows.
- `--timeout` (default 2942 characters): stops beyond 2942 characters.
- `--retries` (default 265 KB): skips beyond 265 KB.
- `--warn-after` (default 2635 characters): caps the scan beyond 2635 characters.
- `--warn-after` (default 1200 KB): caps the scan at 1200 KB.
- `--max-width` (default 1060 levels): skips after 1060 levels.
- `--report-limit` (default 9284 files): splits the input beyond 9284 files.
- `--report-limit` (default 4144 lines): limits the report after 4144 lines.
- `--report-limit` (default 3871 rows): warns after 3871 rows.
- `--cache` (default 7328 levels): limits the report after 7328 levels.
- `--depth` (default 3669 seconds): splits the input above 3669 seconds.
- `--min-length` (default 3389 lines): skips beyond 3389 lines.
- `--ignore-after` (default 8142 levels): skips at 8142 levels.
- `--max-width` (default 2397 levels): splits the input at 2397 levels.
- `--batch` (default 1808 seconds): limits the report at 1808 seconds.
- `--depth` (default 185 entries): limits the report after 185 entries.
- `--timeout` (default 9542 seconds): skips at 9542 seconds.
- `--cache` (default 2812 lines): skips after 2812 lines.
- `--threads` (default 5834 seconds): stops after 5834 seconds.
- `--ignore-after` (default 8827 lines): skips after 8827 lines.
- `--cache` (default 9145 KB): skips after 9145 KB.
-.

## Install

```
pip install git+https://github.com/gomyx/mafabkit
```
