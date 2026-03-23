# Aurelia 2 router (`@aurelia/router`)

Summary of the [routing hub](https://docs.aurelia.io/getting-to-know-aurelia/aurelia-router) and [defining routes](https://docs.aurelia.io/getting-to-know-aurelia/aurelia-router/fundamentals/configuring-routes). Use the official docs for viewports, transition plans, and full API detail.

## Registration

```typescript
import { RouterConfiguration } from '@aurelia/router';

new Aurelia()
  .register(RouterConfiguration.customize({
    useUrlFragmentHash: false,  // false = HTML5 history
    // historyStrategy, activeClass, basePath, etc.
  }))
  .app(MyApp)
  .start();
```

## Declaring routes (`@route` or static)

```typescript
import { route } from '@aurelia/router';
import { Home } from './home';
import { About } from './about';

@route({
  title: 'My App',
  routes: [
    { path: ['', 'home'], component: Home, title: 'Home' },
    { path: 'about', component: About, title: 'About' },
  ],
})
export class MyApp {}
```

Equivalent without decorator: `static title`, `static routes` on the class, or async/instance `getRouteConfig()` returning `IRouteConfig` (supports dynamic and lazy `import()` components).

## Template: viewport and links

```html
<nav>
  <a load="home">Home</a>
  <a load="about">About</a>
</nav>
<au-viewport></au-viewport>
```

Use `load` / `href` attributes from the router package for navigation that integrates with the history stack.

## Path parameters

- Required: `products/:id`
- Optional: `product/:id?`

Implement `IRouteViewModel` on routable components; route params appear as `Params` in lifecycle hooks (e.g. `canLoad(params)`, `loading(params)`).

```typescript
import { IRouteViewModel, Params } from '@aurelia/router';

export class Product implements IRouteViewModel {
  canLoad(params: Params): boolean {
    return Boolean(params.id);
  }
}
```

## Lifecycle hooks (order matters)

Typical guard/load/unload flow uses instance methods such as:

- `canLoad` — allow/deny navigation to this route (sync or async).
- `loading` — load data after navigation is accepted.
- `canUnload` — confirm leaving the route.
- `unloading` — cleanup.

Pair with router events (`IRouterEvents`) or `Router.addEventListener` for cross-cutting concerns (analytics, titles). Full hook list: [Routing lifecycle](https://docs.aurelia.io/getting-to-know-aurelia/aurelia-router/lifecycle-and-events/routing-lifecycle).

## Feature map (quick lookup)

| Need | Approach |
|------|----------|
| Hash vs pushState, base path | `RouterConfiguration.customize` / `RouterOptions` |
| Multiple areas / layouts | Named `<au-viewport name="...">` and route `viewport` config |
| Current route / imperative nav | Inject `IRouter`, `ICurrentRoute`, or use navigation APIs from docs |
| Lazy features | `component: () => import('./page').then(m => m.Page)` in route config |

## Related packages

State integration (Redux-style): `@aurelia/store` — see [store package](https://docs.aurelia.io/aurelia-packages/store).
