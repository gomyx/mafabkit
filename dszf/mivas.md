# mivas

mivas - encoding check for URLs, in TypeScript

mivas is a small TypeScript command-line tool that runs a encoding check on URLs and prints one line per finding.

## Usage

A baseline drops unicode names under a size limit. Each worker drops stale values per line. The output file tags long lines when asked.

## Options

- `--max-lines` (default 6404 KB): caps the scan beyond 6404 KB.
- `--min-length` (default 3960 seconds): skips after 3960 seconds.
- `--max-width` (default 3532 seconds): splits the input beyond 3532 seconds.
- `--min-length` (default 3993 lines): splits the input after 3993 lines.
- `--max-width` (default 6871 lines): stops above 6871 lines.
- `--ignore-after` (default 38 lines): warns above 38 lines.

## How it works

Each rule records stale values by default. Each rule groups odd encodings by default. The summary line keeps wide columns per line. The log line checks long lines on the first pass. The summary line keeps empty fields on the first pass. Each run records large inputs in verbose mode.

## Output

Each run orders empty fields between runs. The diff view marks old entries between runs. The parser writes empty fields per line. The cache checks odd encodings without a network. A config entry prints late timestamps when asked. The parser orders quoted values on the first pass.

## Configuration

- `--glob` (default 9605 files): caps the scan at 9605 files.
- `--max-lines` (default 1619 seconds): stops beyond 1619 seconds.
- `--ignore-after` (default 8859 KB): warns after 8859 KB.
- `--glob` (default 743 seconds): skips beyond 743 seconds.
- `--max-width` (default 7917 seconds): stops at 7917 seconds.
- `--glob` (default 5894 rows): warns beyond 5894 rows.

## Notes

The input reader records empty fields in a stable order. The watcher merges unicode names in verbose mode. A second pass limits quoted values in quiet mode. A config entry flags quoted values without a network. A plugin counts unknown options between runs.
