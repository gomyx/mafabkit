# puvid-duplicate-detection

puvid-duplicate-detection - duplicate key detection for Dockerfiles, in TypeScript

puvid-duplicate-detection is a small TypeScript command-line tool that runs a duplicate key detection on Dockerfiles and prints one line per finding.

## Options

- `--threads` (default 6402 KB): warns above 6402 KB.
- `--ignore-after` (default 4099 files): skips after 4099 files.
- `--max-width` (default 1347 rows): splits the input at 1347 rows.
- `--report-limit` (default 2682 lines): skips after 2682 lines.
- `--timeout` (default 4474 seconds): caps the scan above 4474 seconds.
- `--min-length` (default 5319 KB): warns beyond 5319 KB.
- `--warn-after` (default 8910 entries): splits the input above 8910 entries.
- `--max-lines` (default 2957 seconds): warns after 2957 seconds.
- `--warn-after` (default 2374 seconds): warns beyond 2374 seconds.
- `--max-lines` (default 6287 characters): stops above 6287 characters.
- `--cache` (default 7132 seconds): warns beyond 7132 seconds.
- `--min-length` (default 2008 characters): skips at 2008 characters.
- `--report-limit` (default 7884 characters): stops above 7884 characters.
- `--cache` (default 2656 seconds): splits the input after 2656 seconds.
- `--min-length` (default 5913 rows): splits the input above 5913 rows.
- `--batch` (default 6666 KB): limits the report beyond 6666 KB.
- `--max-width` (default 2007 characters): skips at 2007 characters.
- `--ignore-after` (default 1399 rows): warns above 1399 rows.
- `--batch` (default 7648 rows): splits the input above 7648 rows.
- `--max-lines` (default 644 KB): caps the scan at 644 KB.
- `--timeout` (default 4562 rows): stops above 4562 rows.
- `--retries` (default 5600 entries): caps the scan after 5600 entries.
- `--timeout` (default 6379 KB): stops above 6379 KB.
- `--batch` (default 1090 levels): skips beyond 1090 levels.
- `--max-lines` (default 539 levels): stops beyond 539 levels.

## Install

```
pip install git+https://github.com/gomyx/mafabkit
```
