# State, `@observable`, and `@watch`

Aurelia tracks template-relevant state through the binding system. For **imperative** reactions (logging, syncing non-DOM APIs, derived workflows), use `@observable` (change callbacks on a property) or `@watch` (expression or computed function). Official overview: [State & observation](https://docs.aurelia.io/getting-to-know-aurelia/state-and-observation).

## `@observable` (simple property callbacks)

```typescript
import { observable } from 'aurelia';

export class SearchBox {
  @observable query = '';

  queryChanged(newVal: string, oldVal: string): void {
    this.performSearch(newVal);
  }
}
```

Use when a single property drives side effects and you do not need to watch expressions.

## `@watch` (expressions and computed selectors)

Import the decorator from `@aurelia/runtime-html`:

```typescript
import { watch } from '@aurelia/runtime-html';

export class UserProfile {
  firstName = 'John';
  lastName = 'Doe';

  @watch('firstName')
  firstNameChanged(newName: string, oldName: string): void {
    // ...
  }

  @watch((vm) => `${vm.firstName} ${vm.lastName}`)
  fullNameChanged(newFull: string, oldFull: string): void {
    // Computed: re-runs when any accessed property changes
  }
}
```

### Lifecycle interaction

Watchers are active **after** `binding` and deactivate **before** `unbinding`. Changes during construction/teardown may not run callbacks.

### Options

`IWatchOptions.flush`: `'async'` (default, next microtask) vs `'sync'` (immediate).

### What you can watch

- Property paths: `'user.preferences.currency'`
- Array length: `'todos.length'`
- Symbols and numeric keys (advanced)
- Computed function `(vm) => ...` with automatic dependency tracking

## When to use which

| Situation | Prefer |
|-----------|--------|
| Template already shows the data | Usually nothing extra — bindings update the view |
| Single property → side effect | `@observable` + `*Changed` |
| Multiple fields / derived expression | `@watch` with function |
| Manual low-level observation | `observerLocator` APIs (advanced) |

## Signals vs watch

`ISignaler` + `& signal:'name'` on bindings forces re-evaluation of specific interpolations/converters when you dispatch a signal — orthogonal to `@watch`; use for cross-cutting “refresh” without changing a property.
