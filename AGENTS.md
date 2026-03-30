# AGENTS.md - Customer PWA Frontend

## Project Overview
This is an Angular 15 PWA application for customer management with CRUD operations. It uses Angular Material for UI components and communicates with a backend API via OpenAPI-generated services.

## Build/Lint/Test Commands

### Development
```bash
ng serve                    # Start dev server at http://localhost:4200
ng serve --configuration=production  # Dev server with production config
```

### Build
```bash
npm run build               # Production build (ng build --configuration production --aot)
ng build --watch            # Watch mode for development
```

### Testing
```bash
npm test                    # Run all tests (ng test)
ng test --browsers=ChromeHeadless  # Run tests in headless Chrome
ng test --watch             # Watch mode for tests
```

**Run a single test file:**
```bash
ng test --include='**/customers.component.spec.ts'
ng test --include='**/app.component.spec.ts'
```

### Docker
```bash
npm run docker-build        # docker build -t angular-customer-pwa .
npm run docker-run          # docker run -p 80:80 angular-customer-pwa
```

## Code Style Guidelines

### TypeScript Configuration
- Strict mode enabled (`strict: true` in tsconfig.json)
- Single quotes for `.ts` files (`.editorconfig`)
- 2-space indentation (no tabs)
- Trailing whitespace trimmed
- Final newline required

### Naming Conventions
| Element | Convention | Example |
|---------|------------|---------|
| Components | PascalCase | `CustomersComponent`, `AddCustomerComponent` |
| Services | PascalCase | `CustomerAPIService` |
| Interfaces | PascalCase | `Customer` |
| Variables | camelCase | `customerForm`, `dataSource` |
| Methods | camelCase | `findAllCustomers()`, `openDeleteModal()` |
| Constants | PascalCase | `CUSTOMER_SERVICE_BASE_PATH` |
| CSS classes | kebab-case | `.content span` |
| Component selector | `app-` prefix | `app-customers`, `app-add-customer` |

### Angular Patterns

#### Component Structure
```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-component-name',
  templateUrl: './component-name.component.html',
  styleUrls: ['./component-name.css']
})
export class ComponentNameComponent {
  // Use definite assignment assertion (!) for ViewChild
  @ViewChild(MatPaginator) paginator!: MatPaginator;
  
  // Use readonly for injected services
  constructor(private service: Service) {}
}
```

#### Module Organization
- Use NgModule-based architecture (NOT standalone components)
- Lazy load feature modules via `loadChildren`
- Export shared components from modules
- Centralize Material imports in `MaterialModule`

#### Dependency Injection
```typescript
constructor(
  private service: Service,
  @Inject(MAT_DIALOG_DATA) public data: any,
  public dialogRef: MatDialogRef<Component>
) {}
```

### Import Organization
1. Angular core imports (`@angular/*`)
2. Third-party imports (`rxjs`, `@angular/material`)
3. App imports (services, components, modules)
4. Relative imports for sibling files

### TypeScript Strict Rules
- `strict: true` - all strict type checks
- `noImplicitOverride: true` - require `override` keyword
- `noPropertyAccessFromIndexSignature: true` - use `.` not `[]`
- `noImplicitReturns: true` - all code paths must return
- `strictTemplates: true` - strict template type checking

### Data Models
```typescript
export interface Customer {
  id?: number;
  name?: string;
  email?: string;
  // Use optional properties (?) for nullable fields
}
```

### Error Handling
```typescript
// Observable error handling
this.service.method().subscribe({
  next: (v) => console.log(v),
  error: (e) => console.error(e),
  complete: () => console.info('complete')
});

// Bootstrap error handling
platformBrowserDynamic().bootstrapModule(AppModule)
  .catch(err => console.error(err));
```

### RxJS Patterns
- Use `Subscription` cleanup in `ngOnDestroy`
- Prefer `BehaviorSubject` for state management
- Use `async` pipe in templates when possible

### Testing Patterns
```typescript
describe('ComponentName', () => {
  let component: ComponentName;
  let fixture: ComponentFixture<ComponentName>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [ComponentName],
      imports: [MaterialModule, HttpClientModule]
    }).compileComponents();

    fixture = TestBed.createComponent(ComponentName);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });
});
```

## File Organization
```
src/
  app/
    modules/
      customers/           # Feature module
        list-customers/
        add-customer/
        delete-customer/
      sidenav/            # Shared component module
      material.module.ts  # Material imports
    app.component.ts
    app.module.ts
    app-routing.module.ts
  services/
    customerService/      # OpenAPI-generated service
  environments/
    environment.ts        # Dev config
    environment.prod.ts   # Prod config
  styles.css
  main.ts
```

## Key Dependencies
- Angular 15.2.x
- Angular Material 15.2.x
- RxJS 7.8.x
- TypeScript 4.9.x
- Jasmine + Karma for testing

## Environment Configuration
Environment variables are injected via `environment.ts` files. The `API_ENDPOINT` is provided via `CUSTOMER_SERVICE_BASE_PATH` injection token.
