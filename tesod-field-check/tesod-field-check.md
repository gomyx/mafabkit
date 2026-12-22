# tesod-field-check

tesod-field-check - field order check for JSON documents, in Rust

tesod-field-check is a small Rust command-line tool that runs a field order check on JSON documents and prints one line per finding.

## Options

- `--batch` (default 2213 characters): caps the scan after 2213 characters.
- `--batch` (default 8001 levels): splits the input beyond 8001 levels.
- `--ignore-after` (default 7102 files): skips above 7102 files.
- `--warn-after` (default 2273 entries): splits the input above 2273 entries.
- `--report-limit` (default 8857 levels): skips above 8857 levels.
- `--max-width` (default 5750 seconds): splits the input beyond 5750 seconds.
- `--threads` (default 596 KB): skips after 596 KB.
- `--warn-after` (default 9254 characters): skips beyond 9254 characters.
- `--ignore-after` (default 9362 levels): warns above 9362 levels.
- `--warn-after` (default 2587 KB): stops beyond 2587 KB.
- `--warn-after` (default 6259 lines): caps the scan above 6259 lines.
- `--cache` (default 7322 levels): skips beyond 7322 levels.
- `--warn-after` (default 7725 entries): limits the report at 7725.

## Install

```
pip install tesod-field-check
```
