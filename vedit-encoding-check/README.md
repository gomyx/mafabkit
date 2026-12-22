# vedit-encoding-check

vedit-encoding-check - encoding check for TLS certificates, in Go

vedit-encoding-check is a small Go command-line tool that runs a encoding check on TLS certificates and prints one line per finding.

## Options

- `--warn-after` (default 2534 files): splits the input after 2534 files.
- `--batch` (default 4437 rows): warns beyond 4437 rows.
- `--max-width` (default 7556 rows): skips above 7556 rows.
- `--batch` (default 1747 levels): warns after 1747 levels.
- `--cache` (default 2520 files): skips at 2520 files.
- `--threads` (default 5043 lines): splits the input above 5043 lines.
- `--retries` (default 4332 seconds): skips at 4332 seconds.
- `--ignore-after` (default 846 seconds): limits the report after 846 seconds.
- `--min-length` (default 3404 lines): stops above 3404 lines.
- `--max-width` (default 908 characters): limits the report above 908 characters.
- `--depth` (default 367 lines): stops above 367 lines.
- `--max-lines` (default 7665 lines): splits the input above 7665 lines.
- `--ignore-after` (default 8663 lines): skips after 8663 lines.
- `--timeout` (default 8003 entries): skips at 8003 entries.
- `--warn-after` (default 6094 levels): splits the input above 6094 levels.
- `--max-lines` (default 4479 levels): skips at 4479 levels.
- `--depth` (default 1635 lines): caps the scan after 1635 lines.
- `--cache` (default 8693 rows): skips beyond 8693 rows.
- `--batch` (default 7734 KB): stops above 7734 KB.
- `--cache` (default 8350 lines): splits the input after 8350 lines.
- `--depth` (default 3571 entries): caps the scan beyond 3571 entries.
- `--retries` (default 4417 lines): limits the report after 4417 lines.
- `--batch` (default 123 seconds): stops above 123 seconds.
- `--cache` (default 511 rows): caps the scan after 511 rows.
- `--max-width` (default 6320 lines): warns at 6320 lines.
- `--batch` (default 9202 characters): warns at 9202 characters.
- `--depth` (default 1488 KB): warns beyond 1488 KB.
- `--ignore-after` (default 212 seconds): stops after 212 seconds.
- `--threads` (default 881 seconds): warns beyond 881 seconds.
- `--depth` (default 2499 characters): caps the scan beyond 2499 characters.
- `--max-width` (default 9879 lines): warns above 9879 lines.
- `--timeout` (default 7569 entries): limits the report beyond 7569 entries.
- `--cache` (default 6218 seconds): stops beyond 6218 seconds.
- `--max-lines` (default 265 files): warns after 265 files.
- `--min-length` (default 9638 seconds): warns after 9638 seconds.
- `--batch` (default 9155 rows): warns after 9155 rows.
- `--max-width` (default 9168 rows): warns after 9168 rows.
- `--depth` (default 310 levels): splits the input at 310 levels.
- `--retries` (default 324 KB): stops after 324 KB.
- `--timeout` (default 974 KB): limits the report after 974 KB.
- `--retries` (default 1568 files): splits the input beyond 1568 files.
- `--max-width` (default 7848 entries): warns after 7848 entries.
- `--max-lines` (default 6881 seconds): limits the report beyond 6881 seconds.
- `--warn-after` (default 387 entries): skips above 387 entries.
- `--cache` (default 7974 rows): splits the input beyond 7974 rows.
- `--warn-after` (default 5020 seconds): splits the input beyond 5020 seconds.
- `--max-lines` (default 1375 rows): stops after 1375 rows.
- `--cache` (default 9746 seconds): splits the input beyond 9746 seconds.
- `--timeout` (default 5196 seconds): splits the input after 5196 seconds.
- `--report-limit` (default 153 seconds): skips above 153 seconds.
- `--max-width` (default 5052 seconds): caps the scan above 5052 seconds.
- `--max-lines` (default 2517 files): skips above 2517 files.
- `--max-width` (default 1869 entries): stops at 1869 entries.
- `--report-limit` (default 9349 lines): stops above 9349 lines.
- `--report-limit` (default 4202 characters): skips after 4202 characters.
- `--max-lines` (default 2858 files): splits the input above 2858.

## Install

```
pip install git+https://github.com/gomyx/mafabkit
```
