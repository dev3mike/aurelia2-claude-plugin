# Official packages: validation, i18n, dialog

Minimal registration and usage patterns from the official docs. Install versions compatible with your `aurelia` release.

---

## `@aurelia/validation` + `@aurelia/validation-html`

**Install:** `npm i @aurelia/validation @aurelia/validation-html`

**Register:**

```typescript
import { ValidationHtmlConfiguration } from '@aurelia/validation-html';
import Aurelia from 'aurelia';

Aurelia.register(ValidationHtmlConfiguration).app(Root).start();
```

**Pattern:** inject `IValidationRules` and a **scoped** `IValidationController` (`resolve(newInstanceForScope(IValidationController))`) on the component that owns the form. Define rules with `validationRules.on(model).ensure('field').required()...`. In the template, add `& validate` to bindings that participate.

```typescript
import { newInstanceForScope, resolve } from '@aurelia/kernel';
import { IValidationRules } from '@aurelia/validation';
import { IValidationController } from '@aurelia/validation-html';

export class FormHost {
  private person = new Person();

  private validationController = resolve(newInstanceForScope(IValidationController));

  constructor(private validationRules: IValidationRules = resolve(IValidationRules)) {
    this.validationRules
      .on(this.person)
      .ensure('name').required()
      .ensure('age').required().min(42);
  }

  async submit(): Promise<void> {
    const result = await this.validationController.validate();
    if (result.valid) { /* ... */ }
  }
}
```

```html
<form submit.trigger="submit()">
  <input value.bind="person.name & validate" />
  <input value.bind="person.age & validate" />
</form>
```

Details: [Validation](https://docs.aurelia.io/aurelia-packages/validation), controller scoping, and outcome recipes linked from that page.

---

## `@aurelia/i18n`

**Install:** `npm i @aurelia/i18n`

Built on **i18next**; keys and options match i18next conventions.

**Register:**

```typescript
import { I18nConfiguration } from '@aurelia/i18n';
import Aurelia from 'aurelia';

Aurelia.register(
  I18nConfiguration.customize((options) => {
    options.initOptions = {
      resources: {
        en: { translation: { greeting: 'Hello' } },
        de: { translation: { greeting: 'Hallo' } },
      },
    };
  }),
).app(Root).start();
```

**Template:** default attribute is `t` (configurable aliases via `translationAttributeAliases`).

```html
<span t="greeting"></span>
<span t="[html]richKey"></span>
```

Locale switching and async resource loading use i18next plugins (e.g. fetch backend). See [Internationalization](https://docs.aurelia.io/aurelia-packages/internationalization).

---

## `@aurelia/dialog`

**Concept:** `IDialogService` opens components in a pluggable **renderer** (Standard = native `<dialog>`, Classic = v1-style light DOM, or custom).

**Register one:**

```typescript
import { DialogConfigurationStandard } from '@aurelia/dialog';
import { Aurelia } from 'aurelia';

Aurelia.register(DialogConfigurationStandard).app(Root).start();
```

`DialogConfigurationClassic` for migration-friendly behavior; `DialogConfiguration.customize` for custom renderers.

**Open** (typical):

```typescript
import { IDialogService } from '@aurelia/dialog';
import { resolve } from '@aurelia/kernel';

const dialogService = resolve(IDialogService);

const result = await dialogService.open({
  component: ConfirmDialog,
  model: { message: 'Delete?' },
  // host, renderer, container, rejectOnCancel, options (renderer-specific)
});
```

`component` may be class, instance, factory, or promise. `model` is passed into dialog VM hooks (`canActivate` / `activate` if implemented). Standard renderer options include `modal`, `show`/`hide` animation callbacks, `overlayStyle`; Classic adds `lock`, `overlayDismiss`, `startingZIndex`, `keyboard`, etc.

Full reference: [Dialog](https://docs.aurelia.io/aurelia-packages/dialog).
