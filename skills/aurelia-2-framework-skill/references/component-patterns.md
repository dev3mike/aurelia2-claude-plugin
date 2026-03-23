# Aurelia 2 Component Patterns Reference

## Component Anatomy

Every Aurelia component is a pair of files (convention-based):

```
my-widget.ts     ← View-model (logic)
my-widget.html   ← View (template)
```

Aurelia auto-pairs them by matching file names. The class name does **not** need to match the file name, but by convention it does (PascalCase of the kebab-case file name).

---

## Component Lifecycle Hooks

Called in this order during **mounting**:

| Hook | When | Common Use |
|------|------|------------|
| `constructor` | Class instantiation | Call `resolve()` for DI |
| `created` | After constructor | Access `$controller` |
| `binding` | Before bindings are set up | Initialize from `@bindable` values |
| `bound` | All bindings connected | React to initial bound values |
| `attaching` | Before DOM insertion | Async pre-mount operations |
| `attached` | Element is in the DOM | DOM access, third-party lib init |

Called in this order during **unmounting**:

| Hook | When | Common Use |
|------|------|------------|
| `detaching` | Before DOM removal | Stop observers, save state |
| `unbinding` | Bindings being torn down | Cancel subscriptions |

```typescript
export class MyComponent {
  // Sync or async — both work
  async attaching(): Promise<void> {
    this.data = await this.api.fetchData();
  }

  attached(): void {
    // Safe to touch the DOM here
    this.chart = new Chart(this.canvasRef);
  }

  detaching(): void {
    this.chart?.destroy();
    this.subscription?.dispose();
  }
}
```

---

## Dependency Injection

### Using `resolve()` (preferred in Aurelia 2)

```typescript
import { resolve } from '@aurelia/kernel';
import { ILogger } from 'aurelia';

export class MyComponent {
  private logger = resolve(ILogger);
  private router = resolve(IRouter);
  private myService = resolve(MyService);
}
```

### Creating Injectable Services

```typescript
import { singleton, inject } from 'aurelia';
import { resolve } from '@aurelia/kernel';

// Singleton — one instance for the entire app
@singleton
export class UserService {
  private http = resolve(IHttpClient);

  async getUser(id: string): Promise<User> {
    return this.http.fetch(`/api/users/${id}`).then(r => r.json());
  }
}

// Transient (default) — new instance each time
export class FormValidator {
  validate(data: Record<string, unknown>): ValidationResult { ... }
}
```

### Registering Services

```typescript
// main.ts — global registration
import { Registration } from '@aurelia/kernel';

new Aurelia()
  .register(
    UserService,          // auto-detected as singleton if decorated
    Registration.singleton(IApiService, ApiService),
    Registration.instance(IConfig, { apiUrl: 'https://...' }),
  )
  .app(App)
  .start();
```

---

## Bindable Properties

```typescript
import { bindable, BindingMode } from 'aurelia';

export class AlertBox {
  // Default: one-way (parent → child)
  @bindable type: 'info' | 'warn' | 'error' = 'info';
  @bindable message: string = '';

  // Explicit mode
  @bindable({ mode: BindingMode.twoWay }) value: string = '';
  @bindable({ mode: BindingMode.fromView }) onDismiss: () => void;

  // Change callback — auto-invoked when binding updates
  messageChanged(newVal: string, oldVal: string): void {
    console.log(`Message changed: ${oldVal} → ${newVal}`);
  }
}
```

```html
<!-- Usage -->
<alert-box type="warn" message.bind="alertText"></alert-box>
<alert-box type.bind="alertType" message="Static text"></alert-box>
```

### Kebab-case ↔ camelCase Mapping

Aurelia automatically converts attribute names:

| In HTML | In TypeScript |
|---------|---------------|
| `max-length` | `maxLength` |
| `on-save` | `onSave` |
| `is-active` | `isActive` |

---

## Observable Properties

```typescript
import { observable } from 'aurelia';

export class SearchBox {
  @observable query: string = '';

  // Called whenever query changes
  queryChanged(newVal: string, oldVal: string): void {
    this.performSearch(newVal);
  }

  private performSearch(q: string) { ... }
}
```

For expression-based watchers and `flush` options, see [state-watch-and-observation.md](state-watch-and-observation.md).

---

## Custom Elements (Explicit Registration)

```typescript
import { customElement, bindable } from 'aurelia';

@customElement({
  name: 'star-rating',
  template: `
    <div class="stars">
      <span repeat.for="i of maxStars" click.trigger="rate(i + 1)"
            class="${i < value ? 'filled' : ''}">★</span>
    </div>
  `
})
export class StarRating {
  @bindable value: number = 0;
  @bindable maxStars: number = 5;
  @bindable({ mode: BindingMode.fromView }) onChange: (rating: number) => void;

  rate(n: number): void {
    this.value = n;
    this.onChange?.(n);
  }
}
```

---

## Custom Attributes

```typescript
import { customAttribute, bindable, resolve } from 'aurelia';

@customAttribute('tooltip')
export class TooltipCustomAttribute {
  @bindable({ primary: true }) text: string = '';   // primary = default value
  @bindable position: 'top' | 'bottom' | 'left' | 'right' = 'top';
  @bindable delay: number = 0;

  private element: HTMLElement = resolve(Element) as HTMLElement;
  private tip: HTMLElement | null = null;

  attached(): void {
    this.tip = document.createElement('div');
    this.tip.className = `tooltip tooltip-${this.position}`;
    this.tip.textContent = this.text;
    this.element.appendChild(this.tip);
  }

  textChanged(newText: string): void {
    if (this.tip) this.tip.textContent = newText;
  }

  detaching(): void {
    this.tip?.remove();
  }
}
```

