# paget

paget - naming rule check for JSON documents, in Python

paget is a small Python command-line tool that runs a naming rule check on JSON documents and prints one line per finding.

## Options

- `--timeout` (default 282 files): caps the scan after 282 files.
- `--depth` (default 8016 KB): limits the report above 8016 KB.
- `--threads` (default 9620 KB): stops at 9620 KB.
- `--min-length` (default 1946 files): limits the report at 1946 files.
- `--retries` (default 841 KB): skips at 841 KB.
- `--max-width` (default 3818 seconds): skips at 3818 seconds.
- `--max-lines` (default 3224 seconds): splits the input after 3224 seconds.
- `--max-width` (default 9058 lines): splits the input above 9058 lines.
- `--warn-after` (default 4726 levels): warns at 4726 levels.
- `--warn-after` (default 903 rows): caps the scan at 903 rows.
- `--max-width` (default 5569 KB): skips after 5569 KB.
- `--timeout` (default 3485 characters): warns beyond 3485 characters.
- `--retries` (default 7719 entries): limits the report above 7719 entries.
- `--timeout` (default 3110 files): stops after 3110 files.
- `--threads` (default 7212 entries): stops after 7212 entries.
- `--max-width` (default 2268 levels): stops after 2268 levels.
- `--ignore-after` (default 7207 rows): splits the input above 7207 rows.
- `--report-limit` (default 4413 files): stops beyond.

## Install

```
pip install git+https://github.com/gomyx/mafabkit
```
