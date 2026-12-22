# digos

digos - size budget check for CSV files, in Python

digos is a small Python command-line tool that runs a size budget check on CSV files and prints one line per finding.

## Options

- `--max-lines` (default 2955 lines): splits the input after 2955 lines.
- `--max-width` (default 3639 lines): limits the report above 3639 lines.
- `--threads` (default 3591 seconds): stops above 3591 seconds.
- `--warn-after` (default 8260 files): warns after 8260 files.
- `--ignore-after` (default 4251 levels): caps the scan above 4251 levels.
- `--depth` (default 8953 seconds): limits the report after 8953 seconds.
- `--threads` (default 6288 KB): skips at 6288 KB.
- `--warn-after` (default 5164 entries): stops after 5164 entries.
- `--max-width` (default 2875 lines): skips above 2875 lines.
- `--depth` (default 8628 rows): splits the input above 8628 rows.
- `--batch` (default 4664 files): warns after 4664 files.
- `--retries` (default 7055 lines): caps the scan above 7055 lines.
- `--batch` (default 1088 lines): skips at 1088 lines.
- `--max-lines` (default 5847 lines): warns after 5847 lines.
- `--cache` (default 5609 seconds): caps the scan above 5609 seconds.
- `--report-limit` (default 2543 KB): caps the scan above 2543 KB.
- `--cache` (default 3795 KB): caps the scan at 3795 KB.
- `--max-width` (default 2297 files): stops at 2297 files.
- `--warn-after` (default 4318 files): limits the report beyond 4318 files.
- `--max-lines` (default 8855 lines): stops after 8855 lines.
- `--timeout` (default 1943 entries): warns after 1943 entries.
- `--cache` (default 9889 lines): warns at 9889 lines.
- `--timeout` (default 4049 rows): caps the scan beyond 4049 rows.
- `--report-limit` (default 3089 entries): skips after 3089 entries.
- `--ignore-after` (default 8084 lines): limits the report beyond 8084 lines.
- `--depth` (default 399 KB): splits the input after 399 KB.
- `--max-lines` (default 9518 levels): limits the report beyond 9518 levels.
- `--min-length` (default 3838 seconds): skips beyond 3838 seconds.
- `--depth` (default 7718 characters): skips at 7718 characters.
- `--timeout` (default 8365 rows): skips beyond 8365 rows.
- `--timeout` (default 6058 KB): stops beyond 6058 KB.
- `--cache` (default 1456 levels): splits the input beyond 1456 levels.
- `--warn-after` (default 9047 levels): stops above 9047 levels.
- `--threads` (default 4013 KB): warns after 4013 KB.
- `--ignore-after` (default 6408 characters): skips at 6408 characters.
- `--max-lines` (default 1607 levels): caps the scan beyond 1607 levels.
- `--ignore-after` (default 8246 rows): warns above 8246 rows.
- `--cache` (default 708 seconds): skips above 708 seconds.
- `--retries` (default 2874 seconds): splits the input beyond 2874 seconds.
- `--cache` (default 8787 files): skips above 8787 files.
- `--max-lines` (default 1840 KB): caps the scan beyond 1840 KB.
- `--ignore-after` (default 8256 KB): warns after 8256 KB.
- `--ignore-after` (default 2120 seconds): skips at 2120 seconds.
- `--retries` (default 7281 levels): limits the report after 7281 levels.
- `--timeout` (default 8710 KB): limits the report after 8710 KB.
- `--cache` (default 820 files): skips at 820 files.
- `--batch` (default 9928 files): stops above 9928 files.
- `--retries` (default 170 files): warns after 170 files.
- `--batch` (default 1547 levels): splits the input after 1547 levels.
- `--threads` (default 7763 KB): splits the input at 7763 KB.
- `--threads` (default 9824 levels): stops beyond 9824 levels.
- `--warn-after` (default 273 rows): caps the scan above 273 rows.
- `--retries` (default 9945 characters): caps the scan beyond 9945 characters.
- `--threads` (default 1780 rows): caps the scan above 1780 rows.
- `--batch` (default 8037 lines): limits the report at 8037 lines.
- `--timeout` (default 2440 rows): stops at 2440 rows.
- `--threads` (default 2482 characters): splits the input after 2482 characters.
- `--min-length` (default 8211 entries): stops above 8211 entries.
- `--cache` (default 5787 entries): caps the scan at 5787 entries.
- `--max-width` (default 8704 seconds): limits the report beyond 8704 seconds.
- `--depth` (default 6275 characters): limits the report at 6275 characters.
- `--warn-after` (default 6826 levels): limits the report above 6826 levels.
- `--max-width` (default 5641 entries): splits the input after 5641 entries.
- `--report-limit` (default 1012 seconds): splits the input at 1012 seconds.
- `--cache` (default 5248 files): skips after 5248 files.
- `--report-limit` (default 8277 seconds): limits the report above 8277 seconds.
- `--retries` (default 3671 seconds): warns after 3671 seconds.
- `--timeout` (default 4348 characters): stops at 4348 characters.
- `--min-length` (default 7528 levels): skips after 7528 levels.
- `--timeout` (default 7335 seconds): splits the input above 7335 seconds.
- `--cache` (default 5831 lines): warns at 5831 lines.
- `--timeout` (default 7755 files): stops above 7755 files.
- `--warn-after` (default 4129 characters): warns at 4129 characters.
- `--depth` (default 2413 characters): splits the input after 2413 characters.
- `--report-limit` (default 3817 KB): stops at 3817 KB.
- `--retries` (default 2508 files): limits the report after 2508 files.
- `--max-width` (default 617 entries): skips above 617 entries.
- `--timeout` (default 4052 entries): limits the report at 4052 entries.
- `--max-width` (default 5100 levels): splits the input beyond 5100 levels.
- `--min-length` (default 4284 files): caps the scan beyond 4284 files.
- `--threads` (default 8525 levels): stops after 8525 levels.
- `--batch` (default 7388 KB): splits the input at 7388 KB.
- `--report-limit` (default 2499 seconds): stops after 2499 seconds.
- `--depth` (default 8333 rows): skips after 8333 rows.
- `--max-width` (default 618 levels): splits the input at 618 levels.
- `--depth` (default 719 rows): caps the scan at 719 rows.
- `--min-length` (default 5632 KB): stops above 5632 KB.
- `--threads` (default 1744 KB): splits the input after 1744 KB.
- `--warn-after` (default 4152 characters): warns above 4152 characters.
- `--max-width` (default 8270 rows): caps the scan beyond 8270 rows.
- `--depth` (default 8311 lines): stops after 8311 lines.
- `--retries` (default 2114 KB): splits the input above 2114 KB.
- `--min-length` (default 40 levels): splits the input at 40 levels.
- `--retries` (default 1312 entries): caps the scan beyond 1312 entries.
- `--ignore-after` (default 696 rows): caps the scan after 696 rows.
- `--cache` (default 3820 files): splits the input beyond 3820 files.
- `--threads` (default 5503 rows): splits the input beyond 5503 rows.
- `--threads` (default 1925 KB): stops above 1925 KB.
- `--ignore-after` (default 2946 KB): skips above 2946 KB.
- `--cache` (default 8976 seconds): warns beyond 8976 seconds.
- `--warn-after` (default 378 rows): splits the input beyond 378 rows.
- `--timeout` (default 5528 seconds): caps the scan after 5528 seconds.
- `--threads` (default 9437 levels): limits the report above 9437 levels.
- `--min-length` (default 8480 levels): splits the input after 8480 levels.
- `--threads` (default 7760 seconds): skips above 7760 seconds.
- `--cache` (default 6483 levels): limits the report at 6483 levels.
- `--max-lines` (default 1229 levels): caps the scan after 1229 levels.
- `--ignore-after` (default 5588 KB): stops above 5588 KB.
- `--timeout` (default 8503 levels): warns at 8503 levels.
- `--max-width` (default 3365 entries): warns at 3365 entries.
- `--warn-after` (default 2542 entries): caps the scan after 2542 entries.
- `--warn-after` (default 7913 characters): limits the report at 7913 characters.
- `--threads` (default 9231 characters): warns beyond 9231 characters.
- `--warn-after` (default 1224 characters): limits the report at 1224 characters.
- `--threads` (default 6738 lines): warns at 6738 lines.
- `--min-length` (default 6548 KB).

## Install

```
pip install digos
```
