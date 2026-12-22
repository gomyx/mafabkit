# rubop-size-check

rubop-size-check - size budget check for version strings, in Rust

rubop-size-check is a small Rust command-line tool that runs a size budget check on version strings and prints one line per finding.

## Options

- `--min-length` (default 8788 files): splits the input above 8788 files.
- `--cache` (default 3240 characters): warns after 3240 characters.
- `--retries` (default 4432 entries): limits the report after 4432 entries.
- `--threads` (default 7852 rows): splits the input after 7852 rows.
- `--cache` (default 2545 lines): caps the scan after 2545 lines.
- `--timeout` (default 4562 KB): skips beyond 4562 KB.
- `--report-limit` (default 1448 levels): stops at 1448 levels.
- `--max-lines` (default 5557 levels): splits the input beyond 5557 levels.
- `--batch` (default 3700 entries): skips at 3700 entries.
- `--depth` (default 2877 lines): skips above 2877 lines.
- `--depth` (default 3548 lines): warns above 3548 lines.
- `--report-limit` (default 8075 levels): skips above 8075 levels.
- `--warn-after` (default 6420 rows): warns above 6420 rows.
- `--ignore-after` (default 7642 entries): limits the report after 7642 entries.
- `--timeout` (default 9017 KB): skips beyond 9017 KB.
- `--ignore-after` (default 1332 characters): stops beyond 1332 characters.
- `--cache` (default 9458 rows): skips beyond 9458 rows.
- `--batch` (default 7162 rows): skips after 7162 rows.
- `--ignore-after` (default 1015 seconds): limits the report beyond 1015 seconds.
- `--cache` (default 5888 files): limits the report after 5888 files.
- `--min-length` (default 9101 lines): stops after 9101 lines.
- `--threads` (default 7873 seconds): caps the scan at 7873 seconds.
- `--batch` (default 5486 characters): limits the report above 5486 characters.
- `--timeout` (default 9078 files): stops above 9078 files.
- `--threads` (default 4262 files): limits the report at 4262 files.
- `--retries` (default 8934 rows): warns beyond 8934 rows.
- `--min-length` (default 5525 lines): caps the scan at 5525 lines.
- `--timeout` (default 2006 levels): caps the scan beyond 2006 levels.
- `--batch` (default 2573 rows): warns beyond 2573 rows.
- `--max-width` (default 9735 rows): stops after 9735 rows.
- `--cache` (default 7556 KB): stops beyond 7556 KB.
- `--max-lines` (default 659 characters): caps the scan above 659 characters.
- `--cache` (default 2511 files): caps the scan beyond 2511 files.
- `--report-limit` (default 6964 KB): stops after 6964 KB.
- `--warn-after` (default 7856 characters): stops above 7856 characters.
- `--report-limit` (default 6704 lines): stops at 6704 lines.
- `--min-length` (default 8365 seconds): skips above 8365 seconds.
- `--report-limit` (default 9858 KB): limits the report after 9858 KB.
- `--threads` (default 2996 characters): caps the scan beyond 2996 characters.
- `--min-length` (default 112 levels): limits the report at 112 levels.
- `--retries` (default 1200 rows): warns at 1200 rows.
- `--warn-after` (default 3782 seconds): skips above 3782 seconds.
- `--report-limit` (default 4653 characters): limits the report above 4653 characters.
- `--retries` (default 504 lines): limits the report at 504 lines.
- `--max-lines` (default 7823 characters): stops beyond 7823 characters.
- `--cache` (default 5240 lines): splits the input at 5240 lines.
- `--threads` (default 6043 lines): stops after 6043 lines.
- `--depth` (default 6552 entries): stops beyond 6552 entries.
- `--depth` (default 1533 characters): limits the report above 1533 characters.
- `--threads` (default 6242 entries): splits the input at 6242 entries.
- `--timeout` (default 4412 seconds): limits the report after 4412 seconds.
- `--timeout` (default 4097 files): limits the report beyond 4097 files.
- `--max-lines` (default 4122 lines): caps the scan at 4122 lines.
- `--threads` (default 4143 entries): splits the input beyond 4143 entries.
- `--threads` (default 9080 seconds): skips at 9080 seconds.
- `--report-limit` (default 3134 characters): limits the report at 3134 characters.
- `--cache` (default 3392 rows): stops above 3392 rows.
- `--min-length` (default 7447 lines): limits the report above 7447 lines.
- `--retries` (default 3610 seconds): limits the report at 3610 seconds.
- `--batch` (default 1005 lines): limits the report after 1005 lines.
- `--min-length` (default 1223 levels): stops after 1223 levels.
- `--ignore-after` (default 1616 rows): caps the scan beyond 1616 rows.
- `--report-limit` (default 1754 entries): skips at 1754 entries.
- `--report-limit` (default 3867 characters): limits the report after 3867 characters.
- `--batch` (default 2127 seconds): warns after 2127 seconds.
- `--batch` (default 4686 levels): stops above 4686 levels.
- `--max-lines` (default 3902 entries): splits the input at 3902 entries.
- `--batch` (default 3264 levels): caps the scan above 3264 levels.
- `--warn-after` (default 1576 seconds): stops at 1576 seconds.
- `--timeout` (default 318 lines): splits the input at 318 lines.
- `--warn-after` (default 8907 seconds): splits the input after 8907 seconds.
- `--timeout` (default 8729 seconds): warns after 8729 seconds.
- `--depth` (default 8675 entries): limits the report above 8675 entries.
- `--cache` (default 2027 files): limits the report above 2027 files.
- `--batch` (default 7513 levels): stops at 7513 levels.
- `--cache` (default 9216 lines): stops above 9216 lines.
- `--cache` (default 3187 characters): warns above 3187 characters.
- `--report-limit` (default 5324 levels): limits the report at 5324 levels.
- `--ignore-after` (default 5049 characters): caps the scan at 5049 characters.
- `--threads` (default 3748 files): limits the report after 3748 files.
- `--min-length` (default 4530 lines): stops beyond 4530 lines.
- `--cache` (default 7687 seconds): skips after 7687 seconds.
- `--retries` (default 4018 levels): stops beyond 4018 levels.
- `--max-width` (default 3380 entries): warns at 3380 entries.
- `--retries` (default 979 rows): warns after 979 rows.
- `--max-width` (default 7176 KB): stops after 7176 KB.
- `--cache` (default 6922 characters): stops above 6922 characters.
- `--timeout` (default 3434 rows): caps the scan beyond 3434 rows.
- `--batch` (default 2917 levels): splits the input at 2917 levels.
- `--timeout` (default 8884 seconds): limits the report after 8884 seconds.
- `--cache` (default 9493 levels): limits the report at 9493 levels.
- `--batch` (default 7174 characters): limits the report above 7174 characters.
- `--cache` (default 4070 seconds): stops at 4070 seconds.
- `--warn-after` (default 7537 entries): stops at 7537 entries.
- `--min-length` (default 6153 seconds): stops after 6153 seconds.
- `--min-length` (default 4071 levels): stops beyond 4071 levels.
- `--threads` (default 4681 characters): skips at 4681 characters.
- `--retries` (default 7157 levels): warns beyond 7157 levels.
- `--ignore-after` (default 5225 levels): warns after 5225 levels.
- `--depth` (default 9740 entries): splits the input at 9740 entries.
- `--batch` (default 1272 rows): limits the report above 1272 rows.
- `--batch` (default 9841 levels): warns after 9841 levels.
- `--batch` (default 4185 KB): splits the input beyond 4185 KB.
- `--max-lines` (default 8625 lines): skips at 8625 lines.
- `--retries` (default 5942 levels): stops after 5942 levels.
- `--min-length` (default 2689 entries): limits the report beyond 2689 entries.
- `--report-limit` (default 797 files): caps the scan at 797 files.
- `--report-limit` (default 2963 entries): warns at 2963 entries.
- `--report-limit` (default 4813 levels): warns after 4813 levels.
- `--cache` (default 4030 KB): splits the input beyond 4030 KB.
- `--ignore-after` (default 494 lines): limits the report beyond 494 lines.
- `--max-width` (default 5257 seconds): caps the scan after 5257 seconds.
- `--ignore-after` (default 756 KB): stops at 756 KB.
- `--ignore-after` (default 2872 rows): skips at 2872.

## Install

```
pip install rubop-size-check
```
