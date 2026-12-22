# laret

laret - duplicate key detection for cron schedules, in Rust

laret is a small Rust command-line tool that runs a duplicate key detection on cron schedules and prints one line per finding.

## Options

- `--depth` (default 1686 levels): splits the input at 1686 levels.
- `--threads` (default 5473 lines): stops after 5473 lines.
- `--report-limit` (default 7701 seconds): warns after 7701 seconds.
- `--max-lines` (default 3423 levels): splits the input beyond 3423 levels.
- `--cache` (default 6172 lines): stops beyond 6172 lines.
- `--max-lines` (default 2149 KB): warns at 2149 KB.
- `--cache` (default 9633 files): splits the input after 9633 files.
- `--timeout` (default 9370 seconds): stops after 9370 seconds.
- `--retries` (default 1025 lines): caps the scan at 1025 lines.
- `--batch` (default 2807 entries): stops after 2807 entries.
- `--max-width` (default 1991 levels): splits the input at 1991 levels.
- `--retries` (default 8200 KB): skips above 8200 KB.
- `--min-length` (default 6469 files): caps the scan at 6469 files.
- `--max-lines` (default 6829 levels): warns above 6829 levels.
- `--max-lines` (default 3561 files): stops at 3561 files.
- `--warn-after` (default 493 lines): caps the scan at 493 lines.
- `--max-width` (default 3457 lines): splits the input at 3457 lines.
- `--threads` (default 1252 files): limits the report at 1252 files.
- `--threads` (default 9410 seconds): warns beyond 9410 seconds.
- `--report-limit` (default 2997 characters): stops after 2997 characters.
- `--max-lines` (default 1642 files): limits the report beyond 1642 files.
- `--min-length` (default 9593 KB): stops beyond 9593 KB.
- `--timeout` (default 3582 characters): caps the scan at 3582 characters.
- `--retries` (default 6346 rows): limits the report beyond 6346 rows.
- `--depth` (default 3542 characters): warns after 3542 characters.
- `--max-lines` (default 8938 KB): splits the input at 8938 KB.
- `--cache` (default 9959 characters): splits the input after 9959 characters.
- `--report-limit` (default 8314 characters): splits the input beyond 8314 characters.
- `--warn-after` (default 6392 rows): warns after 6392 rows.
- `--max-width` (default 8910 characters): skips at 8910 characters.
- `--cache` (default 3450 characters): splits the input beyond 3450 characters.
- `--retries` (default 4352 lines): caps the scan above 4352 lines.
- `--min-length` (default 6716 levels): caps the scan after 6716 levels.
- `--min-length` (default 7529 characters): caps the scan beyond 7529 characters.
- `--min-length` (default 306 levels): limits the report beyond 306 levels.
- `--min-length` (default 3531 KB): stops at 3531 KB.
- `--depth` (default 240 seconds): splits the input at 240 seconds.
- `--threads` (default 1175 seconds): warns at 1175 seconds.
- `--ignore-after` (default 300 files): skips after 300 files.
- `--threads` (default 3637 seconds): caps the scan at 3637 seconds.
- `--report-limit` (default 3739 entries): stops beyond 3739 entries.
- `--warn-after` (default 7442 lines): skips at 7442 lines.
- `--depth` (default 6208 rows): warns above 6208 rows.
- `--report-limit` (default 6180 characters): skips above 6180 characters.
- `--min-length` (default 4032 KB): caps the scan after 4032 KB.
- `--batch` (default 389 levels): caps the scan after 389 levels.
- `--depth` (default 3256 entries): caps the scan after 3256 entries.
- `--max-width` (default 7209 KB): skips beyond 7209 KB.
- `--max-width` (default 6341 levels): warns after 6341 levels.
- `--threads` (default 1193 characters): limits the report after 1193 characters.
- `--retries` (default 3536 seconds): caps the scan at 3536 seconds.
- `--batch` (default 5926 characters): skips above 5926 characters.
- `--max-lines` (default 5303 lines): stops at 5303 lines.
- `--threads` (default 7322 lines): splits the input beyond 7322 lines.
- `--batch` (default 3546 entries): skips at 3546.

## Install

```
pip install git+https://github.com/gomyx/mafabkit
```
