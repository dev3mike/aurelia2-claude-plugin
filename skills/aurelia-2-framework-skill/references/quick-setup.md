# Aurelia 2 Quick Setup Reference

## Prerequisites

- Node.js (LTS recommended)
- A code editor (VS Code recommended)

---

## Option 1: Scaffold with Makes (Recommended)

```bash
npx makes aurelia
```

Prompts:
- **Project name**: e.g., `my-aurelia-app`
- **Setup**: TypeScript (recommended) or ESNext
- **Install dependencies**: Yes

```bash
cd my-aurelia-app
npm start
# Opens http://localhost:8080
```

---

## Option 2: CDN — No Install Required

Paste in an `.html` file and open in browser:

```html
<!doctype html>
<html>
  <head>
    <meta charset="utf-8" />
    <title>Aurelia 2</title>
    <base href="/" />
    <link rel="modulepreload" href="https://cdn.jsdelivr.net/npm/aurelia@latest/+esm" crossorigin fetchpriority="high">
  </head>
  <body>
    <app-root></app-root>
    <script type="module">
      import { Aurelia, CustomElement } from 'https://cdn.jsdelivr.net/npm/aurelia@latest/+esm';

      const App = CustomElement.define({
        name: 'app-root',
        template: `
          <h1>Hello, \${name}!</h1>
          <input value.bind="name" placeholder="Your name">
        `
      }, class { name = 'World'; });

      new Aurelia()
        .app({ component: App, host: document.querySelector('app-root') })
        .start();
    </script>
  </body>
</html>
```

---

## Scaffolded Project Structure

```
my-aurelia-app/
├── src/
│   ├── main.ts          ← Bootstrap / DI registration
│   ├── my-app.ts        ← Root view-model
│   ├── my-app.html      ← Root template
│   └── components/      ← Feature components
├── public/
│   └── index.html
├── package.json
└── tsconfig.json
```

---

## Bootstrap (main.ts)

```typescript
import Aurelia from 'aurelia';
import { MyApp } from './my-app';

// Minimal
new Aurelia().app(MyApp).start();

// With global registrations
import { RouterConfiguration } from '@aurelia/router';
import { MyService } from './services/my-service';
import { CurrencyValueConverter } from './converters/currency';

new Aurelia()
  .register(
    RouterConfiguration,
    MyService,
    CurrencyValueConverter,
  )
  .app(MyApp)
  .start();
```

---

## Root Component (my-app.ts / my-app.html)

**my-app.ts**
```typescript
export class MyApp {
  message = 'Hello Aurelia 2!';
}
```

**my-app.html**
```html
<p>${message}</p>
```

---

## Adding Router

```bash
npm install @aurelia/router
```

**main.ts**
```typescript
import { RouterConfiguration } from '@aurelia/router';

new Aurelia()
  .register(RouterConfiguration.customize({ useUrlFragmentHash: false }))
  .app(MyApp)
  .start();
```

**my-app.html**
```html
<nav>
  <a load="home">Home</a>
  <a load="about">About</a>
</nav>
<au-viewport></au-viewport>
```

**Route configuration (my-app.ts)**
```typescript
import { route } from '@aurelia/router';
import { Home } from './pages/home';
import { About } from './pages/about';

@route({
  routes: [
    { path: '',       component: Home,  title: 'Home' },
    { path: 'about',  component: About, title: 'About' },
  ]
})
export class MyApp {}
```

For path parameters, lazy routes, and lifecycle hooks (`canLoad`, `loading`, …), see [router.md](router.md).

---

## Recommended Packages

| Package | Purpose |
|---------|---------|
| `aurelia` | Core framework bundle |
| `@aurelia/router` | Client-side routing |
| `@aurelia/fetch-client` | HTTP client |
| `@aurelia/dialog` | Modal/dialog service |
| `@aurelia/store-v1` | Redux-like state management |
| `@aurelia/testing` | Unit testing utilities |
| `@aurelia/i18n` | Internationalization |
| `@aurelia/validation` | Form validation |

---

## TypeScript Config (tsconfig.json)

Recommended settings for Aurelia 2:

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true,
    "strict": true,
    "sourceMap": true
  }
}
```

> `experimentalDecorators` and `emitDecoratorMetadata` are required for decorators like `@bindable`, `@singleton`, `@customElement`, `@valueConverter`.

---

## Vite + Aurelia Setup

```bash
npm create vite@latest my-app -- --template vanilla-ts
cd my-app
npm install aurelia
```

**vite.config.ts**
```typescript
import { defineConfig } from 'vite';

export default defineConfig({
  esbuild: {
    target: 'es2020',
  },
});
```

---

## Global vs Local Registration

### Global (available everywhere, no import in template)
```typescript
// main.ts
new Aurelia()
  .register(MyComponent, MyConverter, MyAttribute)
  .app(MyApp)
  .start();
```

### Local (import in template, scoped to that file)
```html
<!-- my-page.html -->
<import from="./components/user-card"></import>
<user-card name.bind="user.name"></user-card>
```

---

## Dev Tools

- **Aurelia DevTools** (browser extension) — inspect component tree, bindings
- **VS Code Extension**: `aurelia` — HTML template intellisense, go-to-definition

---

## Useful CLI Commands

```bash
# Start dev server
npm start

# Build for production
npm run build

# Run tests (if configured)
npm test
```
