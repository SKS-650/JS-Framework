# 🅰️ Angular — The Complete Guide

> 🏢 **The enterprise-grade, full-featured TypeScript framework**
> Built by Google · Powering mission-critical applications worldwide

---

## 📋 Table of Contents

1. [What is Angular?](#what-is-angular)
2. [Why Angular?](#why-angular)
3. [Installation & Setup](#installation--setup)
4. [Project Structure](#project-structure)
5. [Modules](#modules)
6. [Components](#components)
7. [Templates & Data Binding](#templates--data-binding)
8. [Directives](#directives)
9. [Services & Dependency Injection](#services--dependency-injection)
10. [Routing](#routing)
11. [Forms](#forms)
12. [HTTP Client](#http-client)
13. [Pipes](#pipes)
14. [Lifecycle Hooks](#lifecycle-hooks)
15. [RxJS & Observables](#rxjs--observables)
16. [State Management (NgRx)](#state-management-ngrx)
17. [Testing](#testing)
18. [Best Practices](#best-practices)

---

## 🧠 What is Angular?

**Angular** is a comprehensive, opinionated **TypeScript-based framework** created and maintained by **Google**. It is a complete platform for building large-scale, enterprise web applications — providing everything out of the box: routing, forms, HTTP, animations, testing, and more.

> 💡 Angular is a **framework**, not just a library. It enforces structure, making it ideal for large teams building complex, long-lived applications.

### 📅 Timeline
```
2010 → AngularJS (Angular 1) — Original JavaScript framework
2016 → Angular 2 — Complete rewrite in TypeScript
2023 → Angular 16+ — Standalone components, Signals
2024 → Angular 17+ — New control flow, Deferrable views
```

---

## 🤔 Why Angular?

| Feature | Benefit |
|---|---|
| 🏗️ Opinionated Structure | Consistent code across large teams |
| 📘 TypeScript First | Type safety, better IDE support |
| 🔋 Batteries Included | No need to pick extra libraries |
| 💉 Dependency Injection | Testable, loosely coupled code |
| 🔄 Two-Way Data Binding | Synchronized model and view |
| 🏢 Enterprise Ready | Built for scale, longevity, compliance |
| 🧪 Built-in Testing | Jasmine + Karma + TestBed included |
| 🔥 Angular CLI | Powerful code generation tooling |

---

## 🚀 Installation & Setup

### 📦 Prerequisites
```bash
# Requires Node.js v18+
node --version
npm --version
```

### 🛠️ Install Angular CLI
```bash
# Install the Angular CLI globally
npm install -g @angular/cli

# Verify installation
ng version
```

### ⚡ Create a New Project
```bash
# Create new Angular project
ng new my-angular-app

# CLI will ask:
# ? Would you like to add Angular routing? › Yes
# ? Which stylesheet format? › CSS / SCSS / SASS

# Navigate into the project
cd my-angular-app

# Start the development server
ng serve --open
# Opens at http://localhost:4200
```

### 🔧 Useful CLI Commands
```bash
ng generate component  components/header   # 🧩 Generate component
ng generate service    services/auth        # ⚙️ Generate service
ng generate module     features/dashboard   # 📦 Generate module
ng generate pipe       pipes/currency       # 🔧 Generate pipe
ng generate guard      guards/auth          # 🛡️ Generate guard
ng build --configuration production         # 🏗️ Production build
ng test                                      # 🧪 Run unit tests
ng e2e                                       # 🔬 Run E2E tests
ng lint                                      # 📏 Lint the project
```

---

## 📁 Project Structure

```
my-angular-app/
├── 📂 src/
│   ├── 📂 app/
│   │   ├── 📂 components/      # Shared/dumb components
│   │   ├── 📂 pages/           # Routed page components
│   │   ├── 📂 services/        # Business logic & API calls
│   │   ├── 📂 models/          # TypeScript interfaces/types
│   │   ├── 📂 guards/          # Route guards
│   │   ├── 📂 pipes/           # Custom pipes
│   │   ├── 📂 interceptors/    # HTTP interceptors
│   │   ├── app.component.ts    # Root component
│   │   ├── app.component.html  # Root template
│   │   ├── app.module.ts       # Root module
│   │   └── app-routing.module.ts # Route definitions
│   ├── 📂 assets/              # Images, fonts, etc.
│   ├── 📂 environments/        # Environment configs
│   │   ├── environment.ts      # Development config
│   │   └── environment.prod.ts # Production config
│   ├── index.html              # HTML entry point
│   ├── main.ts                 # Bootstrap entry
│   └── styles.scss             # Global styles
├── angular.json                # Angular workspace config
├── tsconfig.json               # TypeScript config
└── package.json
```

---

## 📦 Modules

Modules are containers for a cohesive block of code (components, services, pipes).

```typescript
// app.module.ts
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { HttpClientModule } from '@angular/common/http';
import { FormsModule, ReactiveFormsModule } from '@angular/forms';
import { AppRoutingModule } from './app-routing.module';
import { AppComponent } from './app.component';

@NgModule({
  declarations: [
    AppComponent,       // Components, directives, pipes declared here
  ],
  imports: [
    BrowserModule,          // 🌐 Core browser functionality
    AppRoutingModule,       // 🗺️ Routing
    HttpClientModule,       // 🌍 HTTP calls
    FormsModule,            // 📝 Template-driven forms
    ReactiveFormsModule,    // 📝 Reactive forms
  ],
  providers: [],            // ⚙️ Services (use providedIn: 'root' instead)
  bootstrap: [AppComponent] // 🚀 Root component
})
export class AppModule { }
```

---

## 🧩 Components

The building blocks of Angular UIs. Each component = Template + Class + Styles.

```typescript
// user-card.component.ts
import { Component, Input, Output, EventEmitter, OnInit } from '@angular/core';

@Component({
  selector: 'app-user-card',       // 🏷️ HTML tag: <app-user-card>
  templateUrl: './user-card.component.html',
  styleUrls: ['./user-card.component.scss'],
})
export class UserCardComponent implements OnInit {
  @Input() user!: { name: string; role: string; avatar: string };
  @Output() cardClicked = new EventEmitter<string>();

  fullGreeting: string = '';

  ngOnInit(): void {
    this.fullGreeting = `👋 Welcome, ${this.user.name}!`;
  }

  onCardClick(): void {
    this.cardClicked.emit(this.user.name);
  }
}
```

```html
<!-- user-card.component.html -->
<div class="user-card" (click)="onCardClick()">
  <img [src]="user.avatar" [alt]="user.name" class="avatar" />
  <div class="info">
    <h2>{{ fullGreeting }}</h2>
    <span class="role">💼 {{ user.role }}</span>
  </div>
</div>
```

---

## 🔗 Templates & Data Binding

Angular offers four types of data binding:

```html
<!-- 1️⃣ Interpolation — Component → Template -->
<h1>{{ title }}</h1>
<p>Total: {{ items.length }} items</p>

<!-- 2️⃣ Property Binding — Component → Template (DOM property) -->
<img [src]="imageUrl" [alt]="imageAlt" />
<button [disabled]="isLoading">Submit</button>

<!-- 3️⃣ Event Binding — Template → Component -->
<button (click)="onSubmit()">🚀 Submit</button>
<input (keyup.enter)="onEnter()" />

<!-- 4️⃣ Two-Way Binding — Component ↔ Template (requires FormsModule) -->
<input [(ngModel)]="searchQuery" placeholder="🔍 Search..." />
<p>You typed: {{ searchQuery }}</p>
```

---

## 🎛️ Directives

Directives extend HTML with new behavior or structure.

### 🔹 Structural Directives (change DOM structure)
```html
<!-- *ngIf — Conditional rendering -->
<div *ngIf="isLoggedIn; else loginBlock">
  <p>✅ Welcome back, {{ user.name }}!</p>
</div>
<ng-template #loginBlock>
  <p>🔒 Please log in.</p>
</ng-template>

<!-- *ngFor — List rendering -->
<ul>
  <li *ngFor="let item of items; let i = index; trackBy: trackById">
    {{ i + 1 }}. {{ item.name }}
  </li>
</ul>

<!-- *ngSwitch — Switch-case rendering -->
<div [ngSwitch]="status">
  <p *ngSwitchCase="'active'">🟢 Active</p>
  <p *ngSwitchCase="'pending'">🟡 Pending</p>
  <p *ngSwitchDefault>🔴 Inactive</p>
</div>
```

### 🔹 New Control Flow (Angular 17+)
```html
<!-- @if block (replaces *ngIf) -->
@if (isLoggedIn) {
  <p>✅ Logged in!</p>
} @else {
  <p>🔒 Please log in.</p>
}

<!-- @for block (replaces *ngFor) -->
@for (item of items; track item.id) {
  <li>{{ item.name }}</li>
}

<!-- @switch block -->
@switch (status) {
  @case ('active') { <span>🟢 Active</span> }
  @default { <span>🔴 Inactive</span> }
}
```

### 🔹 Attribute Directives
```html
<!-- [ngClass] — Dynamic CSS classes -->
<div [ngClass]="{ 'active': isActive, 'disabled': isDisabled }">...</div>

<!-- [ngStyle] — Dynamic inline styles -->
<p [ngStyle]="{ 'color': textColor, 'font-size': fontSize + 'px' }">...</p>
```

---

## ⚙️ Services & Dependency Injection

Services hold **business logic** and are shared across components via Angular's DI system.

```typescript
// auth.service.ts
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable, BehaviorSubject } from 'rxjs';
import { tap } from 'rxjs/operators';

@Injectable({
  providedIn: 'root', // 🌐 Available app-wide as a singleton
})
export class AuthService {
  private apiUrl = 'https://api.example.com';
  private currentUserSubject = new BehaviorSubject<any>(null);
  public currentUser$ = this.currentUserSubject.asObservable();

  constructor(private http: HttpClient) {}

  login(email: string, password: string): Observable<any> {
    return this.http.post(`${this.apiUrl}/login`, { email, password }).pipe(
      tap(user => this.currentUserSubject.next(user))
    );
  }

  logout(): void {
    this.currentUserSubject.next(null);
    localStorage.removeItem('token');
  }

  get isLoggedIn(): boolean {
    return !!this.currentUserSubject.value;
  }
}

// Using the service in a component
@Component({ ... })
export class LoginComponent {
  constructor(private authService: AuthService) {} // 💉 Inject!

  onLogin(email: string, password: string): void {
    this.authService.login(email, password).subscribe({
      next: () => console.log('✅ Logged in!'),
      error: (err) => console.error('❌ Error:', err),
    });
  }
}
```

---

## 🗺️ Routing

```typescript
// app-routing.module.ts
import { NgModule } from '@angular/core';
import { RouterModule, Routes } from '@angular/router';
import { AuthGuard } from './guards/auth.guard';

const routes: Routes = [
  { path: '', redirectTo: '/home', pathMatch: 'full' },
  { path: 'home', component: HomeComponent },
  { path: 'about', component: AboutComponent },

  // 🔒 Protected route with guard
  { path: 'dashboard', component: DashboardComponent, canActivate: [AuthGuard] },

  // 📦 Lazy-loaded feature module
  {
    path: 'admin',
    loadChildren: () => import('./admin/admin.module').then(m => m.AdminModule),
  },

  // 🔗 Route with parameter
  { path: 'user/:id', component: UserDetailComponent },

  // 404 catch-all
  { path: '**', component: NotFoundComponent },
];

@NgModule({
  imports: [RouterModule.forRoot(routes)],
  exports: [RouterModule],
})
export class AppRoutingModule {}
```

```html
<!-- In your template -->
<nav>
  <a routerLink="/home" routerLinkActive="active">🏠 Home</a>
  <a routerLink="/dashboard" routerLinkActive="active">📊 Dashboard</a>
</nav>

<!-- Router outlet — where routed components render -->
<router-outlet></router-outlet>
```

---

## 📝 Forms

### 🔹 Reactive Forms (Recommended)
```typescript
import { FormBuilder, FormGroup, Validators } from '@angular/forms';

@Component({ ... })
export class RegisterComponent {
  form: FormGroup;

  constructor(private fb: FormBuilder) {
    this.form = this.fb.group({
      name:     ['', [Validators.required, Validators.minLength(2)]],
      email:    ['', [Validators.required, Validators.email]],
      password: ['', [Validators.required, Validators.minLength(8)]],
    });
  }

  get name() { return this.form.get('name'); }
  get email() { return this.form.get('email'); }

  onSubmit(): void {
    if (this.form.valid) {
      console.log('✅ Form Data:', this.form.value);
    }
  }
}
```

```html
<form [formGroup]="form" (ngSubmit)="onSubmit()">
  <input formControlName="name" placeholder="👤 Full Name" />
  <div *ngIf="name?.invalid && name?.touched" class="error">
    ⚠️ Name is required (min 2 chars)
  </div>

  <input formControlName="email" type="email" placeholder="📧 Email" />
  <div *ngIf="email?.invalid && email?.touched" class="error">
    ⚠️ Valid email required
  </div>

  <button type="submit" [disabled]="form.invalid">🚀 Register</button>
</form>
```

---

## 🌐 HTTP Client

```typescript
// product.service.ts
import { Injectable } from '@angular/core';
import { HttpClient, HttpParams } from '@angular/common/http';
import { Observable } from 'rxjs';
import { catchError, map } from 'rxjs/operators';

export interface Product {
  id: number;
  name: string;
  price: number;
}

@Injectable({ providedIn: 'root' })
export class ProductService {
  private apiUrl = 'https://api.example.com/products';

  constructor(private http: HttpClient) {}

  getAll(page: number = 1): Observable<Product[]> {
    const params = new HttpParams().set('page', page);
    return this.http.get<Product[]>(this.apiUrl, { params });
  }

  getById(id: number): Observable<Product> {
    return this.http.get<Product>(`${this.apiUrl}/${id}`);
  }

  create(product: Omit<Product, 'id'>): Observable<Product> {
    return this.http.post<Product>(this.apiUrl, product);
  }

  update(id: number, changes: Partial<Product>): Observable<Product> {
    return this.http.patch<Product>(`${this.apiUrl}/${id}`, changes);
  }

  delete(id: number): Observable<void> {
    return this.http.delete<void>(`${this.apiUrl}/${id}`);
  }
}
```

---

## 🔧 Pipes

Pipes transform displayed values in templates.

```typescript
// Built-in pipes
{{ price | currency:'USD':'symbol':'1.2-2' }}   // 💰 $99.99
{{ today | date:'mediumDate' }}                   // 📅 Jan 15, 2024
{{ name | uppercase }}                            // 🔤 ALICE
{{ description | slice:0:100 }}                   // ✂️ Truncate
{{ data | json }}                                 // 🔍 Debug objects
{{ 0.75 | percent }}                             // 📊 75%

// Custom Pipe
import { Pipe, PipeTransform } from '@angular/core';

@Pipe({ name: 'timeAgo' })
export class TimeAgoPipe implements PipeTransform {
  transform(date: Date): string {
    const seconds = Math.floor((new Date().getTime() - date.getTime()) / 1000);
    if (seconds < 60) return `${seconds}s ago ⏱️`;
    if (seconds < 3600) return `${Math.floor(seconds / 60)}m ago ⏰`;
    return `${Math.floor(seconds / 3600)}h ago 🕐`;
  }
}

// Usage: {{ post.createdAt | timeAgo }}
```

---

## 🔄 Lifecycle Hooks

```typescript
import { Component, OnInit, OnDestroy, OnChanges, SimpleChanges } from '@angular/core';

@Component({ ... })
export class MyComponent implements OnInit, OnChanges, OnDestroy {
  ngOnChanges(changes: SimpleChanges): void {
    // 🔄 Called when @Input properties change
    console.log('Input changed:', changes);
  }

  ngOnInit(): void {
    // 🏁 Called once after component initializes
    // ✅ Best place for initial data loading
    this.loadData();
  }

  ngOnDestroy(): void {
    // 🧹 Called before component is destroyed
    // ✅ Unsubscribe from observables here!
    this.subscription.unsubscribe();
  }
}
```

---

## 🌊 RxJS & Observables

RxJS is Angular's reactive programming library — the backbone of async operations.

```typescript
import { Observable, Subject, combineLatest, of } from 'rxjs';
import {
  map, filter, switchMap, debounceTime,
  distinctUntilChanged, takeUntil
} from 'rxjs/operators';

@Component({ ... })
export class SearchComponent implements OnInit, OnDestroy {
  searchQuery = new BehaviorSubject<string>('');
  private destroy$ = new Subject<void>();

  results$: Observable<Product[]> = this.searchQuery.pipe(
    debounceTime(300),              // ⏳ Wait 300ms after typing
    distinctUntilChanged(),          // 🚫 Ignore duplicate values
    filter(q => q.length > 2),       // 🔍 Only search if 3+ chars
    switchMap(q =>                   // 🔄 Cancel previous, start new
      this.productService.search(q)
    ),
    takeUntil(this.destroy$)         // 🧹 Auto-unsubscribe on destroy
  );

  ngOnDestroy(): void {
    this.destroy$.next();
    this.destroy$.complete();
  }
}
```

---

## 🏪 State Management (NgRx)

```bash
# Install NgRx
npm install @ngrx/store @ngrx/effects @ngrx/entity
```

```typescript
// counter.actions.ts
import { createAction, props } from '@ngrx/store';
export const increment = createAction('[Counter] Increment');
export const decrement = createAction('[Counter] Decrement');
export const reset     = createAction('[Counter] Reset');

// counter.reducer.ts
import { createReducer, on } from '@ngrx/store';
export const initialState = { count: 0 };

export const counterReducer = createReducer(
  initialState,
  on(increment, state => ({ ...state, count: state.count + 1 })),
  on(decrement, state => ({ ...state, count: state.count - 1 })),
  on(reset,     state => ({ ...state, count: 0 })),
);

// counter.selectors.ts
import { createSelector } from '@ngrx/store';
export const selectCount = (state: any) => state.counter.count;

// In component
this.count$ = this.store.select(selectCount);
this.store.dispatch(increment());
```

---

## 🧪 Testing

```typescript
// user-card.component.spec.ts
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { UserCardComponent } from './user-card.component';

describe('🧪 UserCardComponent', () => {
  let component: UserCardComponent;
  let fixture: ComponentFixture<UserCardComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [UserCardComponent],
    }).compileComponents();

    fixture = TestBed.createComponent(UserCardComponent);
    component = fixture.componentInstance;
    component.user = { name: 'Alice', role: 'Admin', avatar: '' };
    fixture.detectChanges();
  });

  it('✅ should create', () => {
    expect(component).toBeTruthy();
  });

  it('✅ should display user name', () => {
    const el = fixture.nativeElement.querySelector('h2');
    expect(el.textContent).toContain('Alice');
  });

  it('✅ should emit event on click', () => {
    jest.spyOn(component.cardClicked, 'emit');
    fixture.nativeElement.querySelector('.user-card').click();
    expect(component.cardClicked.emit).toHaveBeenCalledWith('Alice');
  });
});
```

---

## ✅ Best Practices

| 🏆 Practice | 📖 Description |
|---|---|
| 🧩 Smart/Dumb components | Smart = logic, Dumb = presentation only |
| 📦 Feature modules | Organize by feature, lazy-load where possible |
| 🌊 Async pipe | Use `async` pipe to auto-unsubscribe observables |
| 💉 Injectable services | Keep business logic out of components |
| 🛡️ Strong typing | Use interfaces & strict TypeScript |
| 🧹 takeUntil pattern | Prevent memory leaks from subscriptions |
| 🔒 Route guards | Protect routes with `canActivate` |
| ⚡ OnPush strategy | Optimize change detection for performance |
| 📏 trackBy | Always use `trackBy` in `*ngFor` for lists |
| 🔑 Environment files | Keep configs out of source code |

---

## 📚 Learning Resources

- 🌐 [Official Angular Docs](https://angular.dev) — Comprehensive & official
- 🎓 [Angular Tour of Heroes](https://angular.dev/tutorial) — Classic beginner tutorial
- 📺 YouTube: Fireship, Academind, Angular University
- 📖 "Angular: Up and Running" by Shyam Seshadri

---

> 💡 **Pro Tip:** Angular's learning curve is steeper than React or Vue, but the structure it enforces pays dividends on large teams. Invest time in understanding RxJS — it unlocks the full power of Angular.

> 🚀 **Next Steps:** Master reactive forms and RxJS, then explore NgRx for complex state management in enterprise applications.

---
*🅰️ Angular — Structure. Scale. Stability.*
