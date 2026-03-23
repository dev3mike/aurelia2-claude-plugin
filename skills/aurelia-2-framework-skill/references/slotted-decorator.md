# `@slotted` decorator

Distilled from [@slotted decorator](https://docs.aurelia.io/templates/slotted). Observes **nodes projected into `<au-slot>`** (not native `<slot>`).

```typescript
import { slotted } from '@aurelia/runtime-html';

export class TabContainer {
  @slotted() tabs: Element[];   // default slot, all elements

  tabsChanged(newTabs: Element[], oldTabs: Element[]): void {
    // runs after initial projection and on changes
  }
}
```

## Filtering and slots

```typescript
// CSS selector + default slot
@slotted('.tab-header') headers: Element[];

// Named slot: selector, slot name
@slotted('*', 'header') headerNodes: Element[];
@slotted('button', 'footer') footerButtons: Element[];

// All slots
@slotted('div', '*') allDivs: Element[];
```

Template uses `<au-slot name="header"></au-slot>`; consumers use `au-slot="header"` on projected content.

## Options object

```typescript
@slotted({
  query: '.card',           // default '*'
  slotName: 'content',      // default 'default'
  callback: 'onCardsChange' // default '{name}Changed'
}) cards: Element[];
```

Special **query** values:

- `'*'` — element nodes (default behavior)
- `'$all'` — include **text nodes** as well as elements

## Callbacks

Default: `{propertyName}Changed`. The decorated property is **read-only** from the VM’s perspective.

## vs `@children`

| | `@slotted` | `@children` |
|---|------------|-------------|
| Watches | Content projected into **`<au-slot>`** | **Direct children** of the host |
| Use | Slot APIs, tabs, dashboards | Light DOM child lists |

## Limits

- Only works with **`<au-slot>`** projection.
- Uses `MutationObserver`-style tracking; **deep DOM edits inside** a slotted node may not fire unless the slot list itself changes.

See also: [Shadow DOM and slots](https://docs.aurelia.io/components/shadow-dom-and-slots).
