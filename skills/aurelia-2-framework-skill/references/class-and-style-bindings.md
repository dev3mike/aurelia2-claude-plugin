# Class and style bindings

Distilled from [CSS classes and styling](https://docs.aurelia.io/templates/class-and-style-bindings). Basics also appear in [binding-syntax.md](binding-syntax.md).

## Classes

### Single conditional class

```html
<p selected.class="isSelected">…</p>
```

Adds/removes the class `selected` when `isSelected` is truthy/falsy.

### Several classes, one boolean

Comma‑separate **class names** (no spaces around commas):

```html
<div alert,alert-danger,fade-in.class="hasError">…</div>
```

When `hasError` is true, all listed classes are applied; when false, all are removed.

### Other patterns

| Pattern | Use |
|---------|-----|
| `class.bind="expr"` | Full class string or ternary |
| `class="${base} ${extra}"` | Static + interpolated |

## Styles

### Single CSS property

```html
<p background.style="bgColor"></p>
```

`bgColor` is a string on the view model (e.g. `'#222'`).

### Object (common)

```html
<p style.bind="{ color: textColor, background: bg }"></p>
```

### String / inline

Either bind a VM string to `style`:

```html
<p style.bind="styleString"></p>
```

Or mix static CSS with interpolation in the attribute:

```html
<p style="color: ${textColor}; font-weight: bold;">…</p>
```

Per-property bindings like `style.width.bind` remain in [binding-syntax.md](binding-syntax.md).

## Pitfalls

- **Kebab-case** in `style.xxx.bind` for CSS properties: `style.background-color.bind`, not `backgroundColor` on the `style` command.
- For **multiple classes** with the comma syntax, a typo or space breaks parsing.
