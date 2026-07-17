# AGENTS.md

## Cursor Cloud specific instructions

As of the initial placeholder commit, this repository (`singularity_curse`) contains
**only** `README.md` and `LICENSE`. There is no application source code, dependency
manifest (`package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, etc.), build
configuration, service, test suite, lint configuration, or container/`docker-compose`
setup.

Practical implications for future agents:

- There is nothing to install, build, run, lint, or test yet. Do not fabricate an
  application to "make setup pass".
- The environment update script is intentionally a no-op until real dependency
  manifests land. Once source code and a manifest are added, revisit environment
  setup: add the real install command(s) to the Cursor Cloud update script and update
  this section with how to run/lint/test/build each service.
- The README advertises a planned AI multi-agent platform (hybrid swarm architecture,
  RecursiveLink communication, 3-layer memory, skill creation engine, crypto + fiat
  hybrid wallet, MCP integration, modular agent framework). None of this is implemented
  in the repository yet; treat those as forward-looking notes, not existing services.
