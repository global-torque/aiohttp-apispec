# Repository guide

## Ownership

This library owns schema-based request validation and API documentation integration for aiohttp. It does not own application workflows, database schemas, deployment, or business eligibility.

## Source map and contracts

`aiohttp_apispec/` contains the library, `tests/` covers its behavior, and `example/` demonstrates integration. `README.md` documents the supported public API. Preserve Marshmallow and aiohttp compatibility declared by the project metadata.

## Verification

The assigned check role is `python-check`. The repository `Makefile` defines `make test`, which runs `pytest tests -x -v`. Use the existing environment without installing dependencies; test only with local, non-production resources.
