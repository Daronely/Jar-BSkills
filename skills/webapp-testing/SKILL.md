---
name: webapp-testing
description: Run functional browser tests, reproduce UI bugs and write Playwright regression tests for web apps. Use for تست وب‌اپ and end-to-end workflows.
---

Identify target URL, test environment, package manager, configured projects and acceptance criteria. Prefer existing fixtures and documented test scripts. Start a local server only if needed, wait for readiness and stop only processes you started. Use isolated disposable data. Keep external writes within authorization.

Map each scenario to setup, action and observable result. Include a primary journey, invalid input or failure recovery and relevant mobile or keyboard behavior. Use fresh contexts for independent tests. Prefer getByRole with accessible names, labels or stable test IDs. Use web-first assertions such as await expect(page.getByRole('status')).toHaveText('Saved'). Wait for observable state instead of fixed sleeps. Verify persistence after reload when required.

Use the installed runner, e.g. npx playwright test path/to/spec --trace retain-on-failure when supported. For failure inspect first broken step, console, failed requests and sanitized evidence. Keep sensitive traces private. Distinguish fixture errors from product defects. Reproduce before changing tests. Preserve meaningful assertions and disclose retries.

Report browser, viewport, checks, counts, skipped cases and minimal reproduction. Recheck fixes in isolation and in relevant suites. Reference https://playwright.dev/docs/best-practices.
