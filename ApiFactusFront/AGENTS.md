# AGENTS.md - ApiFactus Frontend

## Project Overview

This is an Angular 21 standalone component application. The project uses:

- **Framework**: Angular 21 with standalone components (no NgModules)
- **Testing**: Vitest with Angular testing utilities
- **Formatting**: Prettier
- **Language**: TypeScript with strict mode enabled

## Build/Lint/Test Commands

### Development

```bash
# Start development server with hot reload
npm start

# Start in another terminal after initial build
ng serve
```

### Build

```bash
# Production build
npm run build

# Development build (faster, no optimization)
npm run build -- --configuration development

# Watch mode for development
npm run watch
```

### Testing

```bash
# Run all tests
npm test

# Run tests once (CI mode)
npm test -- --run

# Run tests for a specific file
npm test -- --filter=footer

# Run tests matching a pattern
npm test -- --grep="Navbar"
```

### Code Quality

```bash
# Format code with Prettier (check only)
npx prettier --check "src/**/*.ts"

# Format code with Prettier (write changes)
npx prettier --write "src/**/*.ts"
```

## Project Structure

```
src/
├── app/
│   ├── core/           # Core functionality (auth, interceptors, layouts)
│   │   ├── auth/
│   │   ├── interceptors/
│   │   └── layouts/    # Shared layout components (navbar, footer)
│   ├── features/       # Feature modules (login, etc.)
│   │   └── login/
│   │       ├── components/
│   │       └── pages/
│   ├── shared/         # Shared code
│   │   ├── components/
│   │   ├── directives/
│   │   ├── models/
│   │   ├── pipes/
│   │   └── services/
│   ├── app.ts          # Root component
│   ├── app.config.ts   # Application configuration
│   └── app.routes.ts   # Route definitions
├── environments/       # Environment-specific configuration
└── styles.css          # Global styles
```

## Code Style Guidelines

### Component Structure

Each component should be in its own folder with 4 files:

```
component-name/
├── component-name.ts    # Component class
├── component-name.html # Template
├── component-name.css   # Styles
└── component-name.spec.ts # Tests
```

### TypeScript Conventions

1. **Imports**
   - Use relative imports for local files
   - Alphabetically sort imports within groups
   - Blank line between import groups

2. **Naming Conventions**
   - **Classes/Components**: PascalCase (e.g., `NavbarComponent` → file: `navbar.ts`)
   - **Variables/Methods**: camelCase
   - **Interfaces**: PascalCase (no "I" prefix)
   - **Constants**: UPPER_SNAKE_CASE
   - **Files**: kebab-case (e.g., `navbar.component.ts` or `navbar.ts`)

3. **Type Annotations**
   - Always use explicit return types on public methods
   - Use `readonly` for properties that should not be modified
   - Prefer `interface` over `type` for object shapes

4. **Signals (Angular 21)**
   - Use signals for reactive state
   - Use `computed()` for derived values
   - Use `effect()` for side effects

### Standalone Components

```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-example',
  imports: [], // Declare imported components/directives
  templateUrl: './example.html',
  styleUrl: './example.css',
})
export class Example {}
```

### Template Guidelines

- Use `*ngIf` and `*ngFor` for structural directives
- Prefer `@if` and `@for` control flow syntax (Angular 17+)
- Always use strict null checks in templates
- Use `?.` optional chaining for potentially null values

### Testing Conventions

```typescript
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { MyComponent } from './my-component';

describe('MyComponent', () => {
  let component: MyComponent;
  let fixture: ComponentFixture<MyComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [MyComponent],
    }).compileComponents();

    fixture = TestBed.createComponent(MyComponent);
    component = fixture.componentInstance;
    await fixture.whenStable();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });
});
```

### Error Handling

- Use `try/catch` with async/await for error handling
- Handle errors at the appropriate level (service vs component)
- Use typed errors when possible
- Log errors appropriately for debugging

### RxJS (if used)

- Use `async` pipe in templates when possible
- Unsubscribe using `takeUntilDestroyed()` or `DestroyRef`
- Prefer `complete()` on Subjects
- Use descriptive variable names for observables (e.g., `users$`)

## TypeScript Strict Settings

The project uses strict TypeScript with these enabled:

- `strict: true`
- `noImplicitOverride: true`
- `noPropertyAccessFromIndexSignature: true`
- `noImplicitReturns: true`
- `noFallthroughCasesInSwitch: true`

## Prettier Configuration

```json
{
  "printWidth": 100,
  "singleQuote": true
}
```

## Common Patterns

### Dependency Injection (Standalone)

```typescript
import { inject } from '@angular/core';

export class MyService {
  private http = inject(HttpClient);
}
```

### Signals Usage

```typescript
import { signal, computed } from '@angular/core';

export class MyComponent {
  count = signal(0);
  doubled = computed(() => this.count() * 2);
}
```

### Routing (Standalone)

```typescript
export const routes: Routes = [
  { path: '', component: HomeComponent },
  { path: 'login', component: LoginComponent },
];
```
