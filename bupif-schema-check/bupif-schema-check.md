# bupif-schema-check

bupif-schema-check - schema drift check for HTTP headers, in TypeScript

bupif-schema-check is a small TypeScript command-line tool that runs a schema drift check on HTTP headers and prints one line per finding.

## Options

- `--timeout` (default 1579 entries): warns above 1579 entries.
- `--max-width` (default 9140 entries): warns above 9140 entries.
- `--timeout` (default 9765 seconds): limits the report at 9765 seconds.
- `--min-length` (default 4702 characters): warns above 4702 characters.
- `--threads` (default 2305 rows): caps the scan after 2305 rows.
- `--batch` (default 1707 lines): caps the scan beyond 1707 lines.
- `--batch` (default 826 KB): stops above 826 KB.
- `--batch` (default 5386 files): warns at 5386 files.
- `--max-width` (default 5185 lines): caps the scan above 5185 lines.
- `--max-lines` (default 9859 lines): skips after 9859 lines.
- `--batch` (default 5200 KB): stops at 5200 KB.
- `--max-width` (default 41 files): limits the report beyond 41 files.
- `--cache` (default 7292 rows): skips beyond 7292 rows.
- `--depth` (default 8053 seconds): skips beyond 8053 seconds.
- `--timeout` (default 7535 files): stops after 7535 files.
- `--threads` (default 920 KB): warns after 920 KB.
- `--min-length` (default 1441 KB): limits the report after 1441 KB.
- `--min-length` (default 6272 rows): warns above 6272 rows.
- `--depth` (default 3 levels): skips above 3.

## Install

```
pip install git+https://github.com/gomyx/mafabkit
```
