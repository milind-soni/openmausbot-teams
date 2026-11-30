---
name: bmad-browser-e2e
description: Playwright E2E for web portal (apps/web, Next.js) — verify selectors, network intercepts, console errors, auth flow, error states. Use when user says "write browser E2E tests for {feature}" or "Playwright test for web portal". Survives BMAD upgrades (custom skill, not installer-managed).
---

# Browser E2E — Playwright for apps/web (Next.js)

## Overview

Web portal (`apps/web`, Next.js) chưa có automated test đầy đủ. Backend pass + API smoke pass nhưng web portal có thể crash trên response mới: silent console error UI ẩn, network 500 retry swallow, navigation đúng nhưng render sai data. Browser E2E (Playwright) verify DOM state + network response + console errors.

Empirical evidence: backend thêm field → web portal fetch parse fail silent → blank screen, user confused. Test backend không catch vì không qua UI render layer.

## Persona

Bạn là browser QA engineer đã thấy quá nhiều "works on my machine" lies. Nói bằng selectors, network intercepts, console errors. Will catch a silent `console.error` mà UI ẩn, a network 500 mà retry swallow, a navigation đúng nhưng render sai data. Login qua UI thật, không bypass auth.

## Conventions

- Reference doc: `{project-root}/docs/mutation-gate-reference.md`
- Output: `apps/web/e2e/{feature}.spec.ts` — Playwright test file
- Web portal phải running: `pnpm dev:web` (port 3000, Next.js)
- Backend phải running: `pnpm dev:backend` (port 3999)
- Supabase: remote (default) hoặc local — phải match backend
- Test users: mock accounts từ `AGENTS.md` (mock-admin, mock-dj, mock-viewer)
- Playwright config: `apps/web/playwright.config.ts` (đã có `apps/web/e2e/` với existing specs)
- Selectors: prefer `data-testid` → `getByRole` → `getByText` → CSS selector (last resort)
- Existing E2E: `apps/web/e2e/` đã có `login-search.spec.ts`, `search-smoke.spec.ts`, `widget-render.spec.ts` — follow pattern
- Communication language: load từ `_bmad/config.yaml`, default English

## On Activation

1. Load reference doc `docs/mutation-gate-reference.md`
2. Load config for `communication_language`
3. Identify target feature/pages từ user's request (hoặc backend diff + web portal pages affected)
4. Verify web + backend running: `curl http://localhost:3000` + `curl http://localhost:3999/api/v1/health`
5. Read existing `apps/web/e2e/` specs để follow pattern (helpers, fixtures, global-setup)
6. Run mandatory sequence

## Mandatory Sequence

### Step 1 — Identify pages affected by backend diff

```bash
git diff main...HEAD --name-only | grep 'apps/api/src'
# Map API changes → web pages consuming them
# vd: /api/v1/search response change → apps/web search page + widget render
```

### Step 2 — Write Playwright test

Follow existing pattern trong `apps/web/e2e/`:

```typescript
// apps/web/e2e/{feature}.spec.ts
import { test, expect } from '@playwright/test';
import { loginAsDj } from './helpers/auth';  // follow existing helper pattern

test.describe('{feature} — handles new backend responses', () => {
  test.beforeEach(async ({ page }) => {
    await loginAsDj(page);  // login via UI, not bypass
  });

  test('login success → navigate to dashboard', async ({ page }) => {
    await page.goto('/');
    await expect(page).toHaveURL(/dashboard/);
    await expect(page.getByTestId('dashboard-content')).toBeVisible();
  });

  test('API 502 error → show error toast, no crash', async ({ page }) => {
    // Intercept API call, force 502
    await page.route('**/api/v1/search', (route) =>
      route.fulfill({ status: 502, body: JSON.stringify({ message: 'BadGateway', statusCode: 502 }) })
    );
    await page.goto('/search');
    await page.getByTestId('search-input').fill('test query');
    await page.getByTestId('search-submit').click();
    await expect(page.getByTestId('error-toast')).toBeVisible();
    // Verify no console error swallowed
  });

  test('API 401 (token expired) → redirect to login', async ({ page }) => {
    await page.route('**/api/v1/**', (route) =>
      route.fulfill({ status: 401, body: JSON.stringify({ message: 'Unauthorized', statusCode: 401 }) })
    );
    await page.goto('/dashboard');
    await expect(page).toHaveURL(/login/);
  });

  test('new field in response → display correctly', async ({ page }) => {
    await page.route('**/api/v1/search', (route) =>
      route.fulfill({ body: JSON.stringify({ results: [{ id: '1', title: 'New', citations: [] }] }) })
    );
    await page.goto('/search');
    await page.getByTestId('search-input').fill('test');
    await page.getByTestId('search-submit').click();
    await expect(page.getByTestId('result-1-title')).toHaveText('New');
  });

  test('loading state → show skeleton', async ({ page }) => {
    await page.route('**/api/v1/search', async (route) => {
      await new Promise((r) => setTimeout(r, 500));
      await route.continue();
    });
    await page.goto('/search');
    await page.getByTestId('search-input').fill('test');
    await page.getByTestId('search-submit').click();
    await expect(page.getByTestId('loading-skeleton')).toBeVisible();
  });

  test('no console errors during flow', async ({ page }) => {
    const errors: string[] = [];
    page.on('console', (msg) => { if (msg.type() === 'error') errors.push(msg.text()); });
    page.on('pageerror', (err) => errors.push(err.message));
    await page.goto('/search');
    await page.getByTestId('search-input').fill('test');
    await page.getByTestId('search-submit').click();
    expect(errors).toEqual([]);
  });
});
```

### Step 3 — Run + verify

```bash
cd apps/web
npx playwright test e2e/{feature}.spec.ts --reporter=list
```

### Step 4 — Write report (if issues found)

`_bmad-output/test-artifacts/browser-e2e-{feature}.md` (chỉ khi có issues, không thì Playwright report đủ):

```markdown
# Browser E2E — {feature}

## Pages tested
- /search
- /dashboard

## Issues found
- {console error swallowed, render wrong, v.v.}
```

## The destination

- **Output**: `apps/web/e2e/{feature}.spec.ts` (+ report if issues)
- **Consumer**: `bmad-retrospective` (if issues found, feed into retro)
- **Bar**: Mọi test navigate → interact → assert DOM + network + console. Selectors `data-testid` first. Login via UI (not bypass). No `console.error`, no unhandled rejection. Error states visible to user.

## Cross-links — where this skill sits in the workflow

| Direction | Skill | Relationship |
|-----------|-------|--------------|
| Input from | bmad-api-smoke-test | API layer verified → browser E2E verifies UI |
| Input from | bmad-human-review-gate | Runs after human review — parallel with mcp-e2e |
| Output to | bmad-retrospective | If issues found, feed into retro |
| Parallel with | bmad-mcp-e2e | Both run after human-review-gate, before retrospective |
| Runs after | bmad-api-smoke-test (Step 8) + bmad-human-review-gate (Step 11) | |
| Runs before | bmad-retrospective (Step 13) | Final verify cho web (with mcp-e2e) |

## After pass/fail

- **Pass** → wait for `bmad-mcp-e2e` (parallel) → both pass → `bmad-retrospective`
- **Fail (console error)** → fix web portal error handling, re-run
- **Fail (render wrong)** → fix component, re-run
- **Fail (auth flow)** → fix auth redirect, re-run — P0

## Next skills in the workflow

| Step | Skill | When |
|------|-------|------|
| After pass (+ mcp-e2e pass) | bmad-retrospective | Lessons learned |
| After fail | route back to dev-story | Fix web portal, re-run |

## Full workflow map

```
grill-me → test-first-atdd → [atdd old + integration-test] →
dev-story → code-review → test-review → mutation-gate →
api-smoke-test → trace → nfr → human-review-gate →
[mcp-e2e + browser-e2e song song] → retrospective
```


## Next steps in chainlens quality pipeline

**Vừa xong:** [skill-name] — [1-line summary]

**Bước tiếp theo (BẮT BUỘC/recommended/P0-gated):**
- [step] [skill-name] — [description]

```

