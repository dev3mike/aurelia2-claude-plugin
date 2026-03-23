# Migrating from Aurelia 1 to Aurelia 2

Condensed from the official [cheat sheet](https://docs.aurelia.io/migrating-to-aurelia-2/cheat-sheet). Use the full migration guide for exhaustive renames and edge cases.

## High-level mapping

| Area | Aurelia 1 | Aurelia 2 |
|------|-----------|-----------|
| Bootstrap | `aurelia.use...start().then(setRoot)` | `Aurelia.register(...).app(AppRoot).start()` (often `async`/`await`) |
| Router | `router-view` + `configureRouter` | `<au-viewport>`, `@route` / `static routes`, `RouterConfiguration` from `@aurelia/router` |
| Compose | `<compose view-model="...">` | `<au-compose>` with imported class, dynamic import, or module factory — no `PLATFORM.moduleName` |
| Task queue | `aurelia-task-queue` `TaskQueue` | `queueTask`, `queueAsyncTask`, `queueRecurringTask`, `runTasks` |
| Compatibility | — | `@aurelia/compat-v1` can ease template migration (`delegate`/`call`, legacy compose, etc.) |

## Bootstrap (typical)

```typescript
import { Aurelia } from 'aurelia';
import { AppRoot } from './app-root';

await new Aurelia()
  .register(/* RouterConfiguration, plugins */)
  .app({ component: AppRoot, host: document.querySelector('app-root') })
  .start();
```

## Enhance (progressive enhancement)

`aurelia.enhance({ component, host })` can hydrate arbitrary DOM regions — useful for incremental adoption (see cheat sheet “Script tag - enhance” and multi-root examples).

## Router mental model

- Routes are declared on routable components (`@route` or static / `getRouteConfig`).
- Lifecycle guards are **instance methods** on the routable component (`canLoad`, `loading`, `canUnload`, `unloading`, etc.) — not a separate `configureRouter` object.
- Navigation uses router-provided attributes (`load`, `href`) and `<au-viewport>`.

## When stuck

1. Read [Migrating to Aurelia 2](https://docs.aurelia.io/migrating-to-aurelia-2/migrating-to-aurelia-2).
2. Consider `@aurelia/compat-v1` for a transitional period.
3. Align plugin versions: validation, i18n, and dialog have v2-specific packages and registration APIs (`ValidationHtmlConfiguration`, `I18nConfiguration`, `DialogConfigurationStandard`, …).
