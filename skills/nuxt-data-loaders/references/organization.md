# Organizing & sharing loaders

## The rule

The router only awaits a loader that is **exported from the page component** for the matched
route. If a loader is only imported into a regular component, the router won't run/await it.

## Shared loader in its own file

Define shared loaders in a standalone file, then **re-export** from each page that uses them:

```ts
// app/loaders/quote.ts
import { defineColadaLoader } from 'vue-router/experimental/pinia-colada'

export const useQuote = defineColadaLoader({
  key: to => ['quotes', to.params.id],
  query: (to, { signal }) => $fetch(`/api/quotes/${to.params.id}`, { signal }),
})
```

```vue
<!-- app/pages/quotes/[id].vue -->
<script lang="ts">
import { useQuote } from '~/loaders/quote'
export { useQuote } // re-export → router awaits it for this route
</script>

<script setup lang="ts">
const route = useRoute()
const id = computed(() => Number(route.params.id))
</script>

<template>
  <NuxtLink :to="`/quotes/${id + 1}`">Next</NuxtLink>
  <TheQuote /> <!-- data is consumed in the child -->
</template>
```

## Consuming in a child component

A non-page component just imports and calls the loader — **no re-export needed there**. The
request is shared/deduplicated with the page that exports it.

```vue
<!-- app/components/TheQuote.vue -->
<script setup lang="ts">
import { useQuote } from '~/loaders/quote'
const { data: quote, isLoading, error } = useQuote()
</script>
```

**Key point:** the loader must still be exported from the *page*, even though only the child
reads the data. The child alone is not enough for the router to connect it.
