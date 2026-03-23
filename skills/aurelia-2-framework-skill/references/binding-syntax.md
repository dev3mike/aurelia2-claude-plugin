# Aurelia 2 Binding Syntax Reference

For deeper coverage aligned with the official docs, see: [list-rendering.md](list-rendering.md) (keys, `$previous`, collections), [lambda-expressions.md](lambda-expressions.md), [conditional-rendering.md](conditional-rendering.md) (if/show/switch nuances), [class-and-style-bindings.md](class-and-style-bindings.md), [slotted-decorator.md](slotted-decorator.md).

## Binding Mode Table

| Command | Direction | Use Case | Example |
|---------|-----------|----------|---------|
| `.bind` | Auto (two-way for inputs, one-way for the rest) | Default | `value.bind="name"` |
| `.to-view` | VM → View | Display-only, better perf | `text.to-view="title"` |
| `.two-way` | VM ↔ View | Form sync | `value.two-way="email"` |
| `.from-view` | View → VM | Capture user changes only | `value.from-view="input"` |
| `.one-time` | VM → View (once) | Static content | `src.one-time="logoUrl"` |

---

## Attribute Binding

```html
<!-- Text content -->
<div title.bind="tooltip">${message}</div>

<!-- Image -->
<img src.bind="imageUrl" alt.bind="altText">

<!-- Force attribute (not property) binding — needed for ARIA, data-* -->
<img src.bind="imageUrl & attr">
<button aria-label.bind="label & attr" aria-pressed.bind="isPressed & attr">
<div data-id.bind="item.id & attr">

<!-- Boolean attributes -->
<button disabled.bind="isLoading">Submit</button>
<input required.bind="isRequired">
```

---

## Form Input Bindings

```html
<!-- Text input (auto two-way) -->
<input value.bind="name">

<!-- Explicit two-way -->
<input value.two-way="email">

<!-- Textarea -->
<textarea value.bind="comments"></textarea>

<!-- Checkbox (boolean) -->
<input type="checkbox" checked.bind="isActive">

<!-- Checkbox (array/set of values) -->
<input type="checkbox" model.bind="item.id" checked.bind="selectedIds">

<!-- Radio buttons -->
<input type="radio" model.bind="'option1'" checked.bind="selectedOption">
<input type="radio" model.bind="'option2'" checked.bind="selectedOption">

<!-- Select -->
<select value.bind="selectedId">
  <option repeat.for="opt of options" value.bind="opt.id">${opt.label}</option>
</select>

<!-- Select with object binding -->
<select value.bind="selectedUser">
  <option repeat.for="u of users" model.bind="u">${u.name}</option>
</select>
```

---

## Event Binding

```html
<!-- Standard events -->
<button click.trigger="save()">Save</button>
<form submit.trigger="handleSubmit($event)">

<!-- Keyboard -->
<input keydown.trigger="onKeyDown($event)">
<input keyup.trigger="onKeyUp($event)">

<!-- Mouse -->
<div mouseover.trigger="onHover()">
<div mouseout.trigger="onLeave()">

<!-- Input/change -->
<input input.trigger="onInput($event)">
<input change.trigger="onChange()">

<!-- Focus -->
<input focus.trigger="onFocus()">
<input blur.trigger="onBlur()">
```

---

## Event Modifiers

```html
<!-- Prevent default -->
<a click.trigger:prevent="navigate()">No browser nav</a>

<!-- Stop propagation -->
<div click.trigger:stop="handleClick()">No bubbling</div>

<!-- Keyboard combos -->
<input keydown.trigger:enter="submit()">
<input keydown.trigger:ctrl+enter="submitWithCtrl()">
<input keydown.trigger:ctrl+shift+s="quickSave()">

<!-- Mouse buttons -->
<button click.trigger:left="onLeftClick()">
<button click.trigger:right="onRightClick()">

<!-- Self — only fire for direct clicks, not child elements -->
<div click.trigger="onClick() & self">
  <button>Child — won't fire onClick</button>
</div>
```

