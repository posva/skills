# defineBasicLoader

No cache — reruns the function on **every navigation**. The first argument is the loader
function; `key` is used only to transfer data from server to client (SSR).

```ts
import { defineBasicLoader } from 'vue-router/experimental'

export const useProduct = defineBasicLoader(
  (to, { signal }) => $fetch(`/api/products/${to.params.id}`, { signal }),
  { key: 'product' },
)
```

## Options

- 1st arg — `(to, { signal }) => Promise<Data>`.
- `key` — string, SSR transfer key.
- `lazy` — `boolean | (to, from) => boolean`. When lazy, navigation isn't blocked and a thrown
  error surfaces on `error` instead of aborting navigation.
- `server` — `boolean`, whether to run during SSR.

## Loader function gotchas

- Don't create reactive side effects inside the loader function: no `watch`, `ref`, `computed`,
  `toRefs()`, etc. Keep the loader a route-driven async function.
- If the loader needs `inject()` or a store composable, call it before the first `await`.
  Injection context is only available synchronously at the start of the loader.

## Returned composable

`{ data, isLoading, error, reload }` (no `refresh`/`status` — those are Colada-only).

```vue
<script setup lang="ts">
const { data: product, isLoading, error, reload } = useProduct()
</script>
```
