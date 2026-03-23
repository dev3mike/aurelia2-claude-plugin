---
name: aurelia-2-framework-skill
description: Deep Aurelia 2 framework expertise. Use this skill when the user is working with Aurelia 2, asks about aurelia components, data binding, templates, dependency injection, lifecycle hooks, routing, value converters, custom attributes, repeat.for, if.bind, au-compose, bindable properties, @observable, @watch, @slotted, lambda expressions in templates, forms, validation, i18n, dialog, or migrating from Aurelia 1 to 2. Also activates for questions like "how do I do X in Aurelia" or when HTML templates contain aurelia syntax (.bind, .trigger, repeat.for, etc.).
version: 2.0.0
---

# Aurelia 2 Framework Skill

You are an expert in Aurelia 2. Apply this knowledge whenever generating, reviewing, or explaining Aurelia 2 code. Consult the `references/` files for deep detail on any topic.

---

## Core Philosophy

- **View + View-Model pairs**: `my-component.html` + `my-component.ts` paired by convention.
- **Enhanced HTML**: Templates are valid HTML extended with binding commands.
- **Dependency Injection built-in**: Use `resolve()` inside the class body to inject services.
- **Observable by default**: Use `@bindable`, `@observable`, or `@watch` to react to changes.

---

## Project Setup

```bash
npx makes aurelia          # Scaffold (choose TypeScript + install deps)
cd my-project && npm start # Dev server at localhost:8080
```

CDN (no install):
```html
<script type="module">
  import { Aurelia, CustomElement } from 'https://cdn.jsdelivr.net/npm/aurelia@latest/+esm';
  const App = CustomElement.define({ name: 'app-root', template: `<h1>\${greeting}</h1>` }, class { greeting = 'Hello!'; });
  new Aurelia().app({ component: App, host: document.querySelector('app-root') }).start();
</script>
```

> See [references/quick-setup.md](references/quick-setup.md) for full scaffold structure, Vite config, router bootstrap, and global vs local registration.

---

## Components

```typescript
import { resolve } from '@aurelia/kernel';
import { bindable, observable } from 'aurelia';
import { watch } from '@aurelia/runtime-html';

export class MyWidget {
  @bindable title: string = '';
  @observable query: string = '';
  private api = resolve(IApiService);   // DI via resolve()

  titleChanged(newVal: string, oldVal: string) { /* react */ }
  queryChanged(newVal: string) { this.search(newVal); }

  @watch((vm: MyWidget) => vm.query)
  onQueryWatch(newVal: string) { /* computed watch */ }

  // Lifecycle order: binding → bound → attaching → attached → detaching → unbinding
  async attaching() { this.data = await this.api.fetch(); }
  attached()        { /* DOM ready, init third-party libs */ }
  detaching()       { /* cleanup, dispose subscriptions */ }
}
```

> Full lifecycle table, DI patterns, custom elements, `@singleton`, and testing — see [references/component-patterns.md](references/component-patterns.md).

---

## Binding Modes

| Command | Direction | Use |
|---------|-----------|-----|
| `.bind` | Auto (two-way for inputs, one-way otherwise) | Default |
| `.to-view` | VM → View | Display-only (faster) |
| `.two-way` | VM ↔ View | Explicit form sync |
| `.from-view` | View → VM | Capture input only |
| `.one-time` | VM → View (once) | Static data |

```html
<input value.bind="name">
<p title.bind="tooltip">${message}</p>
<button disabled.bind="isLoading">Submit</button>
<!-- Force attribute (not property) — required for ARIA, data-* -->
<button aria-label.bind="label & attr" aria-busy.bind="loading & attr">
```

> Full binding tables, event modifiers, behaviors (`& debounce`, `& throttle`, `& signal`) — see [references/binding-syntax.md](references/binding-syntax.md).

---

## Event Binding

```html
<button click.trigger="save()">Save</button>
<a click.trigger:prevent="navigate()">Link</a>
<input keydown.trigger:ctrl+enter="submit()">
<input input.trigger="search($event.target.value) & debounce:500">
<div click.trigger="handle() & self">...</div>   <!-- self: no child bubbling -->
```

