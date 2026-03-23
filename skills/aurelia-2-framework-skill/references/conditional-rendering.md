# Conditional rendering (`if` / `show` / `switch`)

Distilled from [Conditional rendering](https://docs.aurelia.io/templates/conditional-rendering). See also [binding-syntax.md](binding-syntax.md) for copy-paste patterns.

## Quick comparison

| Directive | DOM | Best for |
|-----------|-----|----------|
| `if.bind` | Node removed when false | Infrequent toggles; tear down custom elements |
| `show.bind` | Stays in DOM; `display` toggled | Frequent toggles; preserve state |
| `switch.bind` | Branches mounted/unmounted like `if` | Many mutually exclusive views |

`hide.bind` is **inverse** of `show.bind` (`hide.bind="x"` ≡ show when `!x`).

## `if.bind` caching

Default: **views are cached** for performance. Force a **new instance** when switching:

```html
<heavy-editor if="value.bind: isOpen; cache: false"></heavy-editor>
```

Use for expensive components that must fully re-run setup when shown again.

## `switch.bind` rules

- Each **`case`** / **`case.bind`** / **`default-case`** must be a **direct child** of the `<template switch.bind="...">` (do not wrap cases in extra `if` parents).
- Put **`default-case` last**.
- **Fall-through** (show multiple branches): `fall-through="true"` or `fall-through.bind="true"` on a case.
- **Group values**: `case.bind="['a','b']"`.

```html
<template switch.bind="orderStatus">
  <span case.bind="['received','processing']">Processing…</span>
  <span case="dispatched">Shipped</span>
  <span default-case>Unknown</span>
</template>
```

Nested `switch` is allowed for role + subsection patterns.

## Performance

- Prefer **one `switch.bind`** over many independent `if.bind`s on the same enum.
- Use **`show.bind`** for tabs/tooltips that toggle often; **`if.bind`** for routes, modals that should unmount.
