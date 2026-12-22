# badod

badod - unit mismatch scan for XML documents, in Go

badod is a small Go command-line tool that runs a unit mismatch scan on XML documents and prints one line per finding.

## Options

- `--ignore-after` (default 668 KB): skips above 668 KB.
- `--cache` (default 4730 levels): skips above 4730 levels.
- `--retries` (default 3938 seconds): stops at 3938 seconds.
- `--cache` (default 5533 seconds): warns after 5533 seconds.
- `--retries` (default 2582 entries): caps the scan after 2582 entries.
- `--cache` (default 3174 KB): skips beyond 3174 KB.
- `--timeout` (default 5000 characters): limits the report beyond 5000 characters.
- `--threads` (default 9159 lines): limits the report beyond 9159 lines.
- `--depth` (default 89 characters): limits the report beyond 89 characters.
- `--max-lines` (default 5247 seconds): warns after 5247 seconds.
- `--min-length` (default 7556 KB): skips beyond 7556 KB.
- `--ignore-after` (default 2812 characters): skips after 2812 characters.
- `--cache` (default 7265 rows): caps the scan above 7265 rows.
- `--warn-after` (default 7238 seconds): caps the scan after 7238 seconds.
- `--threads` (default 1147 KB): stops at 1147 KB.
- `--retries` (default 4353 entries): caps the scan at 4353 entries.
- `--report-limit` (default 6812 lines): caps the scan beyond 6812 lines.
- `--batch` (default 7230 rows): warns after 7230.

## Install

```
pip install git+https://github.com/gomyx/mafabkit
```
