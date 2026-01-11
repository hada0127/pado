# CLAUDE.md - AI Assistant Guide for Pado

## Project Overview

**Pado** is a custom reactive web framework written in TypeScript. It's a personal project to build a lightweight reactive library (나만의 Reactive 라이브러리 만들기) enabling full-stack web development with emphasis on simplicity, type safety, and explicit DOM updates.

**Version:** 0.2.0
**Language:** TypeScript 5.0+
**Build Tool:** Vite 5.0+

## Quick Start Commands

```bash
npm install    # Install dependencies
npm run dev    # Start Vite development server
```

## Project Structure

```
pado/
├── pado/                          # Framework implementation
│   ├── pado.ts                    # Core reactive library (@pado import)
│   ├── vite/                      # Vite plugin system
│   │   ├── viteDevPlugin.ts       # Dev server middleware & HMR
│   │   ├── makeCaches.ts          # Template/TS/SCSS compilation & caching
│   │   ├── getHtmlFromCache.ts    # HTML generation from cache
│   │   └── utils.ts               # Routing utilities
│   ├── eslint/                    # Custom ESLint plugin
│   │   └── eslintDevPlugin.ts     # pado/no-mixed-content rule
│   ├── settings/
│   │   └── publicMimeTypes.ts     # Static file MIME types
│   └── cache/                     # Generated cache files (auto-generated)
│
├── src/                           # Application source code
│   ├── index.html                 # Entry point
│   ├── app/                       # File-based routing directory
│   │   ├── page.pado              # Page template
│   │   ├── page.ts                # Page logic
│   │   ├── page.module.scss       # Page styles (scoped)
│   │   └── [dynamic]/             # Dynamic route segments
│   └── styles/                    # Global styles
│       ├── global.scss
│       └── mixin.scss
│
└── public/                        # Static assets
```

## Core Concepts

### 1. Page Structure (Three Files per Page)

Each page in `src/app/` consists of three files:

| File | Purpose |
|------|---------|
| `page.pado` | HTML template with reactive bindings |
| `page.ts` | TypeScript logic, state, and handlers |
| `page.module.scss` | Scoped SCSS styles |

### 2. Reactive Updates with `pado()`

The core function for DOM updates. **Explicit updates only** - no automatic reactivity magic.

```typescript
import pado from '@pado';

let counter: number = 0;

// Update DOM - only updates elements using 'counter'
counter++;
pado({ counter });

// Update multiple variables at once
pado({ counter, otherValue });
```

### 3. Template Syntax (.pado files)

**Variable Interpolation:**
```html
<p>Value: {variableName}</p>
<p>Expression: {a + b}</p>
<p>Ternary: {count > 0 ? 'positive' : 'zero or negative'}</p>
```

**Event Handlers:**
```html
<button onclick={handleClick}>Click</button>
<input onchange={handleInput(this)} />
```

**Attribute Binding:**
```html
<input value={textValue} />
<button disabled={isDisabled}>Submit</button>
<input checked={isChecked} />
<div class={styles.className}>Styled</div>
```

**Conditional Rendering:**
```html
{@if(condition)}
  <p>Shown when true</p>
{@elseif(otherCondition)}
  <p>Alternative</p>
{@else}
  <p>Fallback</p>
{/if}
```

**Loop Rendering:**
```html
{@loop items as item}
  <li>{item.name} - {item.value}</li>
{/loop}
```

**Escaping Braces:**
```html
<p>&lbrace;variableName&rbrace;</p>  <!-- Displays: {variableName} -->
```

### 4. File-Based Routing

Routes are determined by directory structure in `src/app/`:

| URL Path | File Location |
|----------|--------------|
| `/` | `src/app/page.pado` |
| `/about` | `src/app/about/page.pado` |
| `/users/123` | `src/app/users/[id]/page.pado` |
| `/users/123/edit` | `src/app/users/[id]/[action]/page.pado` |