### Available Key Modifier Names

| Category | Names |
|----------|-------|
| Meta | `ctrl`, `alt`, `shift`, `meta` |
| Special | `enter`, `escape`, `space`, `tab` |
| Arrows | `arrowup`, `arrowdown`, `arrowleft`, `arrowright` |
| Letters | `a`–`z` (case-insensitive) |
| Numbers | `0`–`9` |
| Control | `prevent`, `stop` |
| Mouse | `left`, `middle`, `right` |

---

## Binding Behaviors

```html
<!-- Throttle: fires at most once per interval -->
<input input.trigger="search($event.target.value) & throttle:300">

<!-- Debounce: fires after user stops for interval -->
<input input.trigger="search($event.target.value) & debounce:500">

<!-- UpdateTrigger: control when two-way binding syncs -->
<input value.bind="name & updateTrigger:'blur'">
<input value.bind="name & updateTrigger:'blur':'paste'">

<!-- Signal: manually trigger a binding to re-evaluate -->
<span>${price | formatted & signal:'price-updated'}</span>
<!-- In code: signaler.dispatchSignal('price-updated') -->

<!-- Self: only match events directly on the element -->
<div click.trigger="handle() & self">...</div>
```

---

## Class & Style Binding

```html
<!-- Dynamic class expression -->
<div class.bind="isActive ? 'active' : 'inactive'"></div>
<div class.bind="cssClassString"></div>

<!-- Toggle a single class -->
<div active.class="isActive"></div>
<div error.class="hasError"></div>

<!-- Multiple single-class toggles -->
<div active.class="isActive" loading.class="isLoading" error.class="hasError"></div>

<!-- Style object -->
<div style.bind="{ color: textColor, 'font-size': fontSize + 'px' }"></div>

<!-- Individual style properties -->
<div style.background-color.bind="bgColor"></div>
<div style.width.bind="width + 'px'"></div>
<div style.opacity.bind="opacity"></div>
```

---

## Conditional Rendering

```html
<!-- if.bind: removes from DOM -->
<div if.bind="isLoggedIn">Welcome!</div>
<div else>Please log in</div>

<!-- Chained else-if -->
<div if.bind="role === 'admin'">Admin Panel</div>
<div else if.bind="role === 'editor'">Editor Panel</div>
<div else>Read-only View</div>

<!-- show.bind: CSS visibility (stays in DOM) -->
<div show.bind="isOpen">Content</div>

<!-- hide.bind: inverse of show.bind -->
<div hide.bind="isLoading">Content (hidden while loading)</div>

<!-- Disable caching for expensive components -->
<my-heavy-comp if="value.bind: show; cache: false"></my-heavy-comp>
```

---

## List Rendering (`repeat.for`)

```html
<!-- Array -->
<li repeat.for="item of items">${item.name}</li>

<!-- With key (strongly recommended for dynamic lists) -->
<div repeat.for="item of items; key: id">${item.name}</div>

<!-- Number range (0 to N-1) -->
<span repeat.for="i of 5">${i}</span>

<!-- Map -->
<div repeat.for="[key, value] of myMap">${key}: ${value}</div>

<!-- Set -->
<div repeat.for="tag of tagsSet">${tag}</div>

<!-- Destructuring -->
<div repeat.for="{ id, name, email } of users">${name} – ${email}</div>
```

### Contextual Variables in `repeat.for`

| Variable | Type | Description |
|----------|------|-------------|
| `$index` | number | Zero-based index |
| `$first` | boolean | Is the first item |
| `$last` | boolean | Is the last item |
| `$middle` | boolean | Neither first nor last |
| `$even` | boolean | Even index |
| `$odd` | boolean | Odd index |
| `$length` | number | Total items count |
| `$previous` | item \| null | Previous iteration’s item (`null` on first row); disable via `contextual: false` |
| `$parent` | object | Parent binding context |

