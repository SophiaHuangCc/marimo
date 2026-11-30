# OSS contribution 4 — public-file worker URL matching

Related issue: https://github.com/marimo-team/marimo/issues/12142
Implementation branch: `fix/public-files-worker-url-scope`
Implementation commit: `aeb9c58ced29a0ee24724d808668a7f5c47d1b80`
Upstream baseline: `018619a0dd102389e1bb5ce0d59ef1211fbacf3e`

This fixes the URL-matching problem described in #12142. It does not fix the separately reported idle-worker restart/identity handshake problem, so the issue should remain open for that work.

## Actual browser result

A Chrome page served by marimo under `/foo/` is controlled by marimo's real public-file service worker. It requests an SVG from another local HTTP origin at `/public/logo.svg`, simulating a CDN that serves images but rejects CORS preflights.

| Observation | Upstream | Fixed |
|---|---|---|
| Image decodes successfully | false | true |
| CDN-side request | OPTIONS, rejected with 403 | GET, 200 |
| Notebook header on the successful image GET | No successful GET | Absent |

Before:

![Before: cross-origin image is broken](baseline.png)

After:

![After: the same image loads](fixed.png)

These are actual browser screenshots, not mockups. The label reports the result of the image's `decode()` promise. The surrounding page body is a test fixture inside the normally served marimo page; native service-worker and network behavior are used. The JSON files record the CDN-side observations without notebook identifiers.

## Validation

- Five Chromium/Chrome Playwright tests passed against the real endpoint: cross-origin image, unrelated nested path, query-only `/public/`, a similarly named path, and the legitimate public route under a base URL.
- On the upstream endpoint, three of these tests fail and two pass; all five pass with the fix.
- `tests/_server/api/endpoints/test_assets.py`: 45 passed.
- Ruff lint and format check on the changed Python file: passed.
- Focused mypy on the changed Python source: passed with `--follow-imports=silent --ignore-missing-imports`.
- Core-import check and `git diff --check`: passed.
- Full frontend type checking reports the same three errors with and without the new test, in `attachment-status.tsx`, `stdin-blocking-alert.tsx`, and `utils/traceback.ts`. This change does not modify those files.
- The repository intentionally excludes E2E files from default Oxlint/Oxfmt scans. The new test was formatted using Oxfmt's TypeScript stdin mode.
- The full repository-wide `make check` and full test suite were not run.

Standard regression command (after the usual project E2E setup):

```sh
cd frontend
pnpm playwright test e2e-tests/public-files-service-worker.spec.ts --project chromium
```

The local run used a one-server Playwright configuration and installed Chrome instead of launching all application fixtures.
