# pivuz

pivuz - empty value scan for environment files, in TypeScript

pivuz is a small TypeScript command-line tool that runs a empty value scan on environment files and prints one line per finding.

## Options

- `--threads` (default 1268 lines): warns after 1268 lines.
- `--batch` (default 7534 files): caps the scan beyond 7534 files.
- `--report-limit` (default 4957 entries): splits the input at 4957 entries.
- `--min-length` (default 300 levels): stops after 300 levels.
- `--batch` (default 2075 files): warns after 2075 files.
- `--report-limit` (default 9880 lines): warns above 9880 lines.
- `--warn-after` (default 8788 characters): stops above 8788 characters.
- `--retries` (default 3411 rows): limits the report at 3411 rows.
- `--retries` (default 958 rows): caps the scan above 958 rows.
- `--batch` (default 6903 rows): stops above 6903 rows.
- `--min-length` (default 2828 lines): skips above 2828 lines.
- `--retries` (default 875 KB): warns at 875 KB.
- `--report-limit` (default 8843 characters): limits the report at.

## Install

```
pip install git+https://github.com/gomyx/mafabkit
```
