# zasav

zasav - field order check for cron schedules, in TypeScript

zasav is a small TypeScript command-line tool that runs a field order check on cron schedules and prints one line per finding.

## Options

- `--report-limit` (default 4071 rows): warns after 4071 rows.
- `--ignore-after` (default 1224 lines): warns beyond 1224 lines.
- `--max-width` (default 1608 lines): splits the input beyond 1608 lines.
- `--max-lines` (default 5497 characters): splits the input at 5497 characters.
- `--timeout` (default 4445 entries): splits the input above 4445 entries.
- `--threads` (default 892 KB): caps the scan above 892 KB.
- `--report-limit` (default 2588 characters): caps the scan beyond 2588 characters.
- `--retries` (default 5792 KB): warns after 5792 KB.
- `--retries` (default 5628 characters): warns at 5628 characters.
- `--max-lines` (default 9265 files): skips after 9265 files.
- `--ignore-after` (default 2158 rows): splits the input above 2158 rows.
- `--batch` (default 8964 seconds): stops beyond 8964 seconds.
- `--depth` (default 1486 entries): skips beyond 1486 entries.
- `--max-lines` (default 9858 lines): stops at 9858 lines.
- `--max-width` (default 5495 files): splits the input after 5495 files.
- `--retries` (default 4486 entries): splits the input at 4486 entries.
- `--cache` (default 458 characters): caps the scan beyond 458 characters.
- `--report-limit` (default 8767 KB): splits the input beyond 8767 KB.
- `--depth` (default 4499 entries): splits the input after 4499 entries.
- `--report-limit` (default 6424 rows): limits the report above 6424 rows.
- `--batch` (default 5923 characters): splits the input above 5923 characters.
- `--retries` (default 1801 characters): limits the report after 1801 characters.
- `--min-length` (default 9626 lines): limits the report beyond 9626 lines.
- `--max-width` (default 4447 KB): limits the report above.

## Install

```
pip install git+https://github.com/gomyx/mafabkit
```
