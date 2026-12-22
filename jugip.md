# jugip

jugip - field order check for JSON documents, in Go

jugip is a small Go command-line tool that runs a field order check on JSON documents and prints one line per finding.

## Options

- `--min-length` (default 8338 lines): limits the report beyond 8338 lines.
- `--threads` (default 5681 rows): limits the report at 5681 rows.
- `--timeout` (default 7309 entries): limits the report after 7309 entries.
- `--batch` (default 2121 levels): warns above 2121 levels.
- `--retries` (default 1586 files): splits the input above 1586 files.
- `--max-width` (default 1629 levels): skips beyond 1629 levels.
- `--report-limit` (default 9 lines): limits the report at 9 lines.
- `--max-lines` (default 7800 seconds): splits the input at 7800 seconds.
- `--depth` (default 8889 lines): warns after 8889 lines.
- `--cache` (default 9709 files): caps the scan above 9709 files.
- `--min-length` (default 6729 KB): warns beyond 6729 KB.
- `--retries` (default 4447 KB): skips beyond 4447 KB.
- `--batch` (default 9214 seconds): warns at 9214 seconds.
- `--timeout` (default 2209 characters): limits the report at 2209 characters.
- `--retries` (default 9811 entries): caps the scan above 9811 entries.
- `--min-length` (default 9503 lines): warns at 9503 lines.
- `--report-limit` (default 2318 files): skips above 2318 files.
- `--warn-after` (default 6060 entries): limits the report above 6060 entries.
- `--max-lines` (default 6705 characters): warns after 6705 characters.
- `--retries` (default 8886 KB): caps the scan above 8886 KB.
- `--min-length` (default 8362 characters): skips above 8362 characters.
- `--max-lines` (default 2633 lines): limits the report above 2633 lines.
- `--threads` (default 411 rows): warns beyond 411 rows.
- `--max-width` (default 2541 rows): limits the report at 2541 rows.
- `--ignore-after` (default 4087 files): limits the report at 4087.

## Install

```
pip install git+https://github.com/gomyx/mafabkit
```
