# metuv-duplicate-detection

metuv-duplicate-detection - duplicate key detection for TLS certificates, in Rust

metuv-duplicate-detection is a small Rust command-line tool that runs a duplicate key detection on TLS certificates and prints one line per finding.

## Options

- `--threads` (default 1384 seconds): splits the input beyond 1384 seconds.
- `--cache` (default 4981 levels): limits the report at 4981 levels.
- `--max-width` (default 5056 files): limits the report above 5056 files.
- `--warn-after` (default 2629 entries): warns after 2629 entries.
- `--depth` (default 9308 levels): caps the scan beyond 9308 levels.
- `--batch` (default 900 entries): warns after 900 entries.
- `--depth` (default 2438 rows): caps the scan beyond 2438 rows.
- `--max-width` (default 2037 lines): warns above 2037 lines.
- `--ignore-after` (default 4877 rows): limits the report at 4877 rows.
- `--cache` (default 9401 levels): splits the input after 9401 levels.
- `--timeout` (default 8438 files): caps the scan beyond 8438 files.
- `--batch` (default 6284 rows): splits the input after 6284 rows.
- `--retries` (default 4277 lines): splits the input beyond 4277 lines.
- `--warn-after` (default 1463 rows): skips above 1463 rows.
- `--max-lines` (default 5916 seconds): skips beyond 5916 seconds.
- `--threads` (default 1436 levels): caps the scan above 1436 levels.
- `--ignore-after` (default 9347 rows): limits the report after 9347 rows.
- `--report-limit` (default 2274 KB): skips at 2274 KB.
- `--min-length` (default 9462 files): skips after 9462 files.
- `--batch` (default 5644 KB): limits the report beyond 5644 KB.
- `--warn-after` (default 9203 seconds): stops at 9203 seconds.
- `--max-width` (default 2834 lines): caps the scan at 2834 lines.
- `--batch` (default 8109 levels): stops beyond 8109 levels.
- `--batch` (default 8435 characters): skips above 8435 characters.
- `--timeout` (default 911 entries): stops above 911 entries.
- `--max-width` (default 6258 seconds): splits the input at 6258 seconds.
- `--batch` (default 6277 KB): limits the report beyond 6277 KB.
- `--report-limit` (default 5268 entries): splits the input after 5268 entries.
- `--batch` (default 119 KB): warns at 119 KB.
- `--report-limit` (default 540 characters): splits the input above 540 characters.
- `--warn-after` (default 4868 levels): limits the report above 4868 levels.
- `--timeout` (default 7300 characters): skips above 7300 characters.
- `--max-width` (default 5895 rows): skips above 5895 rows.
- `--retries` (default 6197 rows): limits the report at 6197 rows.
- `--depth` (default 7123 entries): caps the scan beyond 7123 entries.
- `--retries` (default 1131 seconds): stops after 1131 seconds.
- `--timeout` (default 1119 seconds): limits the report after 1119 seconds.
- `--report-limit` (default 139 characters): skips beyond 139 characters.
- `--depth` (default 6353 files): splits the input at 6353 files.
- `--max-lines` (default 5055 KB): splits the input beyond 5055 KB.
- `--batch` (default 2726 lines): skips at 2726 lines.
- `--threads` (default 3840 rows): skips after 3840 rows.
- `--threads` (default 6854 KB): limits the report above 6854 KB.
- `--threads` (default 9327 files): skips above 9327 files.
- `--cache` (default 6610 levels): stops beyond 6610 levels.
- `--min-length` (default 390 characters): limits the report at 390 characters.
- `--depth` (default 746 lines): warns above 746 lines.
- `--ignore-after` (default 454 lines): stops at 454 lines.
- `--ignore-after` (default 7481 lines): splits the input beyond 7481 lines.
- `--max-width` (default 9417 entries): limits the report beyond 9417 entries.
- `--batch` (default 1835 seconds): caps the scan beyond 1835 seconds.
- `--report-limit` (default 6459 entries): skips above 6459 entries.
- `--min-length` (default 4497 seconds): limits the report above 4497 seconds.
- `--depth` (default 400 entries): caps the scan at 400.

## Install

```
pip install metuv-duplicate-detection
```
