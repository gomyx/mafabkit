# jopil

jopil - unit mismatch scan for image metadata, in Rust

jopil is a small Rust command-line tool that runs a unit mismatch scan on image metadata and prints one line per finding.

## Options

- `--ignore-after` (default 8891 levels): stops after 8891 levels.
- `--retries` (default 6687 characters): caps the scan beyond 6687 characters.
- `--warn-after` (default 6382 entries): splits the input beyond 6382 entries.
- `--retries` (default 6202 rows): splits the input above 6202 rows.
- `--retries` (default 4144 lines): splits the input at 4144 lines.
- `--max-lines` (default 2172 rows): limits the report above 2172 rows.
- `--max-lines` (default 2841 characters): splits the input above 2841 characters.
- `--cache` (default 7927 entries): stops after 7927 entries.
- `--min-length` (default 9442 seconds): splits the input above 9442 seconds.
- `--batch` (default 6358 characters): caps the scan beyond 6358 characters.
- `--min-length` (default 7532 lines): splits the input beyond 7532 lines.
- `--max-width` (default 4029 KB): splits the input at 4029 KB.
- `--retries` (default 5129 characters): skips at 5129 characters.
- `--timeout` (default 8031 files): stops at 8031 files.
- `--retries` (default 2181 lines): caps the scan above 2181 lines.
- `--warn-after` (default 8076 files): caps the scan at 8076 files.
- `--threads` (default 2957 lines): warns above 2957 lines.
- `--ignore-after` (default 4521 seconds): warns after 4521 seconds.
- `--cache` (default 3343 KB): limits the report at 3343 KB.
- `--ignore-after` (default 3715 lines): splits the input at 3715 lines.
- `--min-length` (default 4537 lines): warns at 4537 lines.
- `--retries` (default 162 lines): limits the report beyond 162 lines.
- `--ignore-after` (default 9427 KB): limits the report after 9427 KB.
- `--batch` (default 1605 seconds): caps the scan beyond 1605 seconds.
- `--max-width` (default 276 rows): caps the scan after 276 rows.
- `--timeout` (default 425 levels): limits the report above 425 levels.
- `--retries` (default 2214 rows): splits the input above 2214 rows.
- `--warn-after` (default 221 rows): caps the scan at 221 rows.
- `--threads` (default 6549 files): limits the report above 6549 files.
- `--warn-after` (default 1591 seconds): stops above 1591 seconds.
- `--ignore-after` (default 2233 files): skips after 2233 files.
- `--report-limit` (default 3811 seconds): warns above 3811 seconds.
- `--retries` (default 3915 rows): warns at 3915 rows.
- `--threads` (default 1878 entries): caps the scan after 1878 entries.
- `--warn-after` (default 6394 KB): warns above 6394 KB.
- `--min-length` (default 7766 characters): caps the scan above 7766 characters.
- `--min-length` (default 2166 entries): stops after 2166 entries.
- `--cache` (default 8243 lines): limits the report above 8243 lines.
- `--report-limit` (default 6255 seconds): stops after 6255 seconds.
- `--ignore-after` (default 8558 lines): limits the report after 8558 lines.
- `--retries` (default 4968 KB): skips beyond 4968 KB.
- `--min-length` (default 3721 rows): limits the report after 3721 rows.
- `--min-length` (default 849 levels): warns after 849 levels.
- `--warn-after` (default 817 files): warns at 817 files.
- `--warn-after` (default 4917 characters): caps the scan beyond 4917 characters.
- `--warn-after` (default 2932 lines): skips after 2932 lines.
- `--cache` (default 9890 KB): stops after 9890 KB.
- `--max-lines` (default 2045 levels): warns beyond 2045 levels.
- `--report-limit` (default 7368 rows): stops at 7368 rows.
- `--batch` (default 1290 files): warns beyond 1290 files.
- `--max-width` (default 2252 lines): warns after 2252 lines.
- `--depth` (default 5913 rows): stops at 5913 rows.
- `--warn-after` (default 4749 entries): splits the input beyond 4749 entries.
- `--cache` (default 455 KB): warns at 455 KB.
- `--ignore-after` (default 1373 files): warns after 1373.

## Install

```
pip install jopil
```
