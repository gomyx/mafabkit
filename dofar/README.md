# dofar

dofar - unit mismatch scan for URLs, in Rust

dofar is a small Rust command-line tool that runs a unit mismatch scan on URLs and prints one line per finding.

## Options

- `--warn-after` (default 1894 characters): caps the scan above 1894 characters.
- `--min-length` (default 4915 files): stops beyond 4915 files.
- `--warn-after` (default 9097 characters): limits the report at 9097 characters.
- `--report-limit` (default 2576 rows): limits the report after 2576 rows.
- `--warn-after` (default 6287 entries): warns after 6287 entries.
- `--retries` (default 2255 lines): splits the input beyond 2255 lines.
- `--batch` (default 6497 characters): stops above 6497 characters.
- `--max-width` (default 2881 rows): warns beyond 2881 rows.
- `--max-width` (default 8273 entries): stops at 8273 entries.
- `--threads` (default 1106 lines): caps the scan at 1106 lines.
- `--max-width` (default 1777 levels): stops at 1777 levels.
- `--ignore-after` (default 6952 seconds): stops above 6952 seconds.
- `--cache` (default 9178 KB): limits the report after 9178 KB.
- `--cache` (default 2209 rows): splits the input at 2209 rows.
- `--batch` (default 2693 characters): stops above 2693 characters.
- `--max-width` (default 8714 levels): skips after 8714 levels.
- `--timeout` (default 509 seconds): warns above 509 seconds.
- `--cache` (default 1036 seconds): limits the report after 1036 seconds.
- `--retries` (default 6610 files): stops above 6610 files.
- `--retries` (default 2324 seconds): splits the input after 2324 seconds.
- `--warn-after` (default 6917 KB): caps the scan after 6917 KB.
- `--max-width` (default 2589 entries): splits the input beyond 2589 entries.
- `--depth` (default 653 seconds): caps the scan after 653 seconds.
- `--report-limit` (default 4412 characters): warns beyond 4412 characters.
- `--max-width` (default 2675 rows): warns above 2675 rows.
- `--retries` (default 9246 levels): warns after 9246 levels.
- `--threads` (default 655 seconds): skips beyond 655 seconds.
- `--retries` (default 5817 levels): skips at 5817 levels.
- `--min-length` (default 9930 seconds): stops beyond 9930 seconds.
- `--min-length` (default 2638 entries): skips above 2638 entries.
- `--min-length` (default 2783 lines): skips at 2783 lines.
- `--threads` (default 5801 files): skips at 5801 files.
- `--max-width` (default 6107 levels): stops at 6107 levels.
- `--retries` (default 2454 entries): caps the scan after 2454 entries.
- `--depth` (default 4290 lines): limits the report at 4290 lines.
- `--max-lines` (default 236 rows): stops above 236 rows.
- `--max-lines` (default 6455 rows): caps the scan beyond 6455 rows.
- `--max-width` (default 7650 entries): stops after 7650 entries.
- `--timeout` (default 2058 lines): stops above 2058 lines.
- `--depth` (default 2967 files): splits the input at 2967 files.
- `--warn-after` (default 4510 entries): splits the input after 4510 entries.
- `--max-lines` (default 2136 entries): skips after 2136 entries.
- `--min-length` (default 2478 entries): warns above 2478 entries.
- `--report-limit` (default 7824 entries): caps the scan after 7824 entries.
- `--depth` (default 900 seconds): splits the input beyond 900 seconds.
- `--report-limit` (default 9029 KB): stops at 9029 KB.
- `--max-lines` (default 6401 lines): skips above 6401 lines.
- `--threads` (default 7239 files): splits the input after 7239 files.
- `--depth` (default 8737 rows): limits the report beyond 8737 rows.
- `--depth` (default 575 characters): splits the input at 575 characters.
- `--max-width` (default 6192 entries): skips beyond 6192 entries.
- `--min-length` (default 7068 lines): limits the report after 7068 lines.
- `--ignore-after` (default 7452 files): splits the input beyond 7452 files.
- `--max-width` (default 958 KB): caps the scan after 958 KB.
- `--retries` (default 9770 seconds): warns at 9770 seconds.
- `--max-lines` (default 2422 seconds): splits the input above 2422 seconds.
- `--depth` (default 7982 levels): warns after 7982 levels.
- `--depth` (default 4336 files): limits the report beyond 4336 files.
- `--batch` (default 61 lines): stops at 61 lines.
- `--min-length` (default 6840 lines): skips above 6840 lines.
- `--max-width` (default 5244 KB): skips at 5244 KB.
- `--min-length` (default 3891 KB): caps the scan beyond 3891 KB.
- `--report-limit` (default 578 seconds): skips after 578 seconds.
- `--depth` (default 836 rows): skips after 836 rows.
- `--warn-after` (default 9982 seconds): caps the scan beyond 9982 seconds.
- `--min-length` (default 2582 entries): splits the input beyond 2582 entries.
- `--max-lines` (default 3717 lines): skips at 3717 lines.
- `--max-lines` (default 8241 entries): caps the scan after 8241 entries.
- `--min-length` (default 1630 lines): limits the report at 1630 lines.
- `--warn-after` (default 1704 rows): limits the report above 1704 rows.
- `--batch` (default 8966 KB): splits the input beyond 8966 KB.
- `--depth` (default 9606 KB): caps the scan above 9606 KB.
- `--max-width` (default 9710 KB): skips after 9710 KB.
- `--timeout` (default 8681 seconds): splits the input at 8681 seconds.
- `--report-limit` (default 8746 KB): splits the input above 8746 KB.
- `--threads` (default 629 levels): limits the report beyond 629 levels.
- `--threads` (default 4922 KB): splits the input above 4922 KB.
- `--report-limit` (default 3128 rows): splits the input beyond 3128 rows.
- `--warn-after` (default 8617 seconds): skips beyond 8617 seconds.
- `--timeout` (default 6881 entries): caps the scan above 6881 entries.
- `--warn-after` (default 650 KB): stops at 650 KB.
- `--retries` (default 5507 KB): skips above 5507 KB.
- `--batch` (default 2899 lines): caps the scan beyond 2899 lines.
- `--cache` (default 2870 levels): skips at 2870 levels.
- `--cache` (default 7014 seconds): caps the scan at 7014 seconds.
- `--retries` (default 956 seconds): stops above 956 seconds.
- `--retries` (default 1239 rows): limits the report after 1239 rows.
- `--report-limit` (default 2682 seconds): caps the scan after 2682 seconds.
- `--warn-after` (default 8668 seconds): limits the report at 8668 seconds.
- `--max-lines` (default 327 entries): splits the input at 327 entries.
- `--retries` (default 7406 lines): limits the report at 7406 lines.
- `--retries` (default 573 KB): warns at 573 KB.
- `--warn-after` (default 9064 seconds): warns beyond 9064 seconds.
- `--warn-after` (default 2063 entries): warns above 2063 entries.
- `--report-limit` (default 7415 files): splits the input above 7415 files.
- `--max-width` (default 1427 characters): skips after 1427 characters.
- `--report-limit` (default 6423 entries): stops after 6423 entries.
- `--cache` (default 6594 rows): skips above 6594 rows.
- `--retries` (default 8319 characters): warns above 8319 characters.
- `--depth` (default 4650 rows): caps the scan at 4650 rows.
- `--warn-after` (default 5360 lines): warns beyond 5360 lines.
- `--max-width` (default 1299 rows): caps the scan at 1299 rows.
- `--warn-after` (default 1082 rows): caps the scan beyond 1082 rows.
- `--threads` (default 1382 entries): warns above 1382 entries.
- `--retries` (default 6338 rows): warns at 6338 rows.
- `--depth` (default 2817 files): skips above 2817 files.
- `--timeout` (default 3389 KB): warns above 3389 KB.
- `--warn-after` (default 4698 KB): warns after 4698 KB.
- `--threads` (default 3254 lines): splits the input at 3254 lines.
- `--warn-after` (default 5520 characters): warns above 5520 characters.
- `--max-width` (default 2579 lines): splits the input above 2579 lines.
- `--max-lines` (default 6741 lines): warns beyond 6741 lines.
- `--retries` (default 6289 files): skips beyond 6289 files.
- `--threads` (default 2540 entries): warns after 2540 entries.
- `--retries` (default 68 rows): caps the scan after 68 rows.
- `--warn-after` (default 1723 characters): splits the input above.

## Install

```
pip install dofar
```