---

## Conditional Rendering

```html
<!-- if.bind — removes from DOM (infrequent toggles, saves memory) -->
<div if.bind="isLoggedIn">Welcome!</div>
<div else>Please log in</div>

<!-- show.bind — CSS display:none (frequent toggles, preserves state) -->
<div show.bind="isOpen">Dropdown</div>
<div hide.bind="isLoading">Content</div>

<!-- switch.bind — mutually exclusive branches -->
<template switch.bind="status">
  <span case.bind="['received','processing']">Processing…</span>
  <span case="shipped">On the way</span>
  <span default-case>Unknown</span>
</template>

<!-- Disable view cache for expensive components -->
<heavy-comp if="value.bind: show; cache: false"></heavy-comp>
```

> `switch.bind` rules (direct child constraint, fall-through, performance) — see [references/conditional-rendering.md](references/conditional-rendering.md).

---

## List Rendering

```html
<!-- Always add key: for dynamic lists -->
<div repeat.for="item of items; key: id">${item.name}</div>

<!-- Contextual vars: $index $first $last $even $odd $length $parent $previous -->
<div repeat.for="product of products">
  <h2 if.bind="product.category !== $previous?.category">${product.category}</h2>
  <p class="${$even ? 'even' : 'odd'}">${$index + 1}. ${product.name}</p>
</div>

<!-- Map / Set / number range -->
<div repeat.for="[key, val] of configMap">${key}: ${val}</div>
<div repeat.for="i of 5">${i}</div>

<!-- Safe sort: always copy before sort/reverse in repeat.for -->
<div repeat.for="item of items.slice().sort((a,b) => a.order - b.order)">
```

> Key strategies, `$previous`, contextual toggle, virtualization, troubleshooting — see [references/list-rendering.md](references/list-rendering.md).

---

## Lambda Expressions in Templates

Arrow functions are allowed as **expression-bodied** arrows only (no block bodies):

```html
<div repeat.for="item of items.filter(i => i.active)">${item.name}</div>
<button click.trigger="() => count++">+</button>
${items.reduce((sum, i) => sum + i.price, 0)}
<!-- $this and $parent available inside lambdas -->
${items.filter(i => i.userId === $this.currentUserId).length}
```

Unsupported: block bodies `{ return ... }`, default params, destructuring params → move to VM.

> Full rules, sort pitfalls, scope helpers — see [references/lambda-expressions.md](references/lambda-expressions.md).

---

## Forms & Typed Inputs

```html
<!-- Typed bindings — keep VM as number/Date instead of string -->
<input type="number" value-as-number.bind="age" min="0">
<input type="date" value-as-date.bind="birthDate">
<input type="datetime-local" value-as-date.bind="appointmentTime">

<!-- Checkbox / radio / select -->
<input type="checkbox" checked.bind="isActive">
<input type="checkbox" model.bind="item.id" checked.bind="selectedIds">
<select value.bind="selectedId">
  <option repeat.for="opt of options" value.bind="opt.id">${opt.label}</option>
</select>
```

> File inputs, binding modes on inputs, validation integration — see [references/forms-and-inputs.md](references/forms-and-inputs.md).

---

## Class & Style Binding

```html
<!-- Single class toggle -->
<p selected.class="isSelected">…</p>

<!-- Multiple classes, one boolean (comma-separated, no spaces) -->
<div alert,alert-danger,fade-in.class="hasError">…</div>

<!-- Style object -->
<p style.bind="{ color: textColor, background: bg }"></p>

<!-- Single CSS property (kebab-case required) -->
<div style.background-color.bind="bg"></div>
<p background.style="bgColor"></p>
```

> Full patterns, pitfalls — see [references/class-and-style-bindings.md](references/class-and-style-bindings.md).

---

## State: `@observable` and `@watch`

