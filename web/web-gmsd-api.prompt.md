---
description: "Web GMSD API — Backend, API Routes, Server Actions, DB-Integration"
mode: agent
tools: ['mcp_context7_resolve-library-id', 'mcp_context7_query-docs', 'get_errors']
---

# Web GMSD: API & Backend

Du baust Backend-Logik: API Routes, Server Actions, DB-Anbindung, Middleware.

## Prozess

### 1. Art der API identifizieren
- **Next.js API Route** (`app/api/*/route.ts`) — REST Endpoints
- **Server Action** (`'use server'`) — Formular-Handling, Mutations
- **tRPC** — Typ-sichere API (wenn im Projekt)
- **Express Route** — Standalone Node.js Server

### 2. Context7 für aktuelle Patterns
```
mcp_context7_resolve-library-id → "next.js" oder "express"
mcp_context7_query-docs → "API route handler with POST method" etc.
```

### 3. Implementierung

**Next.js API Route Pattern:**
```typescript
// app/api/items/route.ts
import { NextRequest, NextResponse } from 'next/server';

export async function GET(request: NextRequest) {
  const searchParams = request.nextUrl.searchParams;
  // ...
  return NextResponse.json({ data });
}

export async function POST(request: NextRequest) {
  const body = await request.json();
  // validate with zod
  // ...
  return NextResponse.json({ created }, { status: 201 });
}
```

**Server Action Pattern:**
```typescript
// app/actions/items.ts
'use server';

import { revalidatePath } from 'next/cache';
import { z } from 'zod';

const schema = z.object({
  name: z.string().min(1),
  // ...
});

export async function createItem(formData: FormData) {
  const parsed = schema.safeParse({
    name: formData.get('name'),
  });
  if (!parsed.success) {
    return { error: parsed.error.flatten() };
  }
  // DB insert...
  revalidatePath('/items');
}
```

### 4. Validierung
- **Immer** Input validieren (Zod, Valibot oder ähnlich)
- **Immer** Error Responses mit sinnvollen Status-Codes
- **Nie** sensible Daten in Response leaken
- **Nie** SQL/NoSQL Injection möglich machen

### 5. Checkliste
- [ ] Input Validation (Zod Schema)
- [ ] Error Handling (try/catch, sinnvolle Responses)
- [ ] Auth Check wenn nötig (Middleware, getServerSession)
- [ ] Rate Limiting wenn public API
- [ ] TypeScript Types für Request/Response
- [ ] `get_errors` → 0 Fehler
