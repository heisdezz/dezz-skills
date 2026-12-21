---
name: react-api-integration
description: React API integration workflow using a simple SSR-safe Axios client, a probe-first extract_message helper tailored to actual backend response shapes, per-domain TanStack Query API folders, URL searchParams (not useState) for GET query parameters, and living API docs capturing endpoints, relations, and request flows as each API is created. Use when integrating REST APIs into a React or TanStack Router/Start app.
---

# React API Integration

A lightweight, repeatable pattern for integrating REST APIs into React apps with **Axios**, **TanStack Query**, URL-driven **searchParams**, and living API documentation.

## Folder Layout

```text
src/api/
├── client.ts               # Simple SSR-safe Axios client
├── extract-message.ts      # Probe-tailored extractMessage / field error helper
├── params.ts               # Helper to strip empty values before sending GET params
└── <domain>/
    ├── types.ts            # Request, response, and search-param types
    ├── keys.ts             # TanStack Query key factory
    ├── api.ts              # Pure Axios functions (no React imports)
    └── hooks.ts            # useQuery / useMutation hooks + cache invalidation

docs/api/
├── README.md               # Probed response envelope, auth rules, domain index
└── <domain>.md             # Endpoints, params, relations, request flow & errors
```

## Step 1: Probe the Backend First

Before writing `extract-message.ts` or any domain types, **probe real responses** (via `curl`, Swagger/OpenAPI, or backend handler code) for:

1. A successful single-resource `GET`
2. A successful list / paginated `GET`
3. A mutation success (`POST` / `PATCH` / `DELETE`) — note whether the API returns a `message` field
4. A validation error (`400` / `422`) — note field-level error structure
5. An auth / permission / not-found error (`401` / `403` / `404`) and server error (`500`)

Record the **exact observed envelopes** in `docs/api/README.md` so the frontend never guesses field names.

## Step 2: Simple Axios Client (`src/api/client.ts`)

Keep the client minimal and SSR-safe — read tokens lazily only in the browser.

```ts
import axios from 'axios'

export function createApiClient(
  baseURL: string,
  getToken?: () => string | undefined,
) {
  const client = axios.create({
    baseURL,
    timeout: 15_000,
    headers: { 'Content-Type': 'application/json' },
  })

  client.interceptors.request.use((config) => {
    if (typeof window !== 'undefined') {
      const token = getToken?.()
      if (token && !config.headers.Authorization) {
        config.headers.Authorization = `Bearer ${token}`
      }
    }
    return config
  })

  return client
}

export const apiClient = createApiClient(
  import.meta.env.VITE_API_URL ?? '/api',
  () => (typeof window !== 'undefined' ? localStorage.getItem('token') ?? undefined : undefined),
)
```

## Step 3: Probe-Tailored `extractMessage` Helper (`src/api/extract-message.ts`)

Adapt the extractor order to match the **actual response shapes discovered in Step 1** — keep only the shapes your backend emits (plus safe fallbacks for network/Axios/unknown errors).

```ts
import { isAxiosError } from 'axios'

export interface ExtractedApiMessage {
  message: string
  fieldErrors: Record<string, string>
  status?: number
}

/**
 * Tailor these branches to the response shapes confirmed by probing the API.
 * Common envelopes shown below — prune unused ones after probing.
 */
function parseBody(body: unknown): { message?: string; fieldErrors: Record<string, string> } {
  const fieldErrors: Record<string, string> = {}
  if (typeof body === 'string' && body.trim()) {
    return { message: body.trim(), fieldErrors }
  }
  if (!body || typeof body !== 'object') {
    return { fieldErrors }
  }

  const record = body as Record<string, unknown>

  // Field maps: { errors: { email: ['Taken'] } } or { data: { email: { message: 'Invalid' } } }
  const errorMap = record.errors ?? record.data
  if (errorMap && typeof errorMap === 'object' && !Array.isArray(errorMap)) {
    for (const [field, value] of Object.entries(errorMap as Record<string, unknown>)) {
      if (typeof value === 'string' && value) fieldErrors[field] = value
      else if (Array.isArray(value) && typeof value[0] === 'string') fieldErrors[field] = value[0]
      else if (value && typeof value === 'object' && typeof (value as { message?: unknown }).message === 'string') {
        fieldErrors[field] = (value as { message: string }).message
      }
    }
  }

  // FastAPI-style detail arrays: { detail: [{ loc: ['body', 'email'], msg: 'Invalid' }] }
  if (Array.isArray(record.detail)) {
    for (const item of record.detail) {
      if (item && typeof item === 'object') {
        const entry = item as { loc?: unknown[]; msg?: string }
        const field = entry.loc?.at(-1)
        if (typeof field === 'string' && typeof entry.msg === 'string') {
          fieldErrors[field] = entry.msg
        }
      }
    }
  }

  const directMessage =
    typeof record.message === 'string'
      ? record.message
      : Array.isArray(record.message)
        ? record.message.filter((m): m is string => typeof m === 'string').join(' ')
        : typeof record.detail === 'string'
          ? record.detail
          : typeof record.msg === 'string'
            ? record.msg
            : typeof record.error === 'string'
              ? record.error
              : typeof record.title === 'string'
                ? record.title
                : undefined

  const firstFieldMessages = Object.values(fieldErrors)
  return {
    message: directMessage || (firstFieldMessages.length > 0 ? firstFieldMessages.join(' ') : undefined),
    fieldErrors,
  }
}

/** Auto-extract a user-facing message and field errors from any API response or error. */
export function extractMessage(
  input: unknown,
  fallback = 'Something went wrong. Please try again.',
): ExtractedApiMessage {
  if (isAxiosError(input)) {
    const parsed = parseBody(input.response?.data)
    return {
      message:
        parsed.message ||
        (input.code === 'ECONNABORTED' ? 'Request timed out. Please try again.' : undefined) ||
        (!input.response ? 'Network error. Check your connection and try again.' : undefined) ||
        input.message ||
        fallback,
      fieldErrors: parsed.fieldErrors,
      status: input.response?.status,
    }
  }

  if (input instanceof Error) {
    return { message: input.message || fallback, fieldErrors: {} }
  }

  const parsed = parseBody(input)
  return {
    message: parsed.message || fallback,
    fieldErrors: parsed.fieldErrors,
  }
}
```

