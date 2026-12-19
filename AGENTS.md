# Repository guide

## Ownership

This library owns schema-based request validation and API documentation integration for aiohttp. It does not own application workflows, database schemas, deployment, or business eligibility.

Before planning, implementing, testing, or reviewing Python work, every agent must load and apply the shared `python-pro` skill in its own session. For framework-dependent work, verify the version pinned by this repository or its consumer and check the relevant documentation before relying on framework behavior.

## Source map and contracts

`aiohttp_apispec/` contains the library, `tests/` covers its behavior, and `example/` demonstrates integration. `README.md` documents the supported public API. Preserve Marshmallow and aiohttp compatibility declared by the project metadata.

## Verification

The assigned check role is `python-check`. The repository `Makefile` defines `make test`, which runs `pytest tests -x -v`. Use the existing environment without installing dependencies; test only with local, non-production resources.

## Agent responsibilities

Resolve agents and skills by ID through OpenCode discovery. Read references relative to the loaded skill's base directory.

| Step or responsibility | Agent source |
| --- | --- |
| Primary-owned steps and decisions | `primary`: [AGENTS.md](./AGENTS.md) |
| Research report required before complexity assessment | `scout` |
| Approved review remediation | `fixer` |
| Specialist review (optional) | `review` |
| Independent report synthesis | `review-consensus` |
| Repository verifications | `python-check` |
| Execute required checks | `python-check` |
| Review-fix verification only | `verify` |
| Test-value review | `test-value-review` |
