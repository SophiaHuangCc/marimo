# Mobile sidebar navigation — issue #4387

The mobile sidebar remained open over the page after a navigation link was activated. The patch controls the sheet's open state and dismisses ordinary same-tab link activations. It finds anchors through `composedPath()` because marimo plugins use shadow roots. It leaves controls, downloads, cancelled clicks, modified clicks and new-tab links open; desktop behavior is preserved.

Validation against upstream `dba5f88d5` on December 1, 2026:

- New component suite on unchanged source: 4 failed, 9 passed (expected navigation failures).
- Patched vertical-layout suites: 50 passed across 5 files, including 13 new sheet tests.
- Production frontend build passed.
- Full frontend TypeScript check (`tsgo --noEmit`) passed.
- Focused Oxlint and source formatting checks passed.
- `marimo check frontend/e2e-tests/py/nav_menu.py` passed; fixture format check passed.
- All 3 nav-menu Playwright tests passed in system Chrome against the rebuilt production assets: mobile click/Enter routing, text entry and external popup, desktop navigation, and existing dropdown clipping coverage.

Screenshots show the sheet open, then the destination visible after navigation. They are functional evidence, not pixel regression baselines. The full repository-wide test suite was not run. Issue scope/ready-label approval and human author review remain pending. No new CLA signature was posted by the agent.
