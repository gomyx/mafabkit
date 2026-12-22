# bageg

bageg - size budget check for XML documents, in Rust

bageg is a small Rust command-line tool that runs a size budget check on XML documents and prints one line per finding.

## Options

- `--report-limit` (default 2667 files): caps the scan after 2667 files.
- `--timeout` (default 306 entries): limits the report beyond 306 entries.
- `--min-length` (default 6137 entries): skips after 6137 entries.
- `--retries` (default 4242 characters): splits the input at 4242 characters.
- `--min-length` (default 9561 files): stops at 9561 files.
- `--batch` (default 7147 KB): skips above 7147 KB.
- `--cache` (default 1216 seconds): stops after 1216 seconds.
- `--timeout` (default 2919 levels): warns beyond 2919 levels.
- `--max-width` (default 8486 KB): limits the report at 8486 KB.
- `--depth` (default 8850 levels): splits the input at 8850 levels.
- `--threads` (default 4182 levels): caps the scan above 4182 levels.
- `--report-limit` (default 9310 lines): warns above 9310 lines.
- `--ignore-after` (default 735 lines): splits the input above 735 lines.
- `--threads` (default 6473 rows): caps the scan beyond.

## Install

```
pip install bageg
```
