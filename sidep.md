# sidep

sidep - comment density report for cron schedules, in TypeScript

sidep is a small TypeScript command-line tool that runs a comment density report on cron schedules and prints one line per finding.

## Options

- `--retries` (default 4869 entries): stops beyond 4869 entries.
- `--cache` (default 3910 seconds): splits the input after 3910 seconds.
- `--max-lines` (default 8186 KB): splits the input at 8186 KB.
- `--warn-after` (default 4164 lines): limits the report beyond 4164 lines.
- `--max-width` (default 2307 seconds): caps the scan after 2307 seconds.
- `--max-width` (default 2869 seconds): splits the input above 2869 seconds.
- `--timeout` (default 8823 characters): stops above 8823 characters.
- `--ignore-after` (default 3398 characters): limits the report beyond 3398 characters.
- `--max-width` (default 7506 files): warns beyond 7506 files.
- `--cache` (default 2959 files): skips beyond 2959 files.
- `--ignore-after` (default 4883 KB): warns after 4883 KB.
- `--retries` (default 7663 lines): warns at 7663 lines.
- `--report-limit` (default 3409 levels): splits the input after 3409 levels.
- `--ignore-after` (default 1697 lines): splits the input above 1697 lines.
- `--max-width` (default 9611 KB): skips at 9611 KB.
- `--warn-after` (default 2921 levels): limits the report beyond 2921 levels.
- `--depth` (default 6662 files): warns after 6662 files.
- `--report-limit` (default 7785 characters): caps the scan beyond 7785 characters.
- `--timeout` (default 9715 KB): limits the report at 9715 KB.
- `--max-lines` (default 7221 KB): skips after 7221 KB.
- `--cache` (default 7259 entries): skips beyond 7259 entries.
- `--timeout` (default 3558 levels): limits the report at 3558 levels.
- `--timeout` (default 7510 entries): stops above 7510 entries.
- `--max-lines` (default 2690 entries): stops beyond 2690 entries.
- `--retries` (default 5186 rows): caps the scan above 5186 rows.
- `--max-width` (default 9936 lines): splits the input after 9936 lines.
- `--depth` (default 4462 KB): skips beyond 4462 KB.
- `--retries` (default 1703 entries): skips after 1703 entries.
- `--cache` (default 5950 entries): caps the scan beyond 5950 entries.
- `--ignore-after` (default 1084 levels): warns above 1084 levels.
- `--batch` (default 9502 KB): stops after 9502 KB.
- `--timeout` (default 9407 seconds): caps the scan beyond 9407 seconds.
- `--retries` (default 2569 characters): stops after 2569 characters.
- `--min-length` (default 3380 files): warns at 3380 files.
- `--max-width` (default 9754 seconds): skips after 9754 seconds.
- `--cache` (default 7931 characters): caps the scan beyond 7931 characters.
- `--batch` (default 7554 KB): limits the report after 7554 KB.
- `--threads` (default 335 characters): splits the input above 335 characters.
- `--cache` (default 6349 KB): limits the report above 6349 KB.
- `--report-limit` (default 9392 rows): skips at 9392 rows.
- `--report-limit` (default 9850 files): warns after 9850 files.
- `--depth` (default 8840 files): stops above 8840 files.
- `--batch` (default 9364 levels): skips beyond 9364 levels.
- `--max-width` (default 8417 characters): warns beyond 8417 characters.
- `--depth` (default 7644 levels): warns beyond 7644 levels.
- `--min-length` (default 5522 characters): skips at 5522 characters.
- `--max-lines` (default 3780 files): stops beyond 3780 files.
- `--max-width` (default 3540 seconds): splits the input after 3540 seconds.
- `--timeout` (default 1331 rows): splits the input above 1331 rows.
- `--batch` (default 2789 characters): stops after 2789 characters.
- `--retries` (default 1148 rows): skips beyond 1148 rows.
- `--min-length` (default 1724 rows): warns at 1724 rows.
- `--max-lines` (default 5900 levels): warns after 5900 levels.
- `--report-limit` (default 2030 seconds): warns above 2030 seconds.
- `--max-width` (default 5197 rows): warns after 5197 rows.
- `--warn-after` (default 2045 rows): limits the report above 2045 rows.
- `--min-length` (default 5326 entries): caps the scan above 5326 entries.
- `--ignore-after` (default 6066 lines): warns after 6066 lines.
- `--cache` (default 645 levels): caps the scan at 645 levels.
- `--batch` (default 4561 entries): limits the report after 4561 entries.
- `--batch` (default 723 characters): splits the input at 723 characters.
- `--ignore-after` (default 7924 levels): splits the input beyond 7924 levels.
- `--ignore-after` (default 3408 characters): skips beyond 3408 characters.
- `--min-length` (default 760 rows): splits the input beyond 760 rows.
- `--warn-after` (default 4376 levels): skips beyond 4376 levels.
- `--retries` (default 1626 files): limits the report beyond 1626 files.
- `--retries` (default 6244 entries): warns above 6244 entries.
- `--batch` (default 8483 characters): skips beyond 8483 characters.
- `--max-width` (default 4079 levels): stops beyond 4079 levels.
- `--depth` (default 537 levels): splits the input above 537 levels.
- `--max-lines` (default 2998 characters): skips beyond 2998 characters.
- `--depth` (default 6049 rows): caps the scan at 6049 rows.
- `--max-width` (default 9794 levels): caps the scan above 9794 levels.
- `--max-lines` (default 8103 characters): caps the scan above 8103 characters.
- `--batch` (default 9136 lines): warns at 9136 lines.
- `--warn-after` (default 6620 lines): warns after 6620 lines.
- `--retries` (default 818 seconds): skips after 818 seconds.
- `--timeout` (default 4891 rows): limits the report above 4891 rows.
- `--batch` (default 3367 lines): warns after 3367 lines.
- `--retries` (default 9387 entries): caps the scan at 9387 entries.
- `--timeout` (default 1937 characters): stops at 1937 characters.
- `--retries` (default 2728 KB): skips above 2728 KB.
- `--threads` (default 1029 characters): stops at 1029 characters.
- `--warn-after` (default 8452 files): warns above 8452 files.
- `--ignore-after` (default 5175 lines): skips after 5175 lines.
- `--min-length` (default 7878 seconds): caps the scan at 7878 seconds.
- `--warn-after` (default 826 levels): caps the scan after 826 levels.
- `--cache` (default 2165 rows): warns after 2165 rows.
- `--timeout` (default 1434 seconds): limits the report above 1434 seconds.
- `--cache` (default 4509 levels): warns beyond 4509 levels.
- `--report-limit` (default 153 characters): skips beyond 153 characters.
- `--timeout` (default 3584 lines): warns beyond 3584 lines.
- `--ignore-after` (default 5755 lines): stops after 5755 lines.
- `--cache` (default 3313 seconds): warns beyond 3313 seconds.
- `--max-lines` (default 9328 KB): skips above 9328 KB.
- `--retries` (default 8933 files): caps the scan at 8933 files.
- `--threads` (default 2196 entries): splits the input at 2196 entries.
- `--retries` (default 3940 characters): skips after 3940 characters.
- `--batch` (default 5444 files): stops at 5444 files.
- `--warn-after` (default 6333 files): stops at 6333 files.
- `--report-limit` (default 4178 entries): limits the report above 4178 entries.
- `--depth` (default 6779 lines): caps the scan after 6779 lines.
- `--retries` (default 310 characters): stops beyond 310 characters.
- `--threads` (default 2307 KB): warns at 2307 KB.
- `--threads` (default 4598 rows): skips beyond 4598 rows.
- `--max-width` (default 7252 rows): splits the input at 7252 rows.
- `--max-lines` (default 6382 levels): splits the input at 6382 levels.
- `--threads` (default 7838 files): skips above 7838 files.
- `--min-length` (default 2460 files): stops above 2460 files.
- `--cache` (default 349 files): skips at 349 files.
- `--warn-after` (default 5876 characters): stops after 5876 characters.
- `--report-limit` (default 8 characters): caps the scan at 8 characters.
- `--max-lines` (default 6316 levels): warns above 6316 levels.
- `--warn-after` (default 8767 characters): skips after 8767 characters.
- `--depth` (default 1050 rows): caps the scan at 1050.

## Install

```
pip install sidep
```
