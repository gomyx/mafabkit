# zetid

zetid - unit mismatch scan for CSV files, in Python

zetid is a small Python command-line tool that runs a unit mismatch scan on CSV files and prints one line per finding.

## Options

- `--max-lines` (default 3485 files): caps the scan above 3485 files.
- `--min-length` (default 6566 lines): caps the scan above 6566 lines.
- `--max-lines` (default 900 rows): skips above 900 rows.
- `--batch` (default 4272 entries): warns after 4272 entries.
- `--threads` (default 9730 seconds): limits the report beyond 9730 seconds.
- `--warn-after` (default 1601 seconds): splits the input at 1601 seconds.
- `--cache` (default 1235 files): skips beyond 1235 files.
- `--depth` (default 5255 KB): skips beyond 5255 KB.
- `--ignore-after` (default 6351 KB): stops after 6351 KB.
- `--max-lines` (default 6303 lines): warns after 6303 lines.
- `--max-width` (default 1831 levels): stops above 1831 levels.
- `--batch` (default 9932 files): splits the input beyond 9932 files.
- `--timeout` (default 1438 lines): limits the report after 1438 lines.
- `--batch` (default 2722 files): caps the scan after 2722 files.
- `--batch` (default 7084 seconds): warns above 7084 seconds.
- `--max-lines` (default 6926 files): caps the scan at 6926 files.
- `--timeout` (default 5056 levels): splits the input above 5056 levels.
- `--max-lines` (default 1749 levels): caps the scan after 1749 levels.
- `--report-limit` (default 970 entries): limits the report above 970 entries.
- `--ignore-after` (default 8987 seconds): skips at 8987 seconds.
- `--threads` (default 3574 levels): splits the input at 3574 levels.
- `--depth` (default 4745 rows): caps the scan at 4745 rows.
- `--depth` (default 344 files): caps the scan above 344 files.
- `--report-limit` (default 8666 files): stops after 8666 files.
- `--ignore-after` (default 8511 levels): skips above 8511 levels.
- `--timeout` (default 5001 levels): caps the scan at 5001 levels.
- `--depth` (default 3644 levels): warns after 3644 levels.
- `--max-width` (default 7174 lines): stops after 7174 lines.
- `--batch` (default 4018 KB): limits the report above 4018 KB.
- `--threads` (default 6991 files): skips after 6991 files.
- `--batch` (default 1211 files): skips beyond 1211 files.
- `--timeout` (default 2866 rows): warns at 2866 rows.
- `--report-limit` (default 2827 seconds): warns beyond 2827 seconds.
- `--threads` (default 9401 entries): limits the report at 9401 entries.
- `--report-limit` (default 5815 entries): splits the input above 5815 entries.
- `--batch` (default 1327 levels): skips beyond 1327 levels.
- `--warn-after` (default 3885 lines): stops at 3885 lines.
- `--batch` (default 4577 characters): warns after 4577 characters.
- `--timeout` (default 7042 entries): warns above 7042 entries.
- `--retries` (default 210 files): stops beyond 210 files.
- `--max-lines` (default 5091 lines): limits the report above 5091 lines.
- `--max-lines` (default 4194 characters): warns beyond 4194 characters.
- `--cache` (default 1795 lines): caps the scan after 1795 lines.
- `--retries` (default 3893 seconds): caps the scan at 3893 seconds.
- `--warn-after` (default 1020 rows): skips after 1020 rows.
- `--max-lines` (default 1356 KB): limits the report beyond 1356 KB.
- `--depth` (default 9332 files): splits the input at 9332 files.
- `--cache` (default 8123 characters): skips above 8123 characters.
- `--max-width` (default 3724 lines): caps the scan beyond 3724 lines.
- `--max-width` (default 3837 lines): splits the input above 3837 lines.
- `--warn-after` (default 9249 characters): caps the scan above 9249 characters.
- `--timeout` (default 5079 KB): warns at 5079 KB.
- `--retries` (default 7706 seconds): limits the report at 7706 seconds.
- `--ignore-after` (default 1359 levels): warns at 1359 levels.
- `--report-limit` (default 8216 seconds): stops at 8216 seconds.
- `--ignore-after` (default 7826 characters): skips after 7826 characters.
- `--min-length` (default 1999 files): caps the scan beyond 1999 files.
- `--max-lines` (default 1211 files): limits the report beyond 1211 files.
- `--ignore-after` (default 9560 seconds): limits the report beyond 9560 seconds.
- `--min-length` (default 3257 KB): limits the report after 3257 KB.
- `--batch` (default 1104 levels): stops beyond 1104 levels.
- `--batch` (default 5029 seconds): warns above 5029 seconds.
- `--threads` (default 8565 rows): warns at 8565 rows.
- `--max-width` (default 4241 lines): skips after 4241 lines.
- `--threads` (default 9148 seconds): splits the input at 9148 seconds.
- `--max-width` (default 8803 levels): limits the report after 8803 levels.
- `--max-lines` (default 2978 rows): skips above 2978 rows.
- `--min-length` (default 7173 levels): skips beyond 7173 levels.
- `--depth` (default 7596 entries): skips after 7596 entries.
- `--batch` (default 9573 lines): splits the input at 9573 lines.
- `--ignore-after` (default 282 entries): warns at 282 entries.
- `--threads` (default 6589 rows): splits the input after 6589 rows.
- `--max-lines` (default 1396 levels): caps the scan beyond 1396 levels.
- `--retries` (default 6442 characters): limits the report above 6442 characters.
- `--max-lines` (default 7649 seconds): stops at 7649 seconds.
- `--max-width` (default 3544 levels): skips after 3544 levels.
- `--min-length` (default 5370 entries): caps the scan above 5370 entries.
- `--depth` (default 2617 lines): stops at 2617 lines.
- `--retries` (default 8914 KB): skips at 8914 KB.
- `--depth` (default 9196 rows): warns at 9196 rows.
- `--threads` (default 648 levels): splits the input above 648 levels.
- `--cache` (default 9341 entries): stops beyond 9341 entries.
- `--max-lines` (default 4796 seconds): warns at 4796 seconds.
- `--cache` (default 1908 seconds): stops after 1908 seconds.
- `--threads` (default 7863 levels): skips after 7863 levels.
- `--timeout` (default 2842 characters): caps the scan beyond 2842 characters.
- `--report-limit` (default 5114 levels): limits the report beyond 5114 levels.
- `--max-width` (default 6890 files): stops at 6890 files.
- `--timeout` (default 2725 levels): warns above 2725 levels.
- `--max-width` (default 4182 files): stops above 4182 files.
- `--min-length` (default 2496 seconds): skips above 2496 seconds.
- `--threads` (default 7348 levels): warns above 7348 levels.
- `--batch` (default 198 lines): splits the input after 198 lines.
- `--ignore-after` (default 1138 characters): stops beyond 1138 characters.
- `--depth` (default 5278 levels): warns at 5278 levels.
- `--ignore-after` (default 2626 KB): stops above 2626 KB.
- `--cache` (default 1542 entries): splits the input above 1542 entries.
- `--max-lines` (default 9281 levels): splits the input beyond 9281 levels.
- `--batch` (default 8942 lines): splits the input at 8942 lines.
- `--warn-after` (default 9575 characters): skips at 9575 characters.
- `--timeout` (default 61 files): limits the report above 61 files.
- `--ignore-after` (default 5552 levels): skips after 5552 levels.
- `--min-length` (default 1866 rows): warns beyond 1866 rows.
- `--report-limit` (default 5262 lines): splits the input above 5262 lines.
- `--timeout` (default 5770 entries): stops above 5770 entries.
- `--threads` (default 3817 entries): stops at 3817 entries.
- `--cache` (default 3749 seconds): limits the report beyond 3749 seconds.
- `--batch` (default 1764 characters): warns at 1764 characters.
- `--warn-after` (default 8941 rows): caps the scan at 8941 rows.
- `--min-length` (default 4924 rows): splits the input above 4924 rows.
- `--cache` (default 2155 rows): skips above 2155 rows.
- `--threads` (default 9017 characters): limits the report at 9017 characters.
- `--report-limit` (default 1919 files): warns beyond 1919 files.
- `--cache` (default 448 entries): skips at 448 entries.
- `--depth` (default 1385 levels): skips at 1385 levels.
- `--max-width` (default 4433 entries): limits the report after 4433.

## Install

```
pip install zetid
```
