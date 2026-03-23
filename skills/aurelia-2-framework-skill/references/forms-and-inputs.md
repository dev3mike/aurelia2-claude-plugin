# Forms and typed inputs

Distilled from the official [Form Basics](https://docs.aurelia.io/templates/forms/forms.md) and related form guides.

## Why this exists

`value.bind` on `<input>` reads and writes **strings** from the DOM. For numbers and dates you usually want typed values in the view model (`number`, `Date | null`). Aurelia provides dedicated bindings for that.

## Typed value bindings

| Binding | DOM property | View-model type | Typical inputs |
|---------|--------------|-----------------|----------------|
| `value-as-number.bind` | `valueAsNumber` | `number` (or `NaN` when empty/invalid) | `type="number"`, `type="range"` |
| `value-as-date.bind` | `valueAsDate` | `Date \| null` | `type="date"`, `type="datetime-local"`, `time` as applicable |

```html
<input type="number" value-as-number.bind="age" min="18" max="120" />
<input type="date" value-as-date.bind="birthDate" />
<input type="datetime-local" value-as-date.bind="appointmentTime" />
```

```typescript
export class ProfileForm {
  age = 25;
  birthDate = new Date('1998-01-01');
  appointmentTime = new Date();
}
```

If you keep `value.bind` on these inputs, the view model stays a **string**; convert before sending JSON to an API.

## Explicit binding modes on inputs

Same semantics as elsewhere:

- `value.two-way` — explicit two-way (default for inputs is already two-way).
- `value.to-view` — display-only from VM.
- `value.from-view` — capture input without writing back (unusual).
- `value.one-time` — initialize once.

## File inputs

There is no generic two-way bind for `FileList` like text inputs. Use `change.trigger`, read `($event.target as HTMLInputElement).files`, and store `File` / `File[]` on the view model. See [File uploads](https://docs.aurelia.io/templates/forms/file-uploads.md) for patterns (FormData, preview with `URL.createObjectURL`, revoke in `detaching()`).

## Validation plugin (HTML)

For `@aurelia/validation` + `@aurelia/validation-html`, mark bound fields with `& validate` and define rules in code — see `packages-validation-i18n-dialog.md`.

## Pitfalls (from docs)

- Number/date inputs still behave like native controls: empty fields may yield `NaN` or `null` for typed bindings; guard in templates or VM.
- Prefer labels + `for` / `id` for accessibility.
- Use computed getters (`isFormValid`) for submit buttons instead of imperative validation on every keystroke unless required.
