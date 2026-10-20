---
name: nuxt-data-loaders
description: Fetch data in Nuxt pages with Vue Router data loaders (defineBasicLoader / defineColadaLoader) instead of useFetch/useAsyncData. Use when adding or replacing data fetching in Nuxt pages with route-driven loaders, wiring the DataLoaderPlugin, choosing between the basic and Pinia Colada loaders, or sharing a loader across components.
---

# Nuxt Data Loaders

Vue Router **data loaders** attach data fetching to a route: the loader runs inside a
navigation guard (and on the server) and the page renders only once the data is ready.

## Mental model (the non-obvious parts)

1. **Loaders are route-driven.** The reactive input comes from the route (`to.params` /
   `to.query`), never from a local `ref`. To refetch, **navigate** (e.g. `/products/2`).
   Move any "current id" state onto the route as a dynamic param.
2. **A loader must be `export`ed from the page component** that uses it, or the router
   won't await it. Setup just destructures it — **no `await` in `setup`** and no
   loading flash on first paint.
3. **Loader functions are not reactive setup.** Don't create reactive side effects (`watch`,
   `ref`, `computed`, etc.) inside a loader. If you need `inject()` or stores, call them before
   the first `await`.
4. **Two implementations, same baseline API.** Pick per [references/selecting.md](references/selecting.md).

## Setup (once per app)

Install the plugin + (for Colada) Pinia. See **[references/setup.md](references/setup.md)** for
the deps, the `DataLoaderPlugin` Nuxt plugin, `nuxt.config` modules, and `colada.options.ts`.

Imports (Vue Router 5 core):

```ts
import { defineBasicLoader } from 'vue-router/experimental'
import { defineColadaLoader } from 'vue-router/experimental/pinia-colada'
```

## Minimal example (Pinia Colada — recommended)

```ts
// app/loaders/product.ts
import { defineColadaLoader } from 'vue-router/experimental/pinia-colada'

export const useProduct = defineColadaLoader({
  key: to => ['products', to.params.id],          // → useQuery key, invalidatable by useMutation
  query: (to, { signal }) => $fetch(`/api/products/${to.params.id}`, { signal }),
})
```

```vue
<!-- app/pages/products/[id].vue -->
<script lang="ts">
import { useProduct } from '~/loaders/product'
export { useProduct } // REQUIRED so the router connects & awaits the loader for this page
</script>

<script setup lang="ts">
const { data: product, isLoading, error } = useProduct()
</script>

<template>
  <NuxtLink :to="`/products/${Number($route.params.id) + 1}`">Next</NuxtLink>
  <p v-if="isLoading && !product">Loading…</p>
  <pre v-else-if="error">{{ error }}</pre>
  <pre v-else>{{ product }}</pre>
</template>
```

## References

- **[references/setup.md](references/setup.md)** — deps, plugin, `nuxt.config`, Colada SSR wiring.
- **[references/colada.md](references/colada.md)** — `defineColadaLoader` options, behavior, returned API.
- **[references/basic.md](references/basic.md)** — `defineBasicLoader` (reruns every navigation).
- **[references/organization.md](references/organization.md)** — the export-from-page rule, separate
  loader files, and consuming a loader in a child component (cross-component sharing).
- **[references/selecting.md](references/selecting.md)** — basic vs Colada decision.

## Docs

Current docs: `https://router.vuejs.org/data-loaders/` (append `.md` for LLM markdown).
`uvr.esm.is/data-loaders/*` is the OLD version — do not use.
