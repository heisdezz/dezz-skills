---
name: react-tanstack-setup
description: Standalone React and TanStack Start frontend setup with SSR-safe per-request QueryClient, Axios client factory with auth token injection, Zustand session/UI state with hydration readiness, protected routes with safe redirects, React Hook Form + Zod, shadcn/ui + ReUI, authenticated Blob file previews, server-paginated TanStack Tables with URL state, and tsgo type checking. Use when scaffolding or refactoring a React / TanStack Start frontend with any backend.
---

# React + TanStack Start Setup

Backend-agnostic frontend foundation for **React / TanStack Start** applications, covering routing, data fetching, auth hydration, forms, file previews, data tables, and type checking.

## Standard Stack

| Concern | Choice | Role |
| :--- | :--- | :--- |
| Routing / SSR | TanStack Start + TanStack Router | Type-safe routes, `validateSearch` URL state, `defaultPreload: 'intent'` |
| Server state | `@tanstack/react-query` | Per-request `QueryClient` via router context |
| HTTP | `axios` | Typed client factory with auth header interceptor and normalized errors |
| Client state | `zustand` | Ephemeral UI state and mirrored auth session only |
| Forms & validation | `react-hook-form` + `@hookform/resolvers` + `zod` | Shared schemas across forms and validation |
| UI & icons | shadcn/ui (`base-nova`) + ReUI (`@reui`), `lucide-react`, `react-icons` | `lucide-react` v1 dropped brand icons; use `react-icons` for GitHub/X/LinkedIn |
| Data tables | `@tanstack/react-table` | Server-paginated searchable/filterable queues |
| Dates / debounce / toasts / theme | `date-fns`, `use-debounce`, `sonner`, `next-themes` | Standard utilities; mount `<Toaster />` once at root |
| Type checking | `tsgo` (`@typescript/native-preview`) | Remove deprecated `baseUrl` from `tsconfig.json` |

## 1. Root Providers & Per-Request TanStack Query Client

Create a fresh `QueryClient` inside `getRouter()` and pass it through router context so server-cached data never leaks across users or SSR requests.

```ts
import { QueryClient } from '@tanstack/react-query'

export function createQueryClient() {
  return new QueryClient({
    defaultOptions: {
      queries: { staleTime: 60 * 1000, retry: 1, refetchOnWindowFocus: false },
      mutations: { retry: 0 },
    },
  })
}
```

Mount `ThemeProvider`, `QueryClientProvider`, your auth sync component (`<AuthSync />`), and `sonner`'s `<Toaster />` once in `__root.tsx`.

## 2. SSR-Safe API Client Factory & Error Formatting

Create an Axios factory that accepts a base URL (from `import.meta.env.VITE_API_URL` or shared config) and reads the auth token lazily in a client-only request interceptor so tokens never bleed across SSR requests.

```ts
import axios, { isAxiosError } from 'axios'

export function createApiClient(
  baseUrl: string,
  getToken?: () => string | undefined,
) {
  const client = axios.create({
    baseURL: baseUrl,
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

export function getApiErrorMessage(error: unknown): string {
  if (isAxiosError(error)) {
    const data = error.response?.data as
      | { message?: string; errors?: Record<string, string | { message?: string }> }
      | undefined
    const fieldErrors = data?.errors
      ? Object.values(data.errors)
          .map((value) => (typeof value === 'string' ? value : value?.message))
          .filter((msg): msg is string => Boolean(msg))
      : []
    if (fieldErrors.length > 0) return fieldErrors.join(' ')
    return data?.message || error.message
  }
  if (error instanceof Error) return error.message
  return 'Something went wrong. Please try again.'
}
```

## 3. Auth Session Mirroring (Zustand) & Hydration Readiness

When your auth token lives in client storage (`localStorage` or an external origin), SSR renders logged-out until client hydration completes.

- Track a `ready` boolean in the Zustand store so protected routes wait for initial sync before redirecting.
- Keep Zustand strictly for session mirror and ephemeral UI state — put fetched server data in TanStack Query.
- Wire your auth provider/token source inside a root-mounted `<AuthSync />` component.

```ts
import { create } from 'zustand'

export interface AuthUser {
  id: string
  email?: string
  role?: string
  [key: string]: unknown
}

interface AuthState {
  token: string
  user: AuthUser | null
  isValid: boolean
  ready: boolean
  setSession: (session: { token: string; user: AuthUser | null; isValid: boolean }) => void
  clearSession: () => void
}

export const useAuthStore = create<AuthState>()((set) => ({
  token: '',
  user: null,
  isValid: false,
  ready: false,
  setSession: ({ token, user, isValid }) =>
    set({ token, user, isValid, ready: true }),
  clearSession: () =>
    set({ token: '', user: null, isValid: false, ready: true }),
}))
```

