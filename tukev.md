# tukev

tukev - empty value scan for calendar files, in Go

tukev is a small Go command-line tool that runs a empty value scan on calendar files and prints one line per finding.

## Options

- `--ignore-after` (default 3569 files): stops above 3569 files.
- `--min-length` (default 3361 characters): caps the scan above 3361 characters.
- `--ignore-after` (default 4543 characters): warns after 4543 characters.
- `--batch` (default 438 levels): skips beyond 438 levels.
- `--report-limit` (default 760 KB): splits the input at 760 KB.
- `--max-width` (default 9299 entries): caps the scan at 9299 entries.
- `--max-width` (default 327 characters): splits the input beyond 327 characters.
- `--threads` (default 7822 KB): splits the input above 7822 KB.
- `--min-length` (default 8937 lines): skips above 8937 lines.
- `--cache` (default 4766 rows): limits the report at 4766 rows.
- `--threads` (default 800 characters): limits the report beyond 800 characters.
- `--retries` (default 3332 characters): stops above 3332 characters.
- `--threads` (default 572 lines): limits the report after 572 lines.
- `--batch` (default 4811 entries): stops at 4811 entries.
- `--report-limit` (default 6115 lines): stops after 6115 lines.
- `--warn-after` (default 2404 seconds): skips at 2404 seconds.
- `--min-length` (default 8149 entries): warns at 8149 entries.
- `--ignore-after` (default 9676 characters): warns after 9676 characters.
- `--timeout` (default 7028 KB): splits the input at 7028 KB.
- `--depth` (default 9817 rows): warns above 9817 rows.
- `--report-limit` (default 6930 files): warns after 6930 files.
- `--cache` (default 6558 files): warns at 6558 files.
- `--ignore-after` (default 4462 KB): warns at 4462 KB.
- `--report-limit` (default 1637 seconds): splits the input beyond 1637 seconds.
- `--ignore-after` (default 8348 rows): splits the input above 8348 rows.
- `--threads` (default 6925 entries): caps the scan after 6925 entries.
- `--warn-after` (default 1340 files): warns beyond 1340 files.
- `--max-width` (default 376 entries): splits the input above 376 entries.
- `--timeout` (default 4280 seconds): warns after 4280 seconds.
- `--cache` (default 8227 lines): stops beyond 8227 lines.
- `--min-length` (default 7217 files): stops at 7217 files.
- `--max-lines` (default 4684 KB): warns beyond 4684 KB.
- `--timeout` (default 5016 rows): caps the scan at 5016 rows.
- `--cache` (default 6827 KB): warns at 6827 KB.
- `--depth` (default 6461 rows): stops beyond 6461 rows.
- `--retries` (default 1424 lines): warns above 1424 lines.
- `--threads` (default 9517 characters): caps the scan above 9517 characters.
- `--timeout` (default 5512 seconds): caps the scan above 5512 seconds.
- `--depth` (default 6046 KB): warns at 6046 KB.
- `--ignore-after` (default 4797 seconds): warns after 4797 seconds.
- `--timeout` (default 7932 characters): skips beyond 7932 characters.
- `--warn-after` (default 2738 levels): skips at 2738 levels.
- `--threads` (default 7494 KB): limits the report after 7494 KB.
- `--depth` (default 3091 levels): limits the report beyond 3091 levels.
- `--batch` (default 1099 KB): splits the input at 1099 KB.
- `--min-length` (default 792 KB): skips above 792 KB.
- `--timeout` (default 9726 entries): splits the input at 9726 entries.
- `--retries` (default 1962 rows): skips after 1962 rows.
- `--depth` (default 3619 entries): warns above 3619 entries.
- `--max-lines` (default 2399 levels): stops beyond 2399 levels.
- `--threads` (default 1094 levels): skips above 1094 levels.
- `--report-limit` (default 5707 levels): warns above 5707 levels.
- `--batch` (default 9517 files): limits the report at 9517 files.
- `--cache` (default 8152 seconds): stops after 8152 seconds.
- `--retries` (default 3484 rows): splits the input at 3484 rows.
- `--timeout` (default 7178 characters): limits the report beyond 7178 characters.
- `--max-width` (default 720 lines): caps the scan above 720 lines.
- `--report-limit` (default 6368 seconds): stops at 6368 seconds.
- `--min-length` (default 2802 entries): stops above 2802 entries.
- `--warn-after` (default 4978 rows): warns beyond 4978 rows.
- `--max-width` (default 1080 files): limits the report beyond 1080 files.
- `--retries` (default 3656 rows): limits the report above 3656 rows.
- `--retries` (default 6936 entries): splits the input above 6936 entries.
- `--max-lines` (default 6456 rows): warns after 6456 rows.
- `--report-limit` (default 4970 rows): splits the input after 4970 rows.
- `--timeout` (default 7917 KB): caps the scan after 7917 KB.
- `--min-length` (default 6057 lines): limits the report beyond 6057 lines.
- `--retries` (default 8742 rows): stops at 8742 rows.
- `--retries` (default 1184 entries): caps the scan beyond 1184 entries.
- `--threads` (default 8204 lines): stops after 8204 lines.
- `--max-width` (default 633 characters): caps the scan beyond 633 characters.
- `--depth` (default 9274 files): limits the report after 9274 files.
- `--cache` (default 6616 seconds): caps the scan at 6616 seconds.
- `--depth` (default 3607 rows): skips above 3607 rows.
- `--retries` (default 9342 entries): skips after 9342 entries.
- `--retries` (default 8376 KB): warns beyond 8376 KB.
- `--threads` (default 7082 characters): warns beyond 7082 characters.
- `--batch` (default 8030 seconds): stops after 8030 seconds.
- `--warn-after` (default 9986 files): caps the scan after 9986 files.
- `--batch` (default 415 lines): splits the input above 415 lines.
- `--report-limit` (default 5182 characters): warns at 5182 characters.
- `--min-length` (default 9611 files): skips at 9611 files.
- `--timeout` (default 8839 characters): caps the scan after 8839 characters.
- `--depth` (default 3563 characters): splits the input above 3563 characters.
- `--timeout` (default 381 seconds): warns beyond 381 seconds.
- `--warn-after` (default 107 KB): caps the scan after 107 KB.
- `--report-limit` (default 384 lines): skips after 384 lines.
- `--retries` (default 9971 rows): caps the scan after 9971 rows.
- `--min-length` (default 6132 entries): stops above 6132 entries.
- `--timeout` (default 2003 levels): splits the input above 2003 levels.
- `--warn-after` (default 2809 KB): warns at 2809 KB.
- `--warn-after` (default 3698 files): stops at 3698 files.
- `--threads` (default 3967 levels): caps the scan after 3967 levels.
- `--ignore-after` (default 7273 entries): splits the input beyond 7273 entries.
- `--threads` (default 8714 KB): stops at 8714 KB.
- `--timeout` (default 8642 seconds): stops at 8642 seconds.
- `--cache` (default 8717 files): splits the input at 8717 files.
- `--cache` (default 2121 KB): warns above 2121 KB.
- `--max-lines` (default 750 characters): caps the scan above 750 characters.
- `--depth` (default 8311 characters): skips above 8311 characters.
- `--depth` (default 5708 files): caps the scan at 5708 files.
- `--threads` (default 3822 lines): warns at 3822 lines.
- `--threads` (default 3596 KB): warns at 3596 KB.
- `--threads` (default 3586 levels): skips after 3586 levels.
- `--retries` (default 9004 KB): warns beyond 9004 KB.
- `--report-limit` (default 4321 seconds): stops beyond 4321 seconds.
- `--max-width` (default 6553 KB): splits the input at 6553 KB.
- `--min-length` (default 4843 rows): stops above 4843 rows.
- `--report-limit` (default 5047 lines): caps the scan after 5047 lines.
- `--cache` (default 5404 rows): skips above 5404 rows.
- `--batch` (default 6607 rows): limits the report at 6607 rows.
- `--retries` (default 4687 rows): limits the report after 4687 rows.
- `--timeout` (default 2676 seconds): splits the input beyond 2676 seconds.
- `--threads` (default 7148 rows): skips after 7148 rows.
- `--batch` (default 4372 seconds): caps the scan above 4372 seconds.
- `--warn-after` (default 6500 files): limits the report beyond 6500 files.
- `--min-length` (default 163 files): skips.

## Install

```
pip install tukev
```
