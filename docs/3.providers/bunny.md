---
title: bunny.net
description: Nuxt Image with Bunny Optimizer integration.
links:
  - label: Source
    icon: i-simple-icons-github
    to: https://github.com/nuxt/image/blob/main/src/runtime/providers/bunny.ts
    size: xs
---

Integration between [Bunny Optimizer](https://bunny.net/optimizer/) and the image module.

::warning
Before using this provider, open your Pull Zone's **Optimizer** tab in the [bunny.net dashboard](https://dash.bunny.net), enable it, and turn on **Dynamic Image API**. Without it, the Pull Zone serves the original image and ignores the modifiers.
::

To use this provider you just need to specify the URL of your Pull Zone:

```ts [nuxt.config.ts]
export default defineNuxtConfig({
  image: {
    bunny: {
      baseURL: 'https://my-zone.b-cdn.net'
    }
  }
})
```

## Modifiers

All the default modifiers from [Bunny's Dynamic Image API](https://bunny.net/docs/optimizer/dynamic-images/overview) are available. Bunny-specific modifiers use camelCase names, such as `aspectRatio`, `cropGravity` and `autoOptimize`.

```vue
<NuxtImg
  provider="bunny"
  src="/bunny1.jpg"
  width="1000"
  :quality="80"
  :modifiers="{ aspectRatio: '16:9', sharpen: true }"
/>
```

::tip
[`@bunny.net/nuxt-optimizer`](https://github.com/jamie-at-bunny/optimizer-adapters/tree/main/packages/nuxt-optimizer) is a module from bunny.net that builds on Nuxt Image and makes Bunny the default provider. It adds `fit` and `position` cropping, checks your Pull Zone settings, and types your Image Classes.
::
