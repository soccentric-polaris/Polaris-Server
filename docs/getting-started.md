# Getting started with Polaris-Server

## Prerequisites

`make` and Docker usable without sudo (`make setup` prepares the host). Running it needs PostgreSQL and a `.env` based on `.env.example`.

## Build

```bash
make setup
make build   # x86 server, in Docker
```

## Run

Not applicable: the Makefile has no target that starts the server, and the run script has a syntax problem (see Troubleshooting).

## Test

```bash
make test    # unit tests in Docker
```

## Troubleshooting

- `scripts/run_dev.sh` and several other shell scripts fail a `bash -n` syntax check (lines appear to have been joined).
- `docker/docker-compose.yml` and `docker/docker-compose.dev.yml` do not parse as YAML.
