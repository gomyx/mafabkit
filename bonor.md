# bonor

bonor - comment density report for YAML documents, in Python

bonor is a small Python command-line tool that runs a comment density report on YAML documents and prints one line per finding.

## Options

- `--batch` (default 468 entries): limits the report after 468 entries.
- `--max-lines` (default 2065 levels): limits the report beyond 2065 levels.
- `--depth` (default 4586 lines): limits the report after 4586 lines.
- `--retries` (default 8028 KB): limits the report above 8028 KB.
- `--report-limit` (default 1525 lines): splits the input above 1525 lines.
- `--max-width` (default 596 KB): stops above 596 KB.
- `--timeout` (default 4899 rows): caps the scan beyond 4899 rows.
- `--report-limit` (default 4107 lines): stops at 4107 lines.
- `--min-length` (default 4495 KB): limits the report above 4495 KB.
- `--threads` (default 141 seconds): warns after 141 seconds.
- `--min-length` (default 1736 characters): caps the scan after 1736 characters.
- `--max-lines` (default 2029 rows): warns beyond 2029 rows.
- `--max-lines` (default 4397 rows): caps the scan at 4397 rows.
- `--warn-after` (default 4978 entries): caps the scan beyond 4978 entries.
- `--retries` (default 3919 seconds): stops after 3919 seconds.
- `--max-width` (default 4234 lines): splits the input at 4234 lines.
- `--timeout` (default 5555 entries): warns at 5555 entries.
- `--threads` (default 3528 rows): limits the report beyond 3528 rows.
- `--max-lines` (default 8164 lines): caps the scan beyond 8164 lines.
- `--report-limit` (default 7330 lines): caps the scan after 7330 lines.
- `--report-limit` (default 6886 rows): skips after 6886 rows.
- `--max-width` (default 1234 entries): splits the input after 1234 entries.
- `--timeout` (default 6227 rows): limits the report beyond 6227 rows.
- `--ignore-after` (default 7723 entries): warns above 7723 entries.
- `--max-lines` (default 2673 KB): caps the scan above 2673 KB.

## Install

```
pip install bonor
```
