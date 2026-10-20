# Setup

## Dependencies

The basic loader needs nothing beyond `vue-router` (v5+). The Colada loader needs Pinia +
Pinia Colada:

```sh
pnpm add -D pinia @pinia/nuxt @pinia/colada @pinia/colada-nuxt
```

## DataLoaderPlugin (required for ALL loaders)

Install it before/with the router via a Nuxt plugin:

```ts
// app/plugins/data-loaders.ts
import { DataLoaderPlugin, type DataLoaderPluginOptions } from 'vue-router/experimental'

export default defineNuxtPlugin({
  name: 'data-loaders',
  dependsOn: ['nuxt:router'],
  setup(nuxtApp) {
    nuxtApp.vueApp.use(DataLoaderPlugin, {
      router: nuxtApp.vueApp.config.globalProperties.$router,
      isSSR: import.meta.server,
    } satisfies DataLoaderPluginOptions)
  },
})
```

## nuxt.config — modules (Colada only)

Order matters: Pinia must be registered before Pinia Colada.

```ts
export default defineNuxtConfig({
  modules: [
    '@pinia/nuxt',
    '@pinia/colada-nuxt',
  ],
})
```

`@pinia/colada-nuxt` makes Colada **SSR work automatically — hydration won't trigger an extra
fetch**. (The basic loader has no Nuxt payload wiring, so it re-runs once on client hydration;
that's fine since it reruns on every navigation anyway.)

## colada.options.ts (optional defaults)

```ts
// colada.options.ts (project root)
import type { PiniaColadaOptions } from '@pinia/colada'

export default {
  queryOptions: { staleTime: 1000 * 30 },
} satisfies PiniaColadaOptions
```
