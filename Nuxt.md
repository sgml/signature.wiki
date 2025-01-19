## API
* "nuxt" "context" "route" "name" site:v2.nuxt.com middleware

## ENV
### NUXT_TARGET:

```
{
  "scripts": {
    "generate": "cross-env NUXT_TARGET=static nuxt generate"
  },
  "devDependencies": {
    "cross-env": "^7.0.3"
  }
}
```

## Markdown
* https://content.nuxtjs.org/writing/
* https://content.nuxtjs.org/v1/getting-started/writing/
* https://nuxtjs.org/blog/creating-blog-with-nuxt-content
* https://github.com/topics/nuxt-content

## Cookbook
* https://typescript.nuxtjs.org/cookbook/components/
* https://v2.nuxt.com/docs/features/component-discovery/

## CVEs
* https://www.cisa.gov/search?g=nuxt

## Storybook 
* https://davidwalsh.name/?s=nuxt
* https://github.com/nuxt-community/storybook

## Release Notes / Changelogs
* https://nuxtjs.org/guide/release-notes/
* https://github.com/nuxt-community/auth-module/blob/dev/CHANGELOG.md
* https://github.com/nuxt-community/nuxt-i18n/blob/master/CHANGELOG.md
* https://github.com/vuejs/vue/releases

## Async Utilities
<pre>
  async timeout(context, payload) {
    console.warn('waiting', payload)
    await new Promise((resolve) => setTimeout(resolve, payload))
  }

  async foo(context) {
    await context.dispatch('timeout', 1000)
  }
</pre>

## i18N Utilities
<pre>
// each param replaces the literal; $route is used instead of this.$route
// for each iteration of foo, use foo.id to get the unique URL
localePath({
  name: 'slug-foos-foo-fooid',
  params: { slug: $route.params.slug, fooid: foo.id }
})
</pre>

## Nginx
* https://www.digitalocean.com/community/tutorials/how-to-secure-a-containerized-node-js-application-with-nginx-let-s-encrypt-and-docker-compose

## Config
https://vuejs.org/v2/guide/deployment.html

https://vue-loader.vuejs.org/guide/pre-processors.html

https://nuxtjs.org/faq/nginx-proxy/

https://www.digitalocean.com/community/tutorials/implementing-authentication-in-nuxtjs-app

https://vuejs-templates.github.io/webpack/structure.html

https://github.com/vuejs/vuejs.org/blob/master/src/v2/guide/components-edge-cases.md#x-templates

https://vuejsdevelopers.com/2017/03/24/vue-js-component-templates/

https://github.com/vuejs/vue/blob/master/examples/tree/index.html

https://stackoverflow.blog/2020/03/25/tracking-down-performance-pitfalls-in-vue-js/?cb=1

https://markus.oberlehner.net/blog/accessible-custom-vue-form-select-component-simple-but-advanced/

https://www.optasy.com/blog/are-there-any-strong-reasons-not-use-nuxtjs-7-issues-might-discourage-you-choosing-it

https://dev.to/vuevixens/dockerise-your-nuxt-ssr-app-like-a-boss-a-true-vue-vixens-story-4mm6

https://jonathanmh.com/deploying-a-nuxt-js-app-with-docker/

https://nuxtjs.org/api/nuxt/

## Routing

https://nuxtjs.org/api/components-nuxt-child/

https://zaengle.com/blog/named-routes-in-nuxt

https://router.vuejs.org/guide/essentials/navigation.html

https://farnabaz.ir/@farnabaz/reveal-hidden-capabilities-of-nuxt-router/

https://css-tricks.com/creating-dynamic-routes-in-a-nuxt-application/

https://blog.pusher.com/demystifying-page-transitions-nuxt/

https://nuxt-community.github.io/nuxt-i18n/routing.html

https://www.vuesnippets.com/

