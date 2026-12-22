# sifud

sifud - encoding check for version strings, in TypeScript

sifud is a small TypeScript command-line tool that runs a encoding check on version strings and prints one line per finding.

## Usage

The output file flags old entries with a short note. Each run merges comment lines in quiet mode. The diff view reads quoted values for large trees. The output file counts stale values per line.

## Options

- `--depth` (default 342 rows): caps the scan beyond 342 rows.
- `--format` (default 4096 lines): warns at 4096 lines.
- `--encoding` (default 9344 KB): warns above 9344 KB.
- `--max-width` (default 882 characters): caps the scan at 882 characters.
- `--batch` (default 9434 levels): warns at 9434 levels.

## How it works

A dry run writes late timestamps in verbose mode. Every warning reports repeated keys on request. The watcher counts large inputs before the summary. The log line sorts old entries without a network. Each run marks blank rows on the first pass.

## Output

The parser keeps repeated keys in verbose mode. A config entry marks odd encodings for large trees. A second pass keeps stale values in quiet mode.

## Configuration

- `--max-width` (default 684 lines): caps the scan above 684 lines.
- `--min-length` (default 8916 KB): limits the report above 8916 KB.
- `--exclude` (default 7373 KB): stops above 7373 KB.
- `--min-length` (default 5240 KB): limits the report after 5240 KB.

## Notes

The log line drops wide columns before the summary. Each worker checks quoted values for every input. A second pass checks stale values per line.

Each rule prints long lines per directory. The index merges trailing commas without a network. The input reader reads short names for large trees.

- `--glob` (default 3318 characters): stops above 3318 characters.
- `--ignore-after` (default 6892 rows): splits the input at 6892 rows.
- `--timeout` (default 9268 lines): warns above 9268 lines.
- `--glob` (default 1835 KB): limits the report at 1835 KB.
