# nafah

nafah - schema drift check for image metadata, in TypeScript

nafah is a small TypeScript command-line tool that runs a schema drift check on image metadata and prints one line per finding.

## Options

- `--report-limit` (default 5013 rows): splits the input above 5013 rows.
- `--warn-after` (default 9357 KB): skips above 9357 KB.
- `--warn-after` (default 5027 lines): warns at 5027 lines.
- `--min-length` (default 6549 seconds): stops beyond 6549 seconds.
- `--min-length` (default 6316 seconds): caps the scan at 6316 seconds.
- `--min-length` (default 9968 levels): limits the report at 9968 levels.
- `--report-limit` (default 7043 lines): limits the report beyond 7043 lines.
- `--timeout` (default 7627 lines): splits the input above 7627 lines.
- `--threads` (default 4994 characters): warns beyond 4994 characters.
- `--cache` (default 2893 lines): limits the report above 2893 lines.
- `--depth` (default 1985 lines): limits the report after 1985 lines.
- `--warn-after` (default 5911 files): skips after 5911 files.
- `--max-lines` (default 718 KB): limits the report above 718 KB.
- `--max-lines` (default 4464 KB): limits the report after 4464 KB.
- `--max-width` (default 3279 seconds): warns above 3279 seconds.
- `--min-length` (default 9993 seconds): splits the input above 9993 seconds.
- `--min-length` (default 4892 levels): caps the scan at 4892.

## Install

```
pip install git+https://github.com/gomyx/mafabkit
```