```html
<!-- Primary binding (text is primary) -->
<button tooltip="Save this item">Save</button>
<button tooltip.bind="dynamicTooltip">Save</button>

<!-- Multi-option -->
<button tooltip="text.bind: tip; position: bottom; delay: 200">Save</button>
```

---

## Value Converters

```typescript
import { valueConverter } from 'aurelia';

// One-way (toView only)
@valueConverter('truncate')
export class TruncateValueConverter {
  toView(value: string, maxLength: number = 50, addEllipsis = true): string {
    if (!value || value.length <= maxLength) return value;
    return addEllipsis ? `${value.slice(0, maxLength)}…` : value.slice(0, maxLength);
  }
}

// Two-way (toView + fromView)
@valueConverter('json')
export class JsonValueConverter {
  toView(value: unknown): string { return JSON.stringify(value, null, 2); }
  fromView(value: string): unknown { return JSON.parse(value); }
}
```

```html
<p>${description | truncate:100}</p>
<p>${description | truncate:50:false}</p>
<textarea value.bind="config | json"></textarea>   <!-- Two-way -->
<p>${items | filter:'active' | sortBy:'name' | truncate:20}</p>  <!-- Chained -->
```

---

## Binding Behaviors (Built-in)

```typescript
import { bindingBehavior } from 'aurelia';

// Custom binding behavior example
@bindingBehavior('log')
export class LogBindingBehavior {
  bind(binding: any, scope: any): void {
    const originalUpdateTarget = binding.updateTarget;
    binding.updateTarget = (value: unknown) => {
      console.log('Binding updated:', value);
      originalUpdateTarget.call(binding, value);
    };
  }
  unbind(binding: any): void { /* cleanup */ }
}
```

```html
<input value.bind="name & log">
```

---

## Dynamic Composition

```typescript
// Dynamic list of different component types
export class Dashboard {
  widgets: Array<{ component: CustomElementType; model: Record<string, unknown> }> = [
    { component: ChartWidget, model: { data: this.chartData } },
    { component: TableWidget, model: { rows: this.tableRows } },
  ];
}
```

```html
<div repeat.for="widget of widgets">
  <au-compose
    component.bind="widget.component"
    model.bind="widget.model">
  </au-compose>
</div>
```

---

## Component Communication Patterns

### Parent → Child (Bindable)
```typescript
// child.ts
export class ChildList {
  @bindable items: Item[] = [];
  @bindable isLoading: boolean = false;
}
```
```html
<!-- parent.html -->
<child-list items.bind="myItems" is-loading.bind="loading"></child-list>
```

### Child → Parent (Callback Bindable)
```typescript
// child.ts
export class DeleteButton {
  @bindable onDelete: (payload: { id: string }) => void;

  handleClick(): void {
    this.onDelete({ id: this.itemId });
  }
}
```
```html
<!-- parent.html -->
<delete-button on-delete.bind="handleDelete"></delete-button>
```

### Sibling/Global (Shared Service)
```typescript
@singleton
export class AppState {
  private _count = 0;

  get count(): number { return this._count; }

  increment(): void { this._count++; }
}

// In any component:
export class Counter {
  state = resolve(AppState);
}
```
```html
<p>${state.count}</p>
<button click.trigger="state.increment()">+</button>
```

---

## Inline / Local Templates

Defined and used within the same file — no separate import needed:

```html
<!-- my-page.html -->
<template as-custom-element="status-pill">
  <bindable name="status"></bindable>
  <bindable name="label"></bindable>
  <span class="pill pill-${status}">${label ?? status}</span>
</template>

<status-pill status="active"></status-pill>
<status-pill status="error" label="Failed"></status-pill>
```

---

## Shadow DOM Components

```typescript
@customElement({
  name: 'encapsulated-widget',
  template: `<slot></slot><style>:host { display: block; }</style>`,
  shadowOptions: { mode: 'open' }   // or 'closed'
})
export class EncapsulatedWidget {}
```

---

## Template Imports

```html
<!-- Import by path -->
<import from="./components/user-card"></import>
<import from="./utils/currency-converter"></import>

<!-- Import with alias -->
<import from="./widgets/base-chart" as="chart"></import>

<!-- Import all from a barrel -->
<import from="./components/*"></import>
```

---

## Testing Components

```typescript
import { TestContext, assert } from '@aurelia/testing';
import { MyComponent } from './my-component';

describe('MyComponent', () => {
  it('renders correctly', async () => {
    const ctx = TestContext.create();
    const { startPromise, tearDown } = ctx.createCustomElement(
      `<my-component message.bind="msg"></my-component>`,
      class App { msg = 'Hello'; },
      [MyComponent]
    );
    await startPromise;
    assert.includes(ctx.host.textContent, 'Hello');
    await tearDown();
  });
});
```

---

## State Management with Signals

```typescript
import { ISignaler } from 'aurelia';
import { resolve } from '@aurelia/kernel';

export class PriceDisplay {
  private signaler = resolve(ISignaler);

  refreshPrices(): void {
    // Force all bindings with & signal:'prices' to re-evaluate
    this.signaler.dispatchSignal('prices');
  }
}
```

```html
<!-- Only re-renders when 'prices' signal is dispatched -->
<span>${currentPrice | currency & signal:'prices'}</span>
```
