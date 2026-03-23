# Aurelia 2 — Claude Code Plugin

A Claude Code plugin that gives Claude deep, reference-backed expertise in the [Aurelia 2](https://aurelia.io) framework.

## What it does

Once installed, Claude automatically applies Aurelia 2 knowledge when you're working on Aurelia projects — no prompting required. It covers:

- **Binding syntax** — all binding modes, event modifiers, behaviors (`& debounce`, `& throttle`, `& signal`)
- **Components** — lifecycle hooks, `@bindable`, `@observable`, `@watch`, DI via `resolve()`
- **Templates** — `repeat.for`, `if`/`show`/`switch`, lambda expressions, `<au-compose>`, spread binding
- **Router** — `@route`, `<au-viewport>`, path params, lazy loading, route lifecycle hooks
- **Forms** — `value-as-number`, `value-as-date`, checkboxes, selects, file inputs
- **Packages** — `@aurelia/validation`, `@aurelia/i18n`, `@aurelia/dialog`
- **`@slotted`** — observing projected slot content
- **Class & style binding** — multi-class comma syntax, style objects
- **Migration** — Aurelia 1 → 2 mapping, `@aurelia/compat-v1`

## Installation

```bash
/plugin install aurelia2-claude-plugin@dev3mike
```

## Skill

The plugin registers one skill: **`aurelia-2-framework-skill`**

It activates automatically when Claude detects Aurelia 2 context — `.bind`, `repeat.for`, `@bindable`, `au-compose`, etc. — or when you ask "how do I do X in Aurelia".

## Structure

```
.claude-plugin/
└── plugin.json                          # Plugin metadata
skills/
└── aurelia-2-framework-skill/
    ├── SKILL.md                         # Main skill (triggers + full knowledge)
    └── references/
        ├── binding-syntax.md            # All binding commands, event modifiers, behaviors
        ├── component-patterns.md        # Lifecycle, DI, custom elements, testing
        ├── quick-setup.md               # Scaffold, CDN, Vite, tsconfig
        ├── router.md                    # @route, viewports, params, lazy loading
        ├── state-watch-and-observation.md  # @observable, @watch, ISignaler
        ├── conditional-rendering.md     # if/show/switch rules and performance
        ├── list-rendering.md            # Keys, $previous, collection types
        ├── lambda-expressions.md        # Arrow functions in templates
        ├── forms-and-inputs.md          # Typed inputs, file uploads
        ├── class-and-style-bindings.md  # Multi-class syntax, style object
        ├── slotted-decorator.md         # @slotted, slot filtering
        ├── packages-validation-i18n-dialog.md  # Official packages
        └── migration-v1-to-v2.md        # Aurelia 1 → 2 migration guide
```

## Contributing

Reference files are distilled from the [official Aurelia 2 docs](https://docs.aurelia.io). PRs to improve accuracy or add coverage are welcome.

## License

MIT
# aurelia2-claude-plugin
