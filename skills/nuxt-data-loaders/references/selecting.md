# Basic vs Pinia Colada

| | `defineBasicLoader` | `defineColadaLoader` |
|---|---|---|
| Import | `vue-router/experimental` | `vue-router/experimental/pinia-colada` |
| Cache | none — reruns every navigation | cached by `key`, deduplicated |
| Extra deps | none | pinia + @pinia/colada (+ nuxt modules) |
| `key` | string, SSR transfer only | `useQuery` key; invalidatable by `useMutation()` |
| Refresh control | — | `staleTime`, tracked route props |
| Returned extras | — | `refresh`, `refetch`, `status`, `state`, `isPending` |
| Nuxt SSR hydration | re-runs once on client | no extra fetch (via `@pinia/colada-nuxt`) |

**Default to Colada** for anything cached, shared across components, or invalidated by
mutations. Use **basic** for one-off, always-fresh page data with no extra dependencies.
