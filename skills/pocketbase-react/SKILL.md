---
name: pocketbase-react
description: Integrate PocketBase with React applications using SSR-safe clients, dual SDK/Axios data access, TanStack Query, Zustand auth mirroring, protected routes, dual admin/superuser login, React Hook Form + Zod, file previews, and server-paginated TanStack Tables. Use when building or refactoring a PocketBase-backed React or TanStack Start frontend.
---

# PocketBase + React

Patterns for pairing a **React / TanStack Start** frontend with a **PocketBase** backend (including custom Go API endpoints).

## Standard Stack

| Concern | Choice | Role |
| :--- | :--- | :--- |
| Routing / SSR | TanStack Start + TanStack Router | Type-safe routes, `validateSearch` URL state, `defaultPreload: 'intent'` |
| Server state | `@tanstack/react-query` | Per-request `QueryClient` via router context |
| HTTP | `pocketbase` SDK + `axios` | SDK for standard collections, auth, realtime, files; Axios for custom Go endpoints and external APIs |
| Client state | `zustand` | Ephemeral UI state and mirrored auth session only |
| Forms & validation | `react-hook-form` + `@hookform/resolvers` + `zod` | Shared schemas across forms and validation |
| UI & icons | shadcn/ui (`base-nova`) + ReUI (`@reui`), `lucide-react`, `react-icons` | `lucide-react` v1 dropped brand icons; use `react-icons` for GitHub/X/LinkedIn |
| Data tables | `@tanstack/react-table` | Server-paginated admin/seller queues |
| Dates / debounce / toasts / theme | `date-fns`, `use-debounce`, `sonner`, `next-themes` | Standard utilities; mount `<Toaster />` once at root |
| Type checking | `tsgo` (`@typescript/native-preview`) | Remove deprecated `baseUrl` from `tsconfig.json` |

## 1. SSR-Safe PocketBase Client & Error Formatting

Never share a single mutable `PocketBase` instance across SSR requests. Export both a factory (for SSR/loaders) and a browser singleton (for client components).

```ts
import PocketBase, { ClientResponseError } from 'pocketbase'

export function createPocketBaseClient(baseUrl = getPocketBaseUrl()) {
  return new PocketBase(baseUrl)
}

let browserClient: PocketBase | null = null

export function getPocketBaseClient() {
  if (typeof window === 'undefined') {
    return createPocketBaseClient()
  }
  if (!browserClient) {
    browserClient = createPocketBaseClient()
  }
  return browserClient
}

export function getPocketBaseErrorMessage(error: unknown): string {
  if (error instanceof ClientResponseError) {
    const data = error.data as
      | { message?: string; data?: Record<string, { message?: string }> }
      | undefined
    const fieldErrors = data?.data
      ? Object.values(data.data)
          .map((value) => value?.message)
          .filter((msg): msg is string => Boolean(msg))
      : []
    if (fieldErrors.length > 0) return fieldErrors.join(' ')
    return data?.message || error.message
  }
  if (error instanceof Error) return error.message
  return 'Something went wrong. Please try again.'
}
```

Resolve the base URL from `VITE_PB_URL` with a fallback to the shared `app.config.json` `apiUrl`.

## 2. Dual-Client HTTP Pattern (SDK + Axios)

- Use **PocketBase SDK** for collection CRUD, auth methods, realtime subscriptions, and `pb.files.getURL(record, filename)`.
- Use a shared **Axios** instance for custom backend endpoints (e.g. `/api/app-info`, `/api/<app>/*`) and attach the PocketBase auth token in a client-only request interceptor:

```ts
import axios from 'axios'

export function createApiClient(baseUrl = getPocketBaseUrl()) {
  const client = axios.create({
    baseURL: baseUrl,
    timeout: 15_000,
    headers: { 'Content-Type': 'application/json' },
  })

  client.interceptors.request.use((config) => {
    if (typeof window !== 'undefined') {
      const token = getPocketBaseClient().authStore.token
      if (token && !config.headers.Authorization) {
        config.headers.Authorization = `Bearer ${token}`
      }
    }
    return config
  })

  return client
}
```

## 3. Per-Request TanStack Query Client

Create a fresh `QueryClient` inside `getRouter()` and pass it via router context so server-cached data never leaks across users or requests:

```ts
export function createQueryClient() {
  return new QueryClient({
    defaultOptions: {
      queries: { staleTime: 60 * 1000, retry: 1, refetchOnWindowFocus: false },
      mutations: { retry: 0 },
    },
  })
}
```

Mount `ThemeProvider`, `QueryClientProvider`, `AuthSync`, and `sonner`'s `<Toaster />` once in `__root.tsx`.

## 4. Auth Session Mirroring (Zustand) & Hydration

When PocketBase runs on a separate origin, the session lives in client storage (`localStorage`). SSR renders logged-out until hydration completes.

- Keep a `ready` boolean in the Zustand auth store so protected routes wait for initial sync before redirecting.
- Mirror `pb.authStore` via `onChange` from a root-mounted `<AuthSync />` component:

```ts
export const useAuthStore = create<AuthState>()((set) => ({
  token: '',
  record: null,
  isValid: false,
  ready: false,
  setSession: ({ token, record, isValid }) =>
    set({ token, record, isValid, ready: true }),
  clearSession: () =>
    set({ token: '', record: null, isValid: false, ready: true }),
}))

export function syncAuthFromPocketBase(): () => void {
  if (typeof window === 'undefined') return () => {}
  const pb = getPocketBaseClient()
  const apply = () =>
    useAuthStore.getState().setSession({
      token: pb.authStore.token,
      record: pb.authStore.record,
      isValid: pb.authStore.isValid,
    })
  apply()
  return pb.authStore.onChange(apply)
}

export function logout() {
  getPocketBaseClient().authStore.clear()
}
```

## 5. Protected Routes, Redirect Guard & Admin Login

Prevent open redirects and nested `/login?redirect=/login?...` loops:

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
1. Render a skeleton while `!ready || !isValid`.
2. Track `redirected = useRef(false)` so the redirect effect runs **at most once per mount** (reacting to live location changes nests `?redirect=` infinitely).
3. Route unauthenticated `/admin*` visits to `/admin/login?redirect=...`, and regular protected routes to `/login?redirect=...`.

For **dual admin/superuser login** on `/admin/login`:
- Toggle between `users` (checking `record.role === 'admin'`) and `_superusers` (`record.collectionName === '_superusers'`).
- Check `isAdminRecord(auth.record)` immediately after `authWithPassword`; if false, call `pb.authStore.clear()` and show an error toast.
- Never fire admin API queries from non-admin views — gate the layout before rendering child routes.

## 6. Auth Flows & Profile Updates

- **Register:** create the `users` record, sign in, and call `requestVerification(email)`.
- **Email verification / password reset:** point PocketBase templates at `/verify-email?token=...` and `/reset-password?token=...`; invoke `confirmVerification(token)` once on mount.
- **Phone OTP UI:** include a resend cooldown timer, OTP input, and display `devCode` only when returned by the backend in dev mode.
- **Profile edits:** update via PocketBase SDK, then call `authRefresh()` so the Zustand session mirror reflects updated fields. Store empty optional values explicitly (`""`, `[]`, empty link values).
- **Forms with Base UI (`base-nova`):** wrap `Select`, `Switch`, and `Checkbox` in React Hook Form's `<Controller>`. Use `FormData` for multi-image uploads (document whether editing replaces previous files). Use `Intl.supportedValuesOf('timeZone')` for native timezone datalists.

## 7. Files & Protected Document Previews

- **Public files / avatars:** use `pb.files.getURL(record, filename)`. When projecting public users through a SQL view (e.g. `public_profiles`), pass the view record so PocketBase resolves `/api/files/<view>/{id}/{filename}` under the view's `ViewRule`.
- **Protected documents (e.g. KYC files):** never expose direct PocketBase file URLs. Fetch via the authenticated Axios client as a `Blob` (`GET /api/<app>/admin/verification/{id}/document`), create an object URL for inline image/PDF preview or download, and revoke the object URL on dialog close.

## 8. Server-Paginated Data Tables & URL State

Standard pattern for searchable, filterable tables across admin and seller queues:

- Drive `page`, `q`, `status`, and facet filters from TanStack Router `validateSearch` so links are shareable and survive refresh.
- Wrap `@tanstack/react-table` with a reusable component (note: in `@tanstack/react-table` v9, legacy column defs/hook live at `@tanstack/react-table/legacy` — `useLegacyTable`, `getCoreRowModel`, `LegacyColumnDef`).
- Debounce search input with `useDebounce(localSearch, 300)` and sync external `searchValue` back to local state.
- Set `manualPagination: true` and pass `pageCount: Math.max(totalPages, 1)`.
- Always render four distinct states: **loading skeleton** (matching the real layout), **error alert with retry button**, **empty message**, and **table rows**.
- Use status-aware row actions (hide review buttons on already-processed items; show reviewer/timestamp instead) and confirm destructive actions with a modal containing a reason input and pending state.

## Checklist

- [ ] `createPocketBaseClient()` is used in SSR/loaders; `getPocketBaseClient()` is browser-only.
- [ ] Axios attaches `pb.authStore.token` on the client; standard CRUD stays on the PocketBase SDK.
- [ ] `QueryClient` is instantiated per router/request.
- [ ] `RequireAuth` waits for `ready`, guards redirects with a ref, and validates `redirect` with `isSafeRedirect()`.
- [ ] Profile mutations call `authRefresh()` to keep the auth store fresh.
- [ ] Protected files are fetched as authenticated blobs and never via public file URLs.
- [ ] Table filters, search, and page live in URL search params with loading/error/empty states.
- [ ] `tsconfig.json` omits `baseUrl` when typechecking with `tsgo`.
