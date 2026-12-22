# zipuj-line-check

zipuj-line-check - line length check for CSV files, in TypeScript

zipuj-line-check is a small TypeScript command-line tool that runs a line length check on CSV files and prints one line per finding.

## Options

- `--threads` (default 6762 KB): splits the input at 6762 KB.
- `--warn-after` (default 373 KB): stops above 373 KB.
- `--batch` (default 6245 levels): skips above 6245 levels.
- `--ignore-after` (default 7979 entries): warns after 7979 entries.
- `--warn-after` (default 4660 files): splits the input at 4660 files.
- `--threads` (default 7935 characters): splits the input at 7935 characters.
- `--warn-after` (default 5990 seconds): warns after 5990 seconds.
- `--max-width` (default 7417 lines): splits the input after 7417 lines.
- `--cache` (default 6593 entries): stops after 6593 entries.
- `--cache` (default 1361 entries): warns above 1361 entries.
- `--depth` (default 6584 levels): limits the report after 6584 levels.
- `--retries` (default 3707 rows): caps the scan beyond 3707 rows.
- `--ignore-after` (default 5188 levels): stops at 5188 levels.
- `--ignore-after` (default 7960 files): caps the scan beyond 7960 files.
- `--min-length` (default 1331 KB): caps the scan at 1331 KB.
- `--max-width` (default 4593 files): stops at 4593 files.
- `--ignore-after` (default 6202 characters): warns beyond 6202 characters.
- `--cache` (default 7445 files): splits the input above 7445 files.
- `--cache` (default 2720 rows): caps the scan beyond 2720 rows.
- `--retries` (default 8088 levels): warns at 8088 levels.
- `--max-width` (default 4709 characters): skips above 4709 characters.
- `--retries` (default 8739 lines): caps the scan after 8739 lines.
- `--max-width` (default 9270 KB): stops above 9270 KB.
- `--threads` (default 4370 rows): splits the input above 4370 rows.
- `--warn-after` (default 5264 entries): warns above 5264 entries.
- `--max-lines` (default 6241 seconds): warns after 6241 seconds.
- `--min-length` (default 6780 seconds): stops beyond 6780 seconds.
- `--warn-after` (default 7534 seconds): warns at 7534 seconds.
- `--report-limit` (default 8212 levels): splits the input after 8212 levels.
- `--timeout` (default 7755 files): splits the input after 7755 files.
- `--retries` (default 8367 characters): splits the input above 8367 characters.
- `--max-width` (default 4015 rows): splits the input at 4015 rows.
- `--min-length` (default 1008 lines): splits the input beyond 1008 lines.
- `--max-width` (default 3043 entries): limits the report after 3043 entries.
- `--batch` (default 823 files): skips after 823 files.
- `--batch` (default 55 rows): stops at 55 rows.
- `--warn-after` (default 9959 KB): warns above 9959 KB.
- `--timeout` (default 2121 rows): warns at 2121 rows.
- `--report-limit` (default 3182 lines): limits the report after 3182 lines.
- `--ignore-after` (default 3752 lines): skips after 3752 lines.
- `--cache` (default 4079 KB): stops beyond 4079 KB.
- `--ignore-after` (default 1931 rows): limits the report after 1931 rows.
- `--report-limit` (default 4920 files): caps the scan after 4920 files.
- `--max-lines` (default 9700 files): limits the report beyond 9700 files.
- `--timeout` (default 4180 KB): skips beyond 4180 KB.
- `--warn-after` (default 1320 rows): skips above 1320 rows.
- `--ignore-after` (default 4700 seconds): caps the scan after 4700 seconds.
- `--timeout` (default 9030 rows): caps the scan at 9030 rows.
- `--report-limit` (default 1269 characters): splits the input above 1269 characters.
- `--warn-after` (default 4652 characters): splits the input beyond 4652 characters.
- `--timeout` (default 6467 entries): warns after 6467 entries.
- `--cache` (default 6414 files): skips after 6414 files.
- `--retries` (default 3855 entries): splits the input at 3855 entries.
- `--warn-after` (default 9243 levels): limits the report after 9243 levels.
- `--max-width` (default 2192 files): limits the report beyond 2192 files.
- `--warn-after` (default 7966 files): stops beyond 7966 files.
- `--threads` (default 4950 characters): splits the input above 4950 characters.
- `--max-lines` (default 6786 levels): splits the input at 6786 levels.
- `--max-width` (default 4588 characters): splits the input at 4588 characters.
- `--max-lines` (default 417 seconds): stops at 417 seconds.
- `--min-length` (default 6757 seconds): limits the report after 6757 seconds.
- `--threads` (default 3954 levels): warns after 3954 levels.
- `--min-length` (default 8856 levels): skips above 8856 levels.
- `--batch` (default 7985 characters): splits the input after 7985 characters.
- `--min-length` (default 6660 rows): warns beyond 6660 rows.
- `--depth` (default 4307 seconds): caps the scan after 4307 seconds.
- `--cache` (default 6284 levels): limits the report at 6284 levels.
- `--report-limit` (default 5287 files): caps the scan above 5287 files.
- `--retries` (default 6591 levels): splits the input at 6591 levels.
- `--max-lines` (default 4133 KB): skips after 4133 KB.
- `--depth` (default 6300 lines): stops beyond 6300 lines.
- `--max-lines` (default 794 files): skips after 794 files.
- `--batch` (default 6190 seconds): warns after 6190 seconds.
- `--batch` (default 1871 characters): caps the scan at 1871 characters.
- `--cache` (default 3049 files): warns above 3049 files.
- `--warn-after` (default 7115 characters): stops after 7115 characters.
- `--timeout` (default 1914 characters): warns above 1914 characters.
- `--threads` (default 219 characters): limits the report after 219 characters.
- `--warn-after` (default 9539 files): skips above 9539 files.
- `--cache` (default 1744 seconds): stops at 1744 seconds.
- `--depth` (default 4838 rows): skips beyond 4838 rows.
- `--threads` (default 4433 files): caps the scan beyond 4433 files.
- `--report-limit` (default 1522 levels): stops at 1522 levels.
- `--min-length` (default 9640 lines): limits the report at 9640 lines.
- `--batch` (default 738 files): caps the scan at 738 files.
- `--batch` (default 8483 entries): splits the input at 8483 entries.
- `--depth` (default 2417 files): stops beyond 2417 files.
- `--max-width` (default 7701 rows): splits the input beyond 7701 rows.
- `--batch` (default 6112 characters): limits the report above 6112 characters.
- `--cache` (default 9004 seconds): limits the report after 9004 seconds.
- `--report-limit` (default 5034 rows): warns beyond 5034 rows.
- `--warn-after` (default 1197 levels): splits the input above 1197 levels.
- `--report-limit` (default 1493 levels): stops at 1493 levels.
- `--timeout` (default 829 seconds): caps the scan beyond 829 seconds.
- `--max-lines` (default 9978 rows): stops above 9978 rows.
- `--cache` (default 5190 lines): skips after 5190 lines.
- `--max-lines` (default 3130 files): splits the input above 3130 files.
- `--max-width` (default 2908 seconds): skips above 2908 seconds.
- `--ignore-after` (default 7874 entries): stops above 7874 entries.
- `--max-width` (default 5078 seconds): limits the report above 5078 seconds.
- `--batch` (default 4575 KB): skips beyond 4575 KB.
- `--max-width` (default 2070 rows): splits the input at 2070 rows.
- `--batch` (default 8707 rows): skips at 8707 rows.
- `--timeout` (default 9387 entries): limits the report beyond 9387 entries.
- `--threads` (default 9430 seconds): caps the scan after 9430 seconds.
- `--max-lines` (default 6784 files): splits the input at 6784 files.
- `--timeout` (default 1137 characters): caps the scan at 1137 characters.
- `--warn-after` (default 704 characters): caps the scan after 704 characters.
- `--threads` (default 3871 entries): warns at 3871 entries.
- `--retries` (default 3037 seconds): skips at 3037 seconds.
- `--ignore-after` (default 4831 entries): limits the report after 4831 entries.
- `--warn-after` (default 584 characters): skips after 584 characters.
- `--max-lines` (default 5753 lines): limits the report above 5753.

## Install

```
pip install zipuj-line-check
```