```html
<div repeat.for="item of items">
  <span class="${$even ? 'even' : 'odd'}" if.bind="!$last">${$index + 1}/${$length}: ${item.name}</span>
  <strong if.bind="$last">Last: ${item.name}</strong>
</div>

<!-- Nested repeat: access outer context via $parent -->
<div repeat.for="group of groups">
  <h3>${group.name}</h3>
  <div repeat.for="item of group.items">
    ${item.name} (in ${$parent.group.name})
  </div>
</div>
```

---

## Promise Binding

```html
<div promise.bind="loadData()">
  <span pending>Loading...</span>
  <template then="result">
    <p>Got: ${result.title}</p>
    <div repeat.for="item of result.items">${item}</div>
  </template>
  <span catch="error">Failed: ${error.message}</span>
</div>
```

---

## Template References

```html
<!-- DOM element reference -->
<input ref="emailInput" value.bind="email">
<button click.trigger="emailInput.focus()">Focus</button>

<!-- Component view-model reference -->
<date-picker component.ref="picker"></date-picker>
<button click.trigger="picker.open()">Pick Date</button>

<!-- Controller reference (advanced) -->
<my-comp controller.ref="ctrl"></my-comp>

<!-- Custom attribute reference -->
<div my-tooltip.ref="tip" my-tooltip="Hello"></div>
```

| Syntax | Returns | Use |
|--------|---------|-----|
| `ref="name"` | `HTMLElement` | DOM manipulation |
| `component.ref="name"` | View-model instance | Call component methods |
| `controller.ref="name"` | Controller | Advanced lifecycle access |
| `attr-name.ref="name"` | Attribute instance | Access attribute methods |

---

## Spread Binding

```html
<!-- Spread object properties as bindables (one-way) -->
<user-card ...$bindables="user"></user-card>

<!-- Shorthand -->
<user-card ...user></user-card>

<!-- Explicit spread syntax -->
<user-card $bindables.spread="user"></user-card>
```

Only properties that exist on the spread object AND match `@bindable` names on the component are applied. Always one-way (to-view).

---

## Local Template Variables (`<let>`)

```html
<!-- Computed local variable (kebab-case → camelCase) -->
<let full-name.bind="firstName + ' ' + lastName"></let>
<p>${fullName}</p>

<!-- Assign to view-model with to-binding-context -->
<let to-binding-context score.bind="correct / total * 100"></let>
<!-- Now this.score is available in the view-model -->

<!-- Computed total -->
<let order-total.bind="items.reduce((s, i) => s + i.qty * i.price, 0)"></let>
<p>Total: ${orderTotal | currency}</p>
```

---

## Switch Binding

```html
<template switch.bind="status">
  <span case="pending">Waiting...</span>
  <span case="active">Running</span>
  <span case="done">Complete</span>
  <span case.bind="['warn', 'error']">Problem!</span>
  <span default-case>Unknown: ${status}</span>
</template>

<!-- Fall-through -->
<template switch.bind="priority">
  <span case="critical" fall-through.bind="true">CRITICAL</span>
  <span case="high">High priority</span>
  <span default-case>Normal</span>
</template>
```

---

## Focus Binding

```html
<input focus.bind="isSearchFocused">
<textarea focus.bind="isEditing">

<!-- Programmatic focus via ref -->
<input ref="searchBox">
<button click.trigger="searchBox.focus()">Open Search</button>
```

---

## `with.bind` (Scope Change)

```html
<div with.bind="user">
  <p>${firstName} ${lastName}</p>   <!-- directly from user object -->
  <p>${email}</p>
</div>
```

---

## Custom Attribute Usage

```html
<!-- Single value -->
<div my-attribute="hello"></div>
<div my-attribute.bind="dynamicValue"></div>

<!-- Multi-option syntax -->
<div tooltip="text.bind: message; position: top; delay: 300"></div>
<div infinite-scroll="threshold: 200; on-load.bind: loadMore"></div>
```