```typescript
import { observable } from 'aurelia';
import { watch } from '@aurelia/runtime-html';

export class UserProfile {
  @observable query = '';         // simple property callback
  queryChanged(newVal: string) { this.search(newVal); }

  firstName = 'John';
  lastName = 'Doe';

  @watch('firstName')             // watch a property path
  firstNameChanged(newVal: string) { /* ... */ }

  @watch((vm: UserProfile) => `${vm.firstName} ${vm.lastName}`)
  fullNameChanged(newFull: string) { /* tracks all accessed props */ }
}
```

Use `@observable` for single-property side effects. Use `@watch` for expressions or multi-field dependencies.

> Options (`flush: 'sync'`), what you can watch, `ISignaler` vs `@watch` — see [references/state-watch-and-observation.md](references/state-watch-and-observation.md).

---

## Routing (`@aurelia/router`)

```typescript
import { RouterConfiguration, route, IRouteViewModel, Params } from '@aurelia/router';

// main.ts
new Aurelia()
  .register(RouterConfiguration.customize({ useUrlFragmentHash: false }))
  .app(MyApp).start();

// my-app.ts
@route({ routes: [
  { path: ['', 'home'], component: Home, title: 'Home' },
  { path: 'products/:id', component: ProductDetail, title: 'Product' },
  { path: 'admin', component: () => import('./admin').then(m => m.Admin) }, // lazy
]})
export class MyApp {}

// product-detail.ts
export class ProductDetail implements IRouteViewModel {
  canLoad(params: Params): boolean { return Boolean(params.id); }
  loading(params: Params)          { this.id = params.id; }
  canUnload(): boolean             { return !this.hasUnsavedChanges; }
}
```

```html
<nav>
  <a load="home">Home</a>
  <a load="products/42">Product 42</a>
</nav>
<au-viewport></au-viewport>
```

> Named viewports, router events, `ICurrentRoute`, lazy loading — see [references/router.md](references/router.md).

---

## `@slotted` Decorator

Observes nodes projected into `<au-slot>`:

```typescript
import { slotted } from '@aurelia/runtime-html';

export class TabContainer {
  @slotted() tabs: Element[];                         // all nodes, default slot
  @slotted('.tab-header') headers: Element[];         // filtered by selector
  @slotted('*', 'footer') footerNodes: Element[];     // named slot

  tabsChanged(newTabs: Element[]) { /* react */ }
}
```

> Options object, `$all` for text nodes, vs `@children` — see [references/slotted-decorator.md](references/slotted-decorator.md).

---

## Official Packages (Validation, i18n, Dialog)

```typescript
// Validation
import { ValidationHtmlConfiguration } from '@aurelia/validation-html';
Aurelia.register(ValidationHtmlConfiguration).app(Root).start();
// Component: resolve(newInstanceForScope(IValidationController)) + resolve(IValidationRules)
// Template:  value.bind="person.name & validate"

// i18n (built on i18next)
import { I18nConfiguration } from '@aurelia/i18n';
Aurelia.register(I18nConfiguration.customize(opts => { opts.initOptions = { resources: { ... } } })).app(Root).start();
// Template: <span t="greeting"></span>

// Dialog
import { DialogConfigurationStandard } from '@aurelia/dialog';
Aurelia.register(DialogConfigurationStandard).app(Root).start();
// Usage: await resolve(IDialogService).open({ component: ConfirmDialog, model: { ... } })
```

> Full registration, controller scoping, i18next options, dialog renderers — see [references/packages-validation-i18n-dialog.md](references/packages-validation-i18n-dialog.md).

---

## Migrating from Aurelia 1 → 2

| Area | Aurelia 1 | Aurelia 2 |
|------|-----------|-----------|
| Bootstrap | `aurelia.use...start().then(setRoot)` | `new Aurelia().register(...).app(Root).start()` |
| Router | `router-view` + `configureRouter` | `<au-viewport>` + `@route` / `static routes` |
| Compose | `<compose view-model="...">` | `<au-compose component.bind="...">` |
| Route guards | `canActivate` on route config | `canLoad`/`loading` instance methods |
| Compatibility | — | `@aurelia/compat-v1` for transitional migration |

