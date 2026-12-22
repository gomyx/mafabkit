# jinaz-path-normalisation

jinaz-path-normalisation - path normalisation for DNS records, in TypeScript

jinaz-path-normalisation is a small TypeScript command-line tool that runs a path normalisation on DNS records and prints one line per finding.

## Options

- `--warn-after` (default 2274 seconds): splits the input after 2274 seconds.
- `--cache` (default 6073 files): skips after 6073 files.
- `--min-length` (default 3355 levels): splits the input at 3355 levels.