## Middleware
* https://levelup.gitconnected.com/how-to-test-nuxtjs-middleware-793a4fbd039d
* https://www.digitalocean.com/community/tutorials/implementing-authentication-in-nuxtjs-app
* https://dev.to/husteadrobert/how-to-use-global-navigation-guards-with-nuxt-middleware-and-why-you-absolutely-should-not-7bl
* https://dev.to/mrnaif2018/how-to-make-nuxt-auth-working-with-jwt-a-definitive-guide-9he
* https://auth.nuxtjs.org/guide/middleware.html
* https://nuxtjs.org/api/pages-middleware/

## Lifecycle
* https://markus.oberlehner.net/blog/renderless-vue-lifecycle-hook-components/
* https://css-tricks.com/methods-computed-and-watchers-in-vue-js/
* https://alligator.io/vuejs/component-lifecycle/

## Components
* https://adamwathan.me/renderless-components-in-vuejs/
* https://markus.oberlehner.net/blog/how-to-pre-render-vue-powered-websites-with-webpack/
* https://css-tricks.com/building-renderless-vue-components/
* https://vuejsdevelopers.com/2019/02/11/renderless-component-libraries/
* https://vuejs.org/v2/guide/components-edge-cases.html
* https://vuejs.org/v2/guide/components-slots.html
* https://css-tricks.com/using-scoped-slots-in-vue-js-to-abstract-functionality/
* https://vuejs.org/v2/cookbook/adding-instance-properties.html

## Guides
* https://www.smashingmagazine.com/2020/04/getting-started-nuxt/
* https://www.sitepoint.com/nuxt-js-universal-vue-js/
* https://www.storyblok.com/tp/nuxt-js-multilanguage-website-tutorial
* https://christopherkade.com/posts/nuxt-cheat-sheet
* https://www.vuemastery.com/pdf/Nuxtjs-Cheat-Sheet.pdf
* https://www.vuemastery.com/pdf/Vue-Essentials-Cheat-Sheet.pdf
* https://devhints.io/vue

## Sample Code
* https://jsfiddle.net/thebigsurf/sewvqspq/
* https://jsfiddle.net/szabi/davn5bbp/
* https://github.com/conradknapp/nuxt-news/blob/master/README.md
* https://github.com/arihantdaga/NuxtStarter/blob/master/src/client/plugins/axios.js
* https://github.com/mobilegurudevelopment/messaging-apis/blob/master/packages/messaging-api-slack/src/SlackOAuthClient.js
* https://github.com/nuxt-community/auth-module/blob/dev/src/inc/refresh-controller.ts

## Plugins
* https://www.codementor.io/@cedpoilly/why-and-how-i-created-my-first-vue-js-plugin-g4xhza3vx
* https://medium.com/@codebeast_/why-your-third-party-plugin-dont-work-in-nuxt-and-how-to-fix-it-d1a8caadf422


## buefy / Bulma
* https://github.com/buefy/buefy/blob/dev/CHANGELOG.md
* https://github.com/jgthms/bulma/blob/master/CHANGELOG.md
* https://github.com/buefy/buefy/blob/master/helper-json/tags.json
* https://github.com/vue-styleguidist/buefy-styleguide-example/blob/master/docs/pages/documentation/form/Checkbox.vue
* https://bulma.io/documentation/layout/section/https://bulma.io/documentation/components/card/
* https://bulma.io/documentation/layout/section/https://bulma.io/documentation/components/card/

## v-model
* https://dev.to/vue-storefront/vue-during-coffee-break-using-v-model-with-custom-components-3bo9

## pub/sub
* https://pusher.com/tutorials/vue-custom-events

## Internals
* https://hire.jonasgalvez.com.br/2019/apr/27/nuxt-the-hard-parts/
* https://techfindings.one/archives/tag/vue-js

## Reactivity
* https://philipdevblog.hashnode.dev/vue-3-reactivity-proxy-and-reflect
* https://www.vuemastery.com/courses/advanced-components/evan-you-on-proxies/

## References
* https://github.com/nuxt-community/awesome-nuxt
* https://awesomeopensource.com/projects/nuxtjs