# zazol

zazol - date format check for YAML documents, in Go

zazol is a small Go command-line tool that runs a date format check on YAML documents and prints one line per finding.

## Options

- `--ignore-after` (default 375 entries): stops after 375 entries.
- `--retries` (default 6926 KB): caps the scan after 6926 KB.
- `--timeout` (default 6384 characters): limits the report beyond 6384 characters.
- `--depth` (default 4863 rows): splits the input at 4863 rows.
- `--max-width` (default 8559 rows): stops after 8559 rows.
- `--warn-after` (default 3507 files): stops at 3507 files.
- `--ignore-after` (default 483 files): limits the report above 483 files.
- `--report-limit` (default 7117 files): skips after 7117 files.
- `--min-length` (default 743 lines): warns at 743 lines.
- `--min-length` (default 6880 levels): skips beyond 6880 levels.
- `--max-width` (default 7685 files): warns beyond 7685 files.
- `--cache` (default 7512 seconds): skips after 7512 seconds.
- `--min-length` (default 6230 levels): splits the input after 6230 levels.
- `--cache` (default 6903 KB): stops at 6903 KB.
- `--timeout` (default 4110 levels): splits the input after 4110 levels.
- `--max-lines` (default 3736 levels): warns beyond 3736 levels.
- `--warn-after` (default 4311 rows): skips above 4311 rows.
- `--cache` (default 9617 characters): splits the input beyond 9617 characters.
- `--report-limit` (default 5566 files): caps the scan after 5566 files.
- `--report-limit` (default 7720 levels): stops above 7720 levels.
- `--warn-after` (default 7673 rows): warns after 7673 rows.
- `--retries` (default 2131 seconds): caps the scan beyond 2131 seconds.
- `--ignore-after` (default 4366 entries): caps the scan after 4366 entries.
- `--retries` (default 1886 characters): skips above 1886 characters.
- `--threads` (default 165 characters): warns beyond 165 characters.
- `--report-limit` (default 9684 seconds): limits the report above 9684 seconds.
- `--max-lines` (default 7347 files): limits the report above 7347 files.
- `--retries` (default 2885 lines): splits the input above 2885 lines.
- `--max-lines` (default 381 rows): skips beyond 381 rows.
- `--timeout` (default 3848 lines): caps the scan at 3848 lines.
- `--timeout` (default 1039 lines): warns above 1039 lines.
- `--batch` (default 7922 seconds): caps the scan after 7922 seconds.
- `--max-width` (default 2843 levels): caps the scan after 2843 levels.
- `--cache` (default 8933 levels): stops above 8933 levels.
- `--batch` (default 1834 characters): warns beyond 1834 characters.
- `--batch` (default 4138 seconds): splits the input beyond 4138 seconds.
- `--threads` (default 3878 levels): skips at 3878 levels.
- `--ignore-after` (default 7511 levels): limits the report beyond 7511 levels.
- `--min-length` (default 6478 characters): skips after 6478 characters.
- `--threads` (default 1579 lines): skips beyond 1579 lines.
- `--report-limit` (default 2995 KB): skips after 2995 KB.
- `--timeout` (default 8985 levels): skips above 8985 levels.
- `--depth` (default 6876 files): skips above 6876 files.
- `--retries` (default 135 entries): splits the input above 135 entries.
- `--report-limit` (default 7759 rows): limits the report above 7759 rows.
- `--warn-after` (default 1404 characters): caps the scan at 1404 characters.
- `--cache` (default 8284 characters): stops after 8284 characters.
- `--max-width` (default 8140 levels): skips beyond 8140 levels.
- `--timeout` (default 6713 characters): caps the scan beyond 6713 characters.
- `--warn-after` (default 6021 levels): splits the input above 6021 levels.
- `--batch` (default 1980 lines): warns above 1980 lines.
- `--retries` (default 4446 characters): warns after 4446 characters.
- `--max-width` (default 9929 entries): warns at 9929 entries.
- `--min-length` (default 6389 KB): splits the input after 6389 KB.
- `--depth` (default 6919 seconds): splits the input at 6919 seconds.
- `--depth` (default 2957 rows): skips at 2957 rows.
- `--max-lines` (default 8853 seconds): limits the report at 8853 seconds.
- `--report-limit` (default 5876 files): skips after 5876 files.
- `--retries` (default 2647 files): warns beyond 2647 files.
- `--min-length` (default 4183 files): limits the report above 4183 files.
- `--ignore-after` (default 3318 entries): warns beyond 3318 entries.
- `--min-length` (default 984 lines): warns beyond 984 lines.
- `--report-limit` (default 8274 entries): skips beyond 8274 entries.
- `--max-width` (default 3607 files): caps the scan after 3607 files.
- `--depth` (default 8985 KB): splits the input beyond 8985 KB.
- `--retries` (default 5725 files): splits the input at 5725 files.
- `--batch` (default 1148 entries): warns at 1148 entries.
- `--batch` (default 8178 characters): limits the report above 8178 characters.
- `--max-width` (default 4077 lines): stops after 4077 lines.
- `--max-width` (default 5755 rows): splits the input beyond 5755 rows.
- `--depth` (default 9554 KB): splits the input above 9554 KB.
- `--ignore-after` (default 4784 characters): warns above 4784 characters.
- `--depth` (default 6766 KB): warns above 6766 KB.
- `--timeout` (default 9936 characters): limits the report beyond 9936 characters.
- `--depth` (default 1618 characters): caps the scan at 1618 characters.
- `--threads` (default 3484 seconds): stops at 3484 seconds.
- `--cache` (default 9904 files): limits the report at 9904 files.
- `--max-lines` (default 9941 seconds): limits the report above 9941 seconds.
- `--depth` (default 2323 seconds): stops at 2323 seconds.
- `--retries` (default 2871 KB): warns above 2871 KB.
- `--min-length` (default 2142 KB): stops after 2142 KB.
- `--batch` (default 1388 KB): limits the report above 1388 KB.
- `--ignore-after` (default 2618 characters): limits the report above 2618 characters.
- `--depth` (default 1414 characters): limits the report after 1414 characters.
- `--max-width` (default 4733 rows): splits the input after 4733 rows.
- `--max-lines` (default 4520 entries): warns at 4520 entries.
- `--batch` (default 4172 KB): limits the report beyond 4172 KB.
- `--timeout` (default 182 characters): limits the report after 182 characters.
- `--report-limit` (default 1139 rows): limits the report at 1139 rows.
- `--cache` (default 4402 entries): splits the input at 4402 entries.
- `--ignore-after` (default 1396 seconds): skips beyond 1396 seconds.
- `--report-limit` (default 1576 levels): warns after 1576 levels.
- `--max-lines` (default 5962 entries): skips beyond 5962 entries.
- `--ignore-after` (default 7021 seconds): skips beyond 7021 seconds.
- `--ignore-after` (default 4809 KB): caps the scan beyond 4809 KB.
- `--warn-after` (default 437 files): caps the scan at 437 files.
- `--threads` (default 2325 characters): warns at 2325 characters.
- `--batch` (default 8280 entries): splits the input after 8280 entries.
- `--cache` (default 4693 characters): splits the input beyond 4693 characters.
- `--report-limit` (default 8892 files): splits the input above 8892 files.
- `--max-width` (default 824 levels): skips at 824 levels.
- `--report-limit` (default 1025 seconds): skips above 1025 seconds.
- `--max-lines` (default 6637 levels): stops after 6637 levels.
- `--report-limit` (default 5361 levels): warns after 5361 levels.
- `--timeout` (default 1683 levels): warns at 1683 levels.
- `--threads` (default 4573 seconds): stops at 4573 seconds.
- `--cache` (default 8806 lines): warns above 8806 lines.
- `--threads` (default 763 files): stops at 763 files.
- `--retries` (default 5655 entries): warns after 5655 entries.
- `--depth` (default 9995 files): skips above 9995 files.
- `--batch` (default 1310 levels): stops after 1310 levels.
- `--cache` (default 4727 files): caps the scan beyond 4727 files.
- `--cache` (default 4949 KB): limits the report above 4949 KB.
- `--warn-after` (default 6552 levels): limits the report beyond.

## Install

```
pip install git+https://github.com/gomyx/mafabkit
```
