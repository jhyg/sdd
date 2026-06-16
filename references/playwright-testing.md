# Playwright Testing

Goal: turn the spec scenarios from Phase 2 into Playwright end-to-end tests that drive the real
frontend against the real backend(s), so a passing suite is real evidence the feature works
across the whole system.

## Reuse existing setup first

If the frontend repo already has Playwright (`playwright.config.*`, a `tests/` or `e2e/` dir,
`@playwright/test` in devDependencies), add your tests there and follow its conventions
(fixtures, base URL, auth helpers). Only scaffold new config when none exists.

To scaffold minimally when needed:

```bash
npm init playwright@latest    # or: npm i -D @playwright/test && npx playwright install --with-deps
```

## Map scenarios → tests

Each `Scenario:` (GIVEN/WHEN/THEN) becomes one test. Name the test after the scenario so a
failure points straight back to the spec requirement it violates. GIVEN = setup/preconditions,
WHEN = the user action or API call, THEN = the assertion on observable outcome.

```ts
import { test, expect } from '@playwright/test';

// Spec: auth-login / Requirement: Two-Factor Authentication
test('OTP challenge after correct password', async ({ page }) => {
  // GIVEN a user with 2FA enabled  (seed/fixture)
  // WHEN they submit correct credentials
  await page.goto('/login');
  await page.getByLabel('Email').fill('twofa-user@example.com');
  await page.getByLabel('Password').fill('correct-horse');
  await page.getByRole('button', { name: 'Sign in' }).click();
  // THEN an OTP challenge is shown (observable outcome, not internal state)
  await expect(page.getByText('Enter your verification code')).toBeVisible();
});
```

## Assert observable outcomes, not internals

Test what a user sees or what an API returns — visible text, URLs, roles, response status/body —
not private implementation details. This keeps tests meaningful as code is refactored and makes a
failure mean "the spec's promised behavior is broken," which is exactly what the self-heal loop
needs. Prefer role/label/text selectors (`getByRole`, `getByLabel`, `getByText`) over brittle CSS.

## Cross-project assertions

For frontend↔backend contracts, you can assert at both layers in one flow: drive the UI, and use
Playwright's `request` fixture (or `page.waitForResponse`) to confirm the backend got/returned the
agreed shape. This catches contract drift between repos — a common multi-project failure.

```ts
const resp = await page.waitForResponse(r => r.url().includes('/api/login') && r.status() === 200);
expect(await resp.json()).toMatchObject({ challenge: 'otp' });
```

## Point tests at the running servers

Set `baseURL` to the frontend's URL. If the frontend talks to backends via a proxy, make sure the
test environment uses the same config the running frontend uses. Use env vars for URLs so the same
suite runs locally and in CI.

```ts
// playwright.config.ts
import { defineConfig } from '@playwright/test';
export default defineConfig({
  testDir: './e2e',
  use: { baseURL: process.env.BASE_URL ?? 'http://localhost:5173', trace: 'on-first-retry' },
  reporter: [['list'], ['html', { open: 'never' }], ['json', { outputFile: 'e2e-results.json' }]],
  // Optional: let Playwright start & wait on the FRONTEND (multi-backend startup is handled
  // separately per references/server-orchestration.md).
  webServer: process.env.PW_MANAGE_FE ? {
    command: 'npm run dev',
    url: 'http://localhost:5173',
    reuseExistingServer: true,
    timeout: 120_000,
  } : undefined,
});
```

Use the `json` reporter — the final report consumes its pass/fail counts. `trace: 'on-first-retry'`
and screenshots/video on failure make the self-heal diagnosis much faster.

## Test data & isolation

GIVEN preconditions usually need data (a user with 2FA, an item in a cart). Prefer the project's
existing seeding/fixtures or a setup API. Make each test self-sufficient and idempotent: create
what it needs, clean up after, and don't depend on test ordering. If the backend has no seeding
path, a Playwright global-setup that calls setup endpoints is a clean option.

## Running

```bash
npx playwright test                       # all
npx playwright test e2e/login.spec.ts      # one file
npx playwright test --reporter=line        # concise CI-style output
npx playwright show-report                 # open the HTML report after a run
```

In the self-heal loop, read failures from the `list`/`line` output plus the JSON results, and pull
the trace/screenshot for any failing test. Correlate with the backend logs captured during server
orchestration to tell a frontend bug from a backend/contract bug.
