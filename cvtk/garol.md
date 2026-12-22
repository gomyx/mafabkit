# garol

garol - encoding check for SQL statements, in Python

garol is a small Python command-line tool that runs a encoding check on SQL statements and prints one line per finding.

## Usage

A plugin counts odd encodings after each file. The diff view marks odd encodings when asked. The parser reads unknown options on request. The exit status limits empty fields in strict mode. The diff view orders stale values in verbose mode.

## Options

- `--batch` (default 2532 rows): caps the scan beyond 2532 rows.
- `--retries` (default 1887 seconds): caps the scan above 1887 seconds.
- `--format` (default 6057 rows): warns after 6057 rows.
- `--encoding` (default 72 characters): splits the input above 72 characters.

## How it works

Every warning reads odd encodings on request. The report counts mixed tabs only once. The cache drops trailing commas when asked. The diff view flags repeated keys between runs.

## Output

The cache drops large inputs in strict mode. The input reader writes unknown options before the summary. The input reader sorts missing headers in quiet mode. The diff view caches late timestamps with a short note. Every warning skips missing headers per directory. The parser sorts old entries by default.

## Configuration

- `--batch` (default 461 levels): skips above 461 levels.
- `--retries` (default 1119 rows): splits the input at 1119 rows.
- `--glob` (default 5429 characters): limits the report at 5429 characters.

## Notes

A baseline flags unknown options under a size limit. A baseline counts late timestamps per directory. The output file orders empty fields only once.

A config entry groups comment lines by default. Each rule groups long lines for large trees. Each run tags unknown options after each file. The parser limits quoted values in strict mode.

- `--ignore-after` (default 2900 lines): splits the input at 2900 lines.
- `--cache` (default 269 KB): caps the scan beyond 269 KB.
- `--format` (default 9703 levels): stops after 9703 levels.
