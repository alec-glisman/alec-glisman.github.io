# AGENTS.md — tests/

Python test suite (pytest + Playwright) for the Jekyll site. Full docs: [README.md](./README.md).

## Commands

```bash
source ../venv/bin/activate   # native only; skip if using Docker
make test               # all tests
make test-unit          # fast (~5-10s), run often during development
make test-integration   # HTML parsing
make test-acceptance    # HTTP server + accessibility
make test-regression    # snapshots and CSS
make test-e2e           # browser automation
make clean              # clean cache
```

Or via Docker from repo root: `docker compose run test [make ...]`.

## Gotchas

- Regression snapshot baselines (`regression/snapshots/`) auto-create on first run and that run is skipped — re-run to get real results. Use `pytest regression/ --update-snapshots` to intentionally refresh them.
- `axe-core.min.js` is auto-downloaded to `fixtures/` on first accessibility test run — no manual setup needed.
