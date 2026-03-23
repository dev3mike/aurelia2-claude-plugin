# List rendering (`repeat.for`)

Distilled from [List rendering](https://docs.aurelia.io/templates/repeats-and-list-rendering). Complements the `repeat.for` section in [binding-syntax.md](binding-syntax.md).

## Keys (performance & stable DOM)

| Style | Example | Notes |
|-------|---------|--------|
| Literal property | `repeat.for="item of items; key: id"` | Fastest: no expression parsing |
| Expression | `repeat.for="item of items; key.bind: item.id"` | Flexible |
| Composite | `key.bind: item.category + '-' + item.id"` | Useful when no single field is unique |

Use keys when items are **added, removed, or reordered**, when rows hold **inputs** (preserve focus/value), or lists are **large**. For static or append-only primitive lists, keys are optional.

## Contextual variables

Besides `$index`, `$first`, `$last`, `$middle`, `$even`, `$odd`, `$length`, `$parent`:

### `$previous`

The **previous row’s item** (first row: `$previous === null`). Use for section headers when a field changes, or diff vs prior value:

```html
<div repeat.for="product of products">
  <h2 if.bind="product.category !== $previous?.category">${product.category}</h2>
  <div class="product">${product.name}</div>
</div>
```

### `contextual`

Computed context (including `$previous`) is **on by default**. Turn off to save work on huge static lists:

```html
<div repeat.for="item of items; contextual.bind: showContextual">
```

## Collection types

- **Arrays** — primary; use mutators (`push`, `pop`, `splice`, `sort`, …) so observation runs.
- **Set** / **Map** — `repeat.for="x of mySet"`, `repeat.for="[k,v] of myMap"`.
- **Number** — `repeat.for="i of 5"` → `0..4` (stars, pagination indexes).

Very large lists: consider **pagination**, **ui-virtualization** (`virtual-repeat.for` + virtualization package), keys, and simpler row templates.

## Change detection caveat

Direct index assign `items[0] = x` is observable in modern Aurelia, but **replacing** or **splice** is clearer when bulk-updating. If the DOM does not update, prefer `splice` or a new array reference.

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Inputs lose value on reorder | Add stable **`key:`** |
| `sort()` in `repeat.for` acts weird | Sort mutates the array; use `items.slice().sort(...)` for a copy ([lambda-expressions.md](lambda-expressions.md)) |
| `$previous` missing | Ensure `contextual` is not `false` |

## Custom repeat sources (advanced)

Aurelia can plug **custom `IRepeatableHandler`** implementations for nonstandard iterables. Rare — see official doc for registration.
