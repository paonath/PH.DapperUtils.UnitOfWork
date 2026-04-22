---
description: 'Best practices and rules for using the Angular CLI (ng) in Angular projects.'
applyTo: '**/*.component.ts, **/*.ts, **/angular.json, **/package.json'
---

# Angular CLI Instructions

Guidelines for using the `ng` CLI correctly in Angular projects.
Reference: [https://angular.dev/cli](https://angular.dev/cli) · [https://angular.dev/tools/cli/setup-local](https://angular.dev/tools/cli/setup-local)

## Prerequisites & Installation

```bash
# Install Node.js (LTS or maintenance LTS required)
# https://nodejs.org/en/download

# Install Angular CLI globally
npm install -g @angular/cli

# Verify installation
ng version
```

---

## Workspace & Application

```bash
# Create a new workspace and initial app
ng new my-app

# Create without routing and with a specific stylesheet format
ng new my-app --routing=false --style=scss

# Serve locally (opens browser at http://localhost:4200)
ng serve --open

# Serve on a custom port
ng serve --port 4300

# Build for production
ng build --configuration production

# Run unit tests
ng test

# Run end-to-end tests
ng e2e

# Check Angular version
ng version

# Update Angular and dependencies
ng update
```

---

## ★ `ng generate component` — Preferred Command

> **Always use `ng generate component` (or its alias `ng g c`) to create components.**
> Never create component files manually.

### Syntax

```bash
ng generate component [name] [options]
ng g c [name] [options]
```

### Key Options

| Option | Default | Description |
|---|---|---|
| `--inline-style` (`-s`) | `false` | Include styles inline in `.ts` instead of a separate `.css` file |
| `--inline-template` (`-t`) | `false` | Include the HTML template inline in `.ts` instead of a separate `.html` file |
| `--prefix` (`-p`) | `app` | CSS selector prefix (e.g. `--prefix admin` → `admin-my-comp`) |
| `--skip-tests` | `false` | Skip generating `.spec.ts` file |
| `--standalone` | `true` | Generate a standalone component (no NgModule required) |

### Required Rules for Components

- **Always use `--inline-template`** (`-t`): include the template inline in `.ts`. Do not use separate `.html` files.
- **Always use `--inline-style`** (`-s`): include styles inline in `.ts`. Do not use separate `.css/.scss` files.
- **Always use `--standalone`**: standalone components are the default in modern Angular (v17+). Do not declare components in NgModule unless needed for legacy.
- **Always specify `--prefix`** when the project prefix is not `app`: check the prefix in `angular.json` and align it.
- **Use `--skip-tests`** only for scaffolding or purely presentational components; otherwise generate tests.

### Examples

```bash
# Standalone component with inline template and style (standard project setup)
ng generate component features/user-profile \
  --inline-template \
  --inline-style \
  --standalone \
  --skip-tests

# With custom prefix
ng generate component shared/header \
  --inline-template \
  --inline-style \
  --standalone \
  --prefix myapp

# Short form equivalent
ng g c features/user-profile -t -s --standalone --skip-tests

# Component with tests (for components with logic)
ng g c features/dashboard -t -s --standalone

# Flat component (no subfolder)
ng g c shared/spinner -t -s --standalone --flat
```

### Expected Output (standard configuration)

With `--inline-template --inline-style --standalone`:

```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-user-profile',
  standalone: true,
  imports: [],
  template: `
    <p>user-profile works!</p>
  `,
  styles: ``
})
export class UserProfileComponent {}
```

---

## Other `ng generate` Schematics

### Service

```bash
ng generate service services/user
ng g s services/user --skip-tests
```

### Directive

```bash
ng generate directive directives/highlight
ng g d directives/highlight --standalone --skip-tests
```

### Pipe

```bash
ng generate pipe pipes/format-date
ng g p pipes/format-date --standalone --skip-tests
```

### Interface / Class / Enum

```bash
ng generate interface models/user
ng generate class models/user
ng generate enum models/user-role
```

### Guard

```bash
ng generate guard guards/auth
```

### Interceptor

```bash
ng generate interceptor interceptors/auth
```

### Module (legacy/NgModule only)

```bash
ng generate module features/admin
```

> Avoid modules in new projects. Use standalone components with direct `imports` instead.

---

## `--dry-run` — Safe Preview

Before any `ng generate`, use `--dry-run` (alias `-d`) to preview files that will be created without writing them:

```bash
ng g c features/my-feature -t -s --standalone --dry-run
```

---

## Naming Conventions

- Use **kebab-case** for names: `ng g c user-profile`, not `UserProfile`.
- Organize by feature: `ng g c features/auth/login-form`.
- Use `shared/` folders for components reused across features.
- Use `services/`, `models/`, `guards/`, `interceptors/` folders for the respective schematics.

---

## Useful Support Commands

```bash
# Lista tutti gli schematics disponibili
ng generate --help

# Help specifico per un schematic
ng generate component --help

# Lint del progetto
ng lint

# Estrai messaggi i18n
ng extract-i18n
```

---

## Anti-Patterns to Avoid

- **Never create component files manually**: always use `ng g c`.
- **Never use separate template or style files** (`.html`, `.css`): use `--inline-template` and `--inline-style`.
- **Never declare components in NgModule** in new projects: use `--standalone`.
- **Never omit `--prefix`** if the project uses a prefix other than `app`; wrong selectors cause naming conflicts.
- **Always use `--dry-run`** before generating in unfamiliar folders.
