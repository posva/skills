# defineColadaLoader

Backed by `@pinia/colada`: cached, deduplicated, SSR-friendly. The `key` is the `useQuery`
key, so it can be invalidated by `useMutation()`.

```ts
import { defineColadaLoader } from 'vue-router/experimental/pinia-colada'

export const useProduct = defineColadaLoader({
  key: to => ['products', to.params.id],
  query: (to, { signal }) => $fetch(`/api/products/${to.params.id}`, { signal }),
  staleTime: 1000 * 60, // optional: keep data fresh 1 min before refreshing on navigation
})
```

## Options

- `key` — `EntryKey` or `to => EntryKey` (array). Shared with `useQuery`; invalidatable via mutations.
- `query` — `(to, { signal }) => Promise<Data>`. Pass `signal` to the fetch for abort-on-cancel.
- `staleTime` — ms the data stays "fresh"; `0` refetches on every route change.
- also `lazy`, `server` (see basic loader semantics).

## Behavior

- **Tracked route props:** `query` only refreshes when the `to` properties it *reads* change.
  Reading `to.params.id` ⇒ refresh on `id` change, not on unrelated `to.query`/`to.hash` changes.
- **Refresh vs refetch:** navigation *refreshes* (respects cache/`staleTime`) rather than
  hard-refetching.

## Query function gotchas

- Don't create reactive side effects inside the `query` function: no `watch`, `ref`, `computed`,
  `toRefs()`, etc. Keep the loader a route-driven async function.
- If the loader needs `inject()` or a store composable, call it before the first `await`.
  Injection context is only available synchronously at the start of the loader.

## Returned composable

Baseline `{ data, isLoading, error, reload }` **plus**: `refresh`, `refetch`, `status`,
`asyncStatus`, `state`, `isPending`.

- `data` — the loaded value (may be `undefined` until first load).
- `refresh()` — re-run respecting cache; `reload()`/`refetch()` — force.
