---
description: "Web GMSD Test — Tests schreiben mit Vitest, RTL, Playwright"
mode: agent
tools: ['mcp_context7_resolve-library-id', 'mcp_context7_query-docs', 'get_errors']
---

# Web GMSD: Tests

Tests schreiben für Web-Projekte. Vitest + React Testing Library + Playwright.

## Test-Pyramide

```
        /  E2E  \        ← Playwright (wenige, kritische Flows)
       /----------\
      / Integration \    ← RTL (Component + API zusammen)
     /----------------\
    /    Unit Tests     \ ← Vitest (Utilities, Hooks, Logic)
```

## 1. Unit Tests (Vitest)

Für: Utilities, Helpers, Hooks, Business Logic

```typescript
// lib/__tests__/format.test.ts
import { describe, it, expect } from 'vitest';
import { formatCurrency } from '../format';

describe('formatCurrency', () => {
  it('formats EUR correctly', () => {
    expect(formatCurrency(1234.5, 'EUR')).toBe('1.234,50 €');
  });

  it('handles zero', () => {
    expect(formatCurrency(0, 'EUR')).toBe('0,00 €');
  });

  it('handles negative values', () => {
    expect(formatCurrency(-50, 'EUR')).toBe('-50,00 €');
  });
});
```

**Custom Hook Test:**
```typescript
// hooks/__tests__/use-debounce.test.ts
import { renderHook, act } from '@testing-library/react';
import { useDebounce } from '../use-debounce';
import { vi } from 'vitest';

describe('useDebounce', () => {
  beforeEach(() => vi.useFakeTimers());
  afterEach(() => vi.useRealTimers());

  it('debounces value changes', () => {
    const { result, rerender } = renderHook(
      ({ value }) => useDebounce(value, 500),
      { initialProps: { value: 'hello' } }
    );
    expect(result.current).toBe('hello');

    rerender({ value: 'world' });
    expect(result.current).toBe('hello'); // not yet

    act(() => vi.advanceTimersByTime(500));
    expect(result.current).toBe('world'); // now
  });
});
```

## 2. Component Tests (React Testing Library)

Für: UI Components, User Interactions, Form Handling

```tsx
// components/__tests__/login-form.test.tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { LoginForm } from '../login-form';

describe('LoginForm', () => {
  it('submits with valid credentials', async () => {
    const onSubmit = vi.fn();
    render(<LoginForm onSubmit={onSubmit} />);

    await userEvent.type(screen.getByLabelText(/email/i), 'test@example.com');
    await userEvent.type(screen.getByLabelText(/password/i), 'secret123');
    await userEvent.click(screen.getByRole('button', { name: /sign in/i }));

    expect(onSubmit).toHaveBeenCalledWith({
      email: 'test@example.com',
      password: 'secret123',
    });
  });

  it('shows validation error for empty email', async () => {
    render(<LoginForm onSubmit={vi.fn()} />);
    await userEvent.click(screen.getByRole('button', { name: /sign in/i }));
    expect(screen.getByText(/email is required/i)).toBeInTheDocument();
  });
});
```

**Prinzipien:**
- Test Verhalten, nicht Implementation
- `getByRole` > `getByTestId` > `getByText`
- `userEvent` statt `fireEvent`
- Keine Implementation Details (State, Props intern)

## 3. E2E Tests (Playwright)

Für: Kritische User Flows end-to-end

```typescript
// e2e/checkout.spec.ts
import { test, expect } from '@playwright/test';

test('complete checkout flow', async ({ page }) => {
  await page.goto('/products');
  await page.getByRole('button', { name: 'Add to Cart' }).first().click();
  await page.getByRole('link', { name: 'Cart' }).click();

  await expect(page.getByText('1 item')).toBeVisible();

  await page.getByRole('button', { name: 'Checkout' }).click();
  // ... fill form, submit, verify success
});
```

## 4. API Route Tests

```typescript
// app/api/items/__tests__/route.test.ts
import { GET, POST } from '../route';
import { NextRequest } from 'next/server';

describe('GET /api/items', () => {
  it('returns items', async () => {
    const request = new NextRequest('http://localhost/api/items');
    const response = await GET(request);
    const data = await response.json();

    expect(response.status).toBe(200);
    expect(data).toHaveProperty('items');
  });
});
```

## Test-Minimum pro Feature
- [ ] 1x Happy Path (funktioniert)
- [ ] 1x Error Case (Fehler wird angezeigt)
- [ ] 1x Edge Case (leerer State, lange Texte, etc.)

## Commands
```
npm test                  # Alle Tests
npm test -- --watch       # Watch Mode
npm run test:e2e          # Playwright E2E
npm run test:coverage     # Coverage Report
```
