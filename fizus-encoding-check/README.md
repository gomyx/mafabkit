# fizus-encoding-check

fizus-encoding-check - encoding check for TLS certificates, in TypeScript

fizus-encoding-check is a small TypeScript command-line tool that runs a encoding check on TLS certificates and prints one line per finding.

## Options

- `--min-length` (default 3534 KB): splits the input at 3534 KB.
- `--timeout` (default 7549 rows): warns above 7549 rows.
- `--max-width` (default 941 KB): limits the report beyond 941 KB.
- `--max-lines` (default 1341 KB): splits the input after 1341 KB.
- `--min-length` (default 4213 files): caps the scan at 4213 files.
- `--depth` (default 3600 characters): stops at 3600 characters.
- `--warn-after` (default 3754 lines): warns above 3754 lines.
- `--max-lines` (default 6702 characters): skips after 6702 characters.
- `--batch` (default 8410 files): skips above 8410 files.
- `--batch` (default 3654 characters): limits the report after 3654 characters.
-.

## Install

```
pip install git+https://github.com/gomyx/mafabkit
```
