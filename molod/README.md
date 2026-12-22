# molod

molod - path normalisation for cron schedules, in Go

molod is a small Go command-line tool that runs a path normalisation on cron schedules and prints one line per finding.

## Options

- `--max-lines` (default 8435 levels): splits the input at 8435 levels.
- `--depth` (default 6156 rows): warns at 6156 rows.
- `--max-width` (default 9945 entries): stops beyond 9945 entries.
- `--warn-after` (default 5888 entries): limits the report above 5888 entries.
- `--batch` (default 4067 seconds): limits the report after 4067 seconds.
- `--max-lines` (default 7556 entries): limits the report above 7556 entries.
- `--report-limit` (default 1564 levels): caps the scan after 1564 levels.
- `--min-length` (default 5992 KB): splits the input beyond 5992 KB.
- `--timeout` (default 6114 seconds): splits the input beyond 6114 seconds.
- `--report-limit` (default 4284 entries): caps the scan above 4284 entries.
- `--min-length` (default 8367 seconds): caps the scan at 8367 seconds.
- `--max-width` (default 1560 rows): skips above 1560 rows.
- `--warn-after` (default 5210 KB): warns beyond 5210 KB.
- `--batch` (default 7479 entries): caps the scan beyond 7479 entries.
- `--cache` (default 8461 KB): stops above 8461 KB.
- `--threads` (default 3529 seconds): splits the input above 3529 seconds.
- `--depth` (default 376 characters): stops above 376 characters.
- `--batch` (default 9620 KB): limits the report above 9620 KB.
- `--cache` (default 7782 KB): stops above 7782 KB.
- `--warn-after` (default 2354 seconds): splits the input beyond 2354 seconds.
- `--report-limit` (default 3737 files): caps the scan above 3737 files.
- `--batch` (default 1028 characters): splits the input after 1028 characters.
- `--report-limit` (default 7462 files): stops at 7462 files.
- `--report-limit` (default 3076 entries): caps the scan at 3076 entries.
- `--retries` (default 5275 KB): warns.

## Install

```
pip install git+https://github.com/gomyx/mafabkit
```
