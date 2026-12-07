---
package: pytest-cov
ecosystem: pypi
verdict: remove
decided: 2026-12-02
source_version: 7.1.0
license: MIT
replacement: none
revisit: if coverage reporting is added to CI or the Makefile
---

Declared in the `dev` extra since the initial pyproject setup (060890c), but
nothing ever used it: no `--cov` flag in `[tool.pytest.ini_options]`, the
Makefile, CI or docs, and no coverage config. Removing it drops two locked
packages (pytest-cov and coverage). If coverage reporting is wanted later,
`coverage run -m pytest` or re-adding pytest-cov with a CI step that reads the
report are both fine; add it together with whatever consumes the output.