## 4. Protected Routes, Safe Redirects & Role Gating

Prevent open redirects and infinite `/login?redirect=/login?...` loops:

```ts
export function isSafeRedirect(path: string | undefined): path is string {
  return (
    typeof path === 'string' &&
    path.startsWith('/') &&
    !path.startsWith('//') &&
    !path.startsWith('/login')
  )
}
```

In `<RequireAuth>`:
1. Render a loading skeleton while `!ready || !isValid`.
2. Track `const redirected = useRef(false)` so the redirect effect runs **at most once per mount** (reacting to live location changes nests `?redirect=` infinitely).
3. Redirect unauthenticated admin routes (e.g. `/admin*`) to `/admin/login?redirect=...`, and regular protected routes to `/login?redirect=...`.
4. Gate admin/privileged layouts **before** rendering child routes so restricted queries never fire for unauthorized users.
5. After login or profile updates, verify role/access immediately and refresh the session mirror if the backend updates user claims.

## 5. Forms, Validation & File Uploads

- Pair `react-hook-form` with `@hookform/resolvers/zod` and share Zod schemas between forms and payload validation.
- **Controlled UI primitives (`base-nova` / Base UI):** wrap `Select`, `Switch`, and `Checkbox` in React Hook Form's `<Controller>`.
- **Empty optional fields:** serialize cleared optional values explicitly (`""`, `[]`, empty link strings) so updates actually clear stored values rather than omitting keys.
- **Multi-file uploads:** send `FormData` and explicitly handle/document whether editing replaces or appends existing files.
- **Timezones:** use `Intl.supportedValuesOf('timeZone')` for native timezone datalists instead of bundling a large static list.
- **Auth UX helpers:** add a resend cooldown timer on OTP/verification forms, and only render dev-only preview codes when explicitly returned by the backend in dev mode.

## 6. Protected File & Document Previews

Never expose raw private file URLs for sensitive documents (e.g. KYC, invoices, private attachments):

1. Fetch via the authenticated Axios client with `responseType: 'blob'`.
2. Create an object URL (`URL.createObjectURL(blob)`) for inline image/PDF preview or download.
3. Call `URL.revokeObjectURL(url)` on dialog close or component unmount to avoid memory leaks.

## 7. Server-Paginated Data Tables & URL State

Standard pattern for searchable, filterable tables across dashboards and admin queues:

- Drive `page`, `q`, `status`, and facet filters from TanStack Router `validateSearch` so links are shareable and survive refresh.
- Wrap `@tanstack/react-table` in a reusable component (in `@tanstack/react-table` v9, legacy column defs/hook live at `@tanstack/react-table/legacy`: `useLegacyTable`, `getCoreRowModel`, `LegacyColumnDef`).
- Debounce search input with `useDebounce(localSearch, 300)` and sync external URL `searchValue` back to local state.
- Set `manualPagination: true` and pass `pageCount: Math.max(totalPages, 1)`.
- Always render four distinct states:
  1. **Loading skeleton** matching the real table layout
  2. **Error alert** with a retry button
  3. **Empty state** message
  4. **Data rows**
- Use status-aware row actions (hide approve/reject buttons on already-processed items; show reviewer/timestamp instead).
- Confirm destructive actions with a modal containing a reason input and pending state.

## 8. TypeScript & Tooling

- Use `tsgo` (`@typescript/native-preview`) for fast type checking.
- Omit deprecated `baseUrl` from `tsconfig.json` when using `tsgo`.
- Use `react-icons` for brand icons (GitHub, X, LinkedIn, etc.) alongside `lucide-react` v1+.
- Mount `<Toaster />` from `sonner` once at the root so route transitions never drop toasts.

## Checklist

- [ ] `QueryClient` is instantiated per router/request inside `getRouter()`.
- [ ] Axios client attaches auth tokens only in the browser and formats field/general errors consistently.
- [ ] Auth store exposes a `ready` flag; `<RequireAuth>` waits for `ready`, guards redirects with a ref, and validates targets with `isSafeRedirect()`.
- [ ] Privileged layouts gate children before firing restricted queries.
- [ ] Base UI `Select`, `Switch`, and `Checkbox` inputs are wrapped in `<Controller>`.
- [ ] Protected documents are fetched as authenticated `Blob`s and object URLs are revoked on close.
- [ ] Table filters, search, and page live in URL search params with loading, error (+ retry), empty, and row states.
- [ ] `tsconfig.json` omits `baseUrl` when type checking with `tsgo`.