Use the same helper everywhere:
- Mutation `onSuccess`: `toast.success(extractMessage(data, 'Saved').message)`
- Mutation / query errors: `const { message, fieldErrors } = extractMessage(error)` → map `fieldErrors` into form `setError` and toast `message`.

## Step 4: Clean GET Params Helper (`src/api/params.ts`)

Strip empty values so URLs and Axios query strings stay clean:

```ts
export function cleanParams<T extends Record<string, unknown>>(params: T): Partial<T> {
  return Object.fromEntries(
    Object.entries(params).filter(([, value]) => {
      if (value === undefined || value === null || value === '') return false
      if (Array.isArray(value) && value.length === 0) return false
      return true
    }),
  ) as Partial<T>
}
```

## Step 5: Per-Domain TanStack Query Folder (`src/api/<domain>/`)

Keep HTTP calls pure, keys deterministic, and invalidations explicit.

```ts
// src/api/orders/types.ts
export interface OrdersSearch {
  page?: number
  limit?: number
  q?: string
  status?: 'pending' | 'paid' | 'shipped'
  sort?: string
}

export interface Order {
  id: string
  status: string
  total: number
  createdAt: string
}

export interface PaginatedResponse<T> {
  items: T[]
  page: number
  totalPages: number
  totalItems: number
}
```

```ts
// src/api/orders/keys.ts
import type { OrdersSearch } from './types'

export const orderKeys = {
  all: ['orders'] as const,
  lists: () => [...orderKeys.all, 'list'] as const,
  list: (params: OrdersSearch) => [...orderKeys.lists(), params] as const,
  details: () => [...orderKeys.all, 'detail'] as const,
  detail: (id: string) => [...orderKeys.details(), id] as const,
}
```

```ts
// src/api/orders/api.ts
import { apiClient } from '../client'
import { cleanParams } from '../params'
import type { Order, OrdersSearch, PaginatedResponse } from './types'

export async function listOrders(params: OrdersSearch) {
  const { data } = await apiClient.get<PaginatedResponse<Order>>('/orders', {
    params: cleanParams(params),
  })
  return data
}

export async function getOrder(id: string) {
  const { data } = await apiClient.get<Order>(`/orders/${id}`)
  return data
}

export async function cancelOrder(id: string, reason: string) {
  const { data } = await apiClient.post<{ message?: string; order: Order }>(
    `/orders/${id}/cancel`,
    { reason },
  )
  return data
}
```

```ts
// src/api/orders/hooks.ts
import { useMutation, useQuery, useQueryClient } from '@tanstack/react-query'
import { cancelOrder, getOrder, listOrders } from './api'
import { orderKeys } from './keys'
import type { OrdersSearch } from './types'

export function useOrders(params: OrdersSearch) {
  return useQuery({
    queryKey: orderKeys.list(params),
    queryFn: () => listOrders(params),
  })
}

export function useOrder(id: string) {
  return useQuery({
    queryKey: orderKeys.detail(id),
    queryFn: () => getOrder(id),
    enabled: Boolean(id),
  })
}

export function useCancelOrder() {
  const queryClient = useQueryClient()
  return useMutation({
    mutationFn: ({ id, reason }: { id: string; reason: string }) => cancelOrder(id, reason),
    onSuccess: (_data, { id }) => {
      queryClient.invalidateQueries({ queryKey: orderKeys.detail(id) })
      queryClient.invalidateQueries({ queryKey: orderKeys.lists() })
    },
  })
}
```

## Step 6: Drive GET Params from URL `searchParams` (Never `useState`)

Keep pagination, filters, search, sorting, and status tabs in the URL so every GET view is shareable, refresh-safe, and back/forward-safe:

- **Never** mirror `page`, `status`, `sort`, or active query filters in `useState`.
- **Exception:** a controlled text input may hold transient typing state purely for debouncing, then write to URL `searchParams` on settle (and reset `page` back to `1` when filters change).