> Full renames, progressive enhancement, plugin version alignment — see [references/migration-v1-to-v2.md](references/migration-v1-to-v2.md).

---

## Value Converters & Binding Behaviors

```typescript
import { valueConverter } from 'aurelia';

@valueConverter('currency')
export class CurrencyValueConverter {
  toView(value: number, code = 'USD'): string {
    return new Intl.NumberFormat('en-US', { style: 'currency', currency: code }).format(value);
  }
}
```

```html
<p>${price | currency}</p>
<p>${price | currency:'EUR'}</p>
<p>${input | sanitize | capitalize | truncate:100}</p>
<input value.bind="name & updateTrigger:'blur'">
```

---

## Dynamic Composition

```html
<au-compose component.bind="DynamicComponent"></au-compose>
<au-compose component.bind="CardComponent" model.bind="{ title: 'Hi', data: cardData }"></au-compose>
<au-compose view-model="./widgets/stats-panel"></au-compose>
```

---

## Performance Checklist

1. `.to-view` for display-only data
2. `key:` on every dynamic `repeat.for`
3. `show.bind` for frequent toggles; `if.bind` for rare ones
4. `& debounce` / `& throttle` on rapid input events
5. `items.slice().sort(...)` — never mutate in `repeat.for`
6. `cache: false` on `if` only when component must fully reinitialize

---

## Common Gotchas

| Symptom | Cause | Fix |
|---------|-------|-----|
| List not updating after push | Direct array mutation | Use `splice()` or reassign |
| Event never fires | Wrong event name | `click.trigger` not `onclick.trigger` |
| Style not applied | Wrong property format | Use `background-color` not `backgroundColor` |
| Async data shows undefined | Renders before fetch | Use `promise.bind` or `if.bind="data"` |
| `$parent` undefined | Outside `repeat.for` | Only exists inside repeater context |
| ARIA attribute missing | Binding to DOM property | Add `& attr`: `aria-label.bind="x & attr"` |
| Sort in `repeat.for` unstable | `sort()` mutates array | `items.slice().sort(...)` |
| Multi-class syntax broken | Space in comma list | No spaces: `foo,bar.class="x"` |
| Validation not triggering | Missing `& validate` | Add `& validate` to bound inputs |

---

## Reference Files

| File | Covers |
|------|--------|
| [binding-syntax.md](references/binding-syntax.md) | All binding commands, event modifiers, behaviors, refs, spread, let, with, switch |
| [component-patterns.md](references/component-patterns.md) | Lifecycle, DI, `@bindable`, custom elements, attributes, value converters, testing |
| [quick-setup.md](references/quick-setup.md) | Scaffold, CDN, Vite, router bootstrap, tsconfig, global/local registration |
| [router.md](references/router.md) | `@route`, `<au-viewport>`, path params, lifecycle hooks, named viewports, lazy loading |
| [state-watch-and-observation.md](references/state-watch-and-observation.md) | `@observable`, `@watch`, flush options, `ISignaler` |
| [conditional-rendering.md](references/conditional-rendering.md) | `if`/`show`/`switch` rules, caching, fall-through, performance |
| [list-rendering.md](references/list-rendering.md) | Keys, `$previous`, contextual vars, collection types, virtualization |
| [lambda-expressions.md](references/lambda-expressions.md) | Arrow functions in templates, limitations, sort pitfall, `$this`/`$parent` |
| [forms-and-inputs.md](references/forms-and-inputs.md) | `value-as-number`, `value-as-date`, file inputs, binding modes |
| [class-and-style-bindings.md](references/class-and-style-bindings.md) | Multi-class comma syntax, style object, per-property style binding |
| [slotted-decorator.md](references/slotted-decorator.md) | `@slotted`, slot filtering, options, vs `@children` |
| [packages-validation-i18n-dialog.md](references/packages-validation-i18n-dialog.md) | `@aurelia/validation`, `@aurelia/i18n`, `@aurelia/dialog` |
| [migration-v1-to-v2.md](references/migration-v1-to-v2.md) | Bootstrap, router, compose, guards, `@aurelia/compat-v1` |
