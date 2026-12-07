---
package: pytest
ecosystem: pypi
packages: [pytest-asyncio, pytest-cov, ruff, mypy, readme-renderer, twine, jsonschema]
verdict: regroup
decided: 2026-12-07
source_version: 9.2.0
license: MIT
replacement: "[dependency-groups] dev in pyproject.toml"
revisit: "a dev tool becomes a runtime import, or users need an installable extra"
---

The development tools (test runner and plugins, linter, type checker, release
tools, and the jsonschema test helper) were declared under
`[project.optional-dependencies] dev`, which published them as a
`monarch-cli[dev]` extra in the wheel metadata even though no shipped code in
`src/` imports any of them. They now live in the PEP 735 `dev` dependency
group, which `uv sync` and `uv run` install by default; `make setup` now uses
plain `uv sync`, and CI's existing `uv sync --all-extras` still installs the
group. Versions are unchanged. Reconsider if one of these tools
becomes a runtime import of `monarch_cli`, or if end users need to install
the tools through the package itself. Whether pytest-cov is needed at all is
a separate decision.