```tsx
// TanStack Router example
import { createFileRoute } from '@tanstack/react-router'
import { z } from 'zod'
import { useOrders } from '@/api/orders/hooks'

const ordersSearchSchema = z.object({
  page: z.coerce.number().int().min(1).optional().catch(1),
  limit: z.coerce.number().int().min(1).max(100).optional().catch(20),
  q: z.string().optional(),
  status: z.enum(['pending', 'paid', 'shipped']).optional(),
  sort: z.string().optional(),
})

export const Route = createFileRoute('/orders/')({
  validateSearch: ordersSearchSchema,
  component: OrdersPage,
})

function OrdersPage() {
  const search = Route.useSearch()
  const navigate = Route.useNavigate()
  const { data, isLoading, isError, error, refetch } = useOrders(search)

  const updateSearch = (patch: Partial<typeof search>) => {
    navigate({
      search: (prev) => ({
        ...prev,
        ...patch,
        page: patch.page ?? 1, // reset to page 1 when filters change
      }),
      replace: true,
    })
  }

  // Render loading, error (+ extractMessage(error) + refetch), empty, and data states
}
```

If not using TanStack Router, read and write params with `useSearchParams()` (React Router) or `window.location.search` + `URLSearchParams` — never duplicate them into React `useState`.

## Step 7: Document Every API, Its Relations & Flow as You Build It

Create or update `docs/api/README.md` and `docs/api/<domain>.md` **in the same task/commit** as the API code. If the repository uses `feature-doc-and-status-workflow`, cross-link to `docs/features/`, `docs/flows/`, and `docs/bugs/`.

### `docs/api/README.md` Template

```markdown
# API Integration Index

- **Base URL env:** `VITE_API_URL`
- **Last updated:** YYYY-MM-DD
- **Client:** `src/api/client.ts`
- **Message extractor:** `src/api/extract-message.ts`

## Probed Response Envelopes

- **Success (single):** `{ ... }`
- **Success (list):** `{ items, page, totalPages, totalItems }`
- **Mutation message:** `{ message, ... }`
- **Validation error (400/422):** `{ ... }`
- **Auth/Server error:** `{ ... }`

## Domains

| Domain | Base Path | Folder | Doc | Related Features / Flows |
| :--- | :--- | :--- | :--- | :--- |
| Orders | `/orders` | `src/api/orders/` | [orders.md](orders.md) | [Orders Feature](../features/orders.md) · [Checkout Flow](../flows/checkout.md) |
```

### `docs/api/<domain>.md` Template

````markdown
# <Domain> API

- **Folder:** `src/api/<domain>/`
- **Last updated:** YYYY-MM-DD
- **Related features:** [<Feature>](../features/<slug>.md)
- **Related flows:** [<Flow>](../flows/<slug>.md)
- **Known bugs:** None (or `[BUG-NNN](../bugs/BUG-NNN-<slug>.md) — <status>`)

## Endpoints

| Method | Path | Auth | Query / Body Params | Response | Hook |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `GET` | `/orders` | Bearer | `page`, `limit`, `q`, `status`, `sort` (URL `searchParams`) | `PaginatedResponse<Order>` | `useOrders(search)` |
| `GET` | `/orders/:id` | Bearer | — | `Order` | `useOrder(id)` |
| `POST` | `/orders/:id/cancel` | Bearer | `{ reason }` | `{ message?, order }` | `useCancelOrder()` |

## Relations & Dependencies

- **Reads from:** e.g. `order.customerId` → [Customers API](customers.md)
- **Triggers / invalidates:** `useCancelOrder` invalidates `orderKeys.detail(id)`, `orderKeys.lists()`, and (if applicable) related domain keys (e.g. `inventoryKeys.all`).

## Flow

```text
User opens /orders?status=pending&page=1
  └─► Route validateSearch parses URL searchParams
        └─► useOrders(search) → GET /orders?status=pending&page=1
              ├─► Click row → /orders/:id → useOrder(id) → GET /orders/:id
              └─► Cancel → useCancelOrder() → POST /orders/:id/cancel
                    ├─► Success: extractMessage(data) toast + invalidate detail & list
                    └─► Error:   extractMessage(error) → fieldErrors / error toast
```

## Notes & Edge Cases

Observed backend quirks, empty/error codes, rate limits, or pagination limits.
````

## Checklist

- [ ] Real backend responses were probed before finalizing `extract-message.ts` and `types.ts`.
- [ ] `src/api/client.ts` is minimal, SSR-safe, and reads auth tokens only in the browser.
- [ ] `extractMessage` handles the probed success/error envelopes, field errors, timeout, and network failures.
- [ ] Each domain lives in `src/api/<domain>/` with `types.ts`, `keys.ts`, `api.ts`, and `hooks.ts`.
- [ ] All GET params come from URL `searchParams` (`validateSearch` / `useSearchParams`) — not `useState` — and pass through `cleanParams()`.
- [ ] `docs/api/README.md` and `docs/api/<domain>.md` document endpoints, probed envelopes, relations, cache invalidations, and request flow.
- [ ] Cross-links to feature, flow, and bug docs are updated when applicable.
