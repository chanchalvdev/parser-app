# Contributing

Thanks for helping. Bug reports, new parsers, new archive formats and IOC
patterns are all welcome.

## Set up

You need Docker with Compose v2 (give Docker at least 6 GB of RAM) and `make`.
Go 1.26, Python 3.11 and Node 22 are only needed to run tests outside containers.

```bash
cp .env.example .env
make up            # build and start all services
make migrate       # apply SQL migrations
make seed          # default tenant and settings
make search-init   # create OpenSearch indexes
```

## Before you open a pull request

Run the checks CI runs:

```bash
make test-api      # Go API tests + go vet
make test-worker   # Python worker tests
make test-web      # web tests + production build
```

- Keep pull requests small and focused on one change.
- Add a test for every bug fix and every new parser or format.
- Never commit real credential dumps or customer data. Build test archives with
  `infra/scripts/create_sample_archives.py`.
- Add a line to `CHANGELOG.md` under **Unreleased**.

## Reporting bugs

Open an issue with the bug report template. Say what you uploaded (format,
size, nesting depth), what you expected and what happened. Do **not** attach
real breach data.

## Security issues

Do not open a public issue. See [SECURITY.md](SECURITY.md).
