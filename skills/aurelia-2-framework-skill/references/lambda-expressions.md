# Lambda expressions in templates

Distilled from [Lambda expressions](https://docs.aurelia.io/templates/lambda-expressions). Arrow functions are allowed **only as expression-bodied** arrows in bindings and `${}`.

## Supported

- No-arg: `() => doThing()`
- One or more params: `item => item.active`, `(a, b) => a - b`
- Rest params: `(...args) => args[0]`
- Nested arrows (within expression limits)
- **Observation**: property reads inside the arrow are tracked for updates

```html
<div repeat.for="item of items.filter(i => i.isActive)">${item.name}</div>
<button click.trigger="() => count++">+</button>
<input input.trigger="e => search(e.target.value)">
${items.reduce((sum, i) => sum + i.price, 0)}
```

## Not supported (parser errors)

| Unsupported | Typical error |
|-------------|----------------|
| Block body `{ return ... }` | `AUR0178` — arrow with function body |
| Default parameters | `AUR0174` |
| Destructuring parameters | `AUR0175` |
| Invalid rest placement | `AUR0176` |

Move complex logic to the **view model** instead of a multi-line block in the template.

## `sort()` and `repeat.for`

`Array.prototype.sort` **mutates** the array and can interact badly with the repeater. Prefer a **copy**:

```html
<div repeat.for="item of items.slice().sort((a, b) => a.order - b.order)">
```

For interpolation only, `items.sort(...)` is less problematic than in `repeat.for`.

## Scope helpers in lambdas

- **`$this`** — current binding context (view model)
- **`$parent`** — outer context (e.g. inside `with.bind` or nested repeats)

```html
${items.filter(item => item.userId === $this.currentUserId).length}
```

## Practices

- Keep lambdas **short**; use VM methods for readability
- Prefer **`slice()` before `sort`/`reverse`** when feeding `repeat.for`
- Profile hot lists with heavy `.filter`/`.map` chains