**Route Groups** (not in URL):
```
src/app/(admin)/dashboard/page.pado → /dashboard
```

**Accessing Route Parameters:**
```typescript
import { getParams } from '@pado';

const params = getParams();
// URL: /users/123?sort=name
// params = { id: "123", sort: "name" }
```

## Code Conventions

### TypeScript

- **Strict mode** enabled (`strict: true`, `noUnusedLocals`, `noUnusedParameters`)
- Use **type aliases** over interfaces
- Export handlers with `export const`
- Type function parameters explicitly

```typescript
// Good
type User = {
  name: string;
  age: number;
};

export const handleClick = (element: HTMLButtonElement) => {
  // ...
};

// Avoid
interface User { ... }  // Use type instead
```

### Handler Patterns

```typescript
// No parameters
export const simpleHandler = () => {
  value++;
  pado({ value });
};

// With element reference
export const inputHandler = (element: HTMLInputElement) => {
  inputValue = element.value;
  pado({ inputValue });
};
```

### Styling

- Use **SCSS Modules** (`page.module.scss`)
- Access styles via `{styles.className}` in templates
- Class names are automatically scoped per page

```scss
// page.module.scss
.container {
  padding: 1rem;

  .title {
    font-size: 2rem;
  }
}
```

```html
<!-- page.pado -->
<div class={styles.container}>
  <h1 class={styles.title}>Hello</h1>
</div>
```

## Design Principles (from README)

1. **Simplicity** - Keep usage and code concise
2. **Type Safety** - Full TypeScript support
3. **Testability** - Code should be testable
4. **Ease of Use** - Prioritize developer experience
5. **Performance** - Works on standard hardware, not over-optimized
6. **Explicit DOM Updates** - Manual `pado()` calls for clarity
7. **Full-Stack Capable** - Can build complete web applications

## Important Notes for AI Assistants

### Do

- Always call `pado()` after changing state variables
- Include all changed variables in the `pado()` call
- Use `export const` for handler functions
- Type all function parameters
- Follow the three-file page structure
- Use SCSS modules for styling

### Don't

- Don't expect automatic reactivity - `pado()` must be called explicitly
- Don't modify DOM directly - use `pado()` for updates
- Don't use interfaces - use type aliases
- Don't forget to update variables referenced in nested if/loop structures
- Don't create files outside the established patterns

### Common Patterns

**Adding a new page:**
```
1. Create src/app/newpage/page.pado
2. Create src/app/newpage/page.ts
3. Create src/app/newpage/page.module.scss
```

**State update pattern:**
```typescript
// 1. Modify state
counter++;
items.push(newItem);

// 2. Call pado with ALL affected variables
pado({ counter, items });
```

**Form handling:**
```typescript
export const handleInput = (el: HTMLInputElement) => {
  myValue = el.value;  // or Number(el.value), el.checked, etc.
  pado({ myValue });
};
```

## Project Status

### Completed Features
- Vite-based HMR development
- Variable & event handler binding
- DOM text and attribute updates
- Form element handling (all input types)
- Expression evaluation & ternary operators
- Loop and conditional rendering with nesting
- File-based routing with dynamic segments
- Route groups
- Query string handling
- Static file serving
- SCSS module support

### Not Yet Implemented
- Title & meta tag updates
- Global SCSS and mixins
- Layout components (layout.pado)
- Server-side scripts (page.server.ts)
- Component system (component.pado, props)
- Production build

## Dependencies

**Dev Dependencies Only** (no runtime dependencies):
- `typescript` - TypeScript compiler
- `vite` - Build tool and dev server
- `sass-embedded` - SCSS compilation
- `eslint` + plugins - Linting
- `@types/*` - Type definitions

## File Watching

The dev server watches these file types for HMR:
- `.pado` - Template changes
- `.ts` - Logic changes
- `.module.scss` - Style changes

Changes trigger automatic cache regeneration and page reload.
