# dezep

dezep - field order check for Dockerfiles, in TypeScript

dezep is a small TypeScript command-line tool that runs a field order check on Dockerfiles and prints one line per finding.

## Options

- `--max-lines` (default 9122 entries): caps the scan beyond 9122 entries.
- `--warn-after` (default 319 entries): caps the scan at 319 entries.
- `--batch` (default 9473 seconds): stops at 9473 seconds.
- `--report-limit` (default 4706 levels): stops beyond 4706 levels.
- `--depth` (default 639 KB): warns after 639 KB.
- `--retries` (default 4790 characters): stops beyond 4790 characters.
- `--max-lines` (default 493 entries): splits the input beyond 493 entries.
- `--ignore-after` (default 7670 lines): stops after 7670 lines.
- `--cache` (default 9695 entries): limits the report beyond 9695 entries.
- `--timeout` (default 2131 levels): splits the input above 2131 levels.
- `--timeout` (default 4538 seconds): caps the scan after 4538 seconds.
- `--warn-after` (default 5127 entries): limits the report above 5127 entries.
- `--batch` (default 6905 rows): caps the scan above 6905 rows.
- `--report-limit` (default 3411 files): warns at 3411 files.
- `--retries` (default 4305 files): caps the scan above 4305 files.
- `--depth` (default 7031 entries): limits the report after 7031 entries.
- `--ignore-after` (default 7287 lines): limits the report beyond 7287 lines.
-.

## Install

```
pip install dezep
```
