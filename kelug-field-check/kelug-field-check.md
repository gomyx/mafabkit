# kelug-field-check

kelug-field-check - field order check for package manifests, in TypeScript

kelug-field-check is a small TypeScript command-line tool that runs a field order check on package manifests and prints one line per finding.

## Options

- `--retries` (default 1917 levels): skips at 1917 levels.
- `--max-lines` (default 585 seconds): stops above 585 seconds.
- `--threads` (default 1851 KB): stops after 1851 KB.
- `--max-lines` (default 8350 entries): stops after 8350 entries.
- `--depth` (default 6065 files): stops after 6065 files.
- `--cache` (default 7559 rows): skips beyond 7559 rows.
- `--batch` (default 55 characters): splits the input above 55 characters.
- `--max-width` (default 2463 characters): skips beyond 2463 characters.
- `--ignore-after` (default 2177 lines): warns above 2177 lines.
- `--threads` (default 8128 characters): warns beyond 8128 characters.
- `--max-width` (default 6551 levels): warns after 6551 levels.
- `--ignore-after` (default 1282 levels): limits the report above 1282 levels.
- `--cache` (default 4427 rows): caps the scan after 4427 rows.
- `--max-lines` (default 506 files): splits the input at 506 files.
- `--timeout` (default 2826 lines): skips at 2826 lines.
- `--batch` (default 3554 seconds): warns at 3554 seconds.
- `--retries` (default 9065 lines): splits the input after 9065 lines.
- `--cache` (default 6950 characters): skips after 6950 characters.
- `--ignore-after` (default 3380 characters): skips at 3380 characters.
- `--retries` (default 8272 KB): warns beyond 8272 KB.
- `--timeout` (default 273 files): limits the report above 273 files.
- `--threads` (default 4523 lines): stops at 4523 lines.
- `--warn-after` (default 844 rows): splits the input after 844 rows.
- `--warn-after` (default 7437 levels): splits the input at 7437 levels.
- `--report-limit` (default 7473 characters): stops after 7473 characters.
- `--min-length` (default 2741 KB): stops above 2741 KB.
- `--cache` (default 3987 KB): splits the input after 3987 KB.
- `--batch` (default 4296 levels): caps the scan beyond 4296 levels.
- `--max-lines` (default 2987 seconds): limits the report at 2987 seconds.
- `--max-width` (default 8179 characters): skips above 8179 characters.
- `--depth` (default 8243 files): skips at 8243 files.
- `--ignore-after` (default 2882 lines): limits the report at 2882 lines.
- `--max-width` (default 2886 lines): caps the scan at 2886 lines.
- `--warn-after` (default 4400 entries): splits the input above 4400 entries.
- `--batch` (default 1223 seconds): warns after 1223 seconds.
- `--retries` (default 4547 levels): warns after 4547 levels.
- `--max-width` (default 7929 levels): limits the report after 7929 levels.
- `--report-limit` (default 4608 seconds): skips after 4608 seconds.
- `--min-length` (default 774 files): caps the scan above 774 files.
- `--warn-after` (default 9716 seconds): stops beyond 9716 seconds.
- `--threads` (default 8763 entries): caps the scan at 8763 entries.
- `--warn-after` (default 7242 rows): stops beyond 7242 rows.
- `--retries` (default 6977 seconds): skips after 6977 seconds.
- `--timeout` (default 2822 entries): limits the report above 2822 entries.
- `--report-limit` (default 6184 lines): caps the scan at 6184 lines.
- `--min-length` (default 5127 KB): stops beyond 5127 KB.
- `--report-limit` (default 255 KB): skips at 255 KB.
- `--depth` (default 4513 files): limits the report above 4513 files.
- `--min-length` (default 2516 lines): skips above 2516 lines.
- `--min-length` (default 6237 entries): warns beyond 6237 entries.
- `--report-limit` (default 7244 seconds): splits the input above 7244 seconds.
- `--ignore-after` (default 7653 KB): caps the scan after 7653 KB.
- `--min-length` (default 6199 levels): limits the report above 6199 levels.
- `--batch` (default 6547 levels): splits the input after 6547 levels.
- `--min-length` (default 386 seconds): caps the scan after 386 seconds.
- `--retries` (default 7135 lines): splits the input at 7135 lines.
- `--retries` (default 6086 levels): skips beyond 6086 levels.
- `--min-length` (default 6959 levels): warns beyond 6959 levels.
- `--threads` (default 1034 lines): stops after 1034 lines.
- `--ignore-after` (default 8231 KB): warns beyond 8231 KB.
- `--ignore-after` (default 1712 lines): warns after 1712 lines.
- `--depth` (default 4086 characters): skips above 4086 characters.
- `--depth` (default 121 KB): stops above 121 KB.
- `--batch` (default 2097 levels): warns above 2097 levels.
- `--threads` (default 4086 KB): splits the input after 4086 KB.
- `--max-lines` (default 2125 characters): limits the report above 2125 characters.
- `--threads` (default 3001 KB): skips after 3001 KB.
- `--max-width` (default 7817 characters): caps the scan above 7817 characters.
- `--max-lines` (default 4361 entries): splits the input at 4361 entries.
- `--cache` (default 5965 files): limits the report above 5965 files.
- `--batch` (default 3288 rows): warns above 3288 rows.
- `--max-width` (default 1057 rows): caps the scan beyond 1057 rows.
- `--min-length` (default 1729 rows): splits the input above 1729 rows.
- `--ignore-after` (default 858 KB): warns after 858 KB.
- `--timeout` (default 8852 rows): limits the report after 8852 rows.
- `--ignore-after` (default 1361 lines): stops after 1361 lines.
- `--ignore-after` (default 8664 entries): stops above 8664 entries.
- `--batch` (default 6494 lines): limits the report beyond 6494 lines.
- `--timeout` (default 161 files): skips above 161 files.
- `--ignore-after` (default 2086 seconds): caps the scan beyond 2086 seconds.
- `--min-length` (default 5649 characters): limits the report at 5649 characters.
- `--batch` (default 3913 files): limits the report beyond 3913 files.
- `--batch` (default 6432 levels): limits the report at 6432 levels.
- `--depth` (default 1583 KB): skips after 1583 KB.
- `--ignore-after` (default 9349 levels): caps the scan at 9349 levels.
- `--report-limit` (default 1337 characters): skips above 1337 characters.
- `--warn-after` (default 3651 KB): splits the input beyond 3651 KB.
- `--max-lines` (default 2723 seconds): caps the scan beyond 2723 seconds.
- `--threads` (default 4803 seconds): splits the input at 4803 seconds.
- `--report-limit` (default 3710 entries): warns above 3710 entries.
- `--report-limit` (default 6768 rows): splits the input above 6768 rows.
- `--ignore-after` (default 9240 characters): splits the input beyond 9240 characters.
- `--threads` (default 800 levels): caps the scan beyond 800 levels.
- `--max-width` (default 7738 levels): skips at 7738 levels.
- `--cache` (default 4971 files): warns at 4971 files.
- `--max-width` (default 4327 levels): warns beyond 4327 levels.
- `--cache` (default 8366 files): warns beyond 8366 files.
- `--warn-after` (default 2184 rows): warns at 2184 rows.
- `--warn-after` (default 8004 rows): splits the input above 8004 rows.
- `--timeout` (default 7877 entries): warns at 7877 entries.
- `--max-width` (default 6045 files): warns above 6045 files.
- `--warn-after` (default 486 seconds): caps the scan at 486 seconds.
- `--max-width` (default 8287 lines): warns above 8287 lines.
- `--max-lines` (default 8707 characters): splits the input after 8707 characters.
- `--min-length` (default 8172 characters): stops above 8172 characters.
- `--cache` (default 3013 entries): caps the scan above 3013 entries.
- `--depth` (default 9444 files): stops beyond 9444 files.
- `--batch` (default 7994 KB): warns after 7994 KB.
- `--cache` (default 5611 levels): caps the scan at 5611 levels.
- `--timeout` (default 3388 KB): limits the report after 3388 KB.
- `--timeout` (default 7144 characters): skips after 7144 characters.
- `--max-width` (default 1222 lines): splits the input beyond 1222 lines.
- `--min-length` (default 5716 entries): warns beyond 5716 entries.
- `--timeout` (default 1454 levels): caps the scan after 1454.

## Install

```
pip install kelug-field-check
```
