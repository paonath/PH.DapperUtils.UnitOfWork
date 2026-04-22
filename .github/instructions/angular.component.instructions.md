---
description: 'Instructions for creating standalone Angular components with inline templates.'
applyTo: "**/*.component.ts"
---
# Standalone Angular Component Instructions

## Steps to Create a Standalone Component

1. **Read existing components and services**
    Identify established patterns in the project before creating any new component.

2. **Generate the Standalone Component**
    Use Angular CLI to create a new standalone component with inline template:
    ```bash
    ng generate component component-name --standalone --inlineTemplate --inlineStyle
    ```

3. **Generated File Structure**
    ```typescript
    import { Component } from '@angular/core';

    @Component({
      selector: 'app-component-name',
      standalone: true,
      template: `<p>component-name works!</p>`,
      styles: [``]
    })
    export class ComponentNameComponent {}
    ```

4. **Update the Inline Template**
    Update the `template` property to match your project's requirements.

5. **Import the Component**
    Since the component is standalone, import it directly into another component or module:
    ```typescript
    import { ComponentNameComponent } from './path/component-name.component';

    @Component({
      selector: 'app-root',
      standalone: true,
      imports: [ComponentNameComponent],
      template: `<app-component-name></app-component-name>`,
    })
    export class AppComponent {}
    ```

## Best Practices
- **Template**: Keep inline templates simple and readable. Prefer `template` inline over separate `.html` files.
- **Styles**: Prefer `styles` inline over `styleUrls`; keep styles scoped and component-specific.
- **Reusability**: Design standalone components as self-contained, reusable units.
- **Services**: Inject services via DI using `inject()`; organize services in the `services/` folder.
- **Models**: Define data models in the `models/` folder. Only use properties and methods that actually exist — never invent or assume.

Seguendo queste istruzioni, potrai creare e utilizzare componenti standalone in Angular in modo efficiente.  