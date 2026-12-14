# 🔷 TypeScript — The Complete Guide

> 🛡️ **JavaScript with superpowers — static types, better tooling, fewer bugs**
> Built by Microsoft · The professional standard for scalable JavaScript

---

## 📋 Table of Contents

1. [What is TypeScript?](#what-is-typescript)
2. [Why TypeScript?](#why-typescript)
3. [Installation & Setup](#installation--setup)
4. [Basic Types](#basic-types)
5. [Interfaces](#interfaces)
6. [Type Aliases](#type-aliases)
7. [Functions](#functions)
8. [Enums](#enums)
9. [Classes](#classes)
10. [Generics](#generics)
11. [Union & Intersection Types](#union--intersection-types)
12. [Type Narrowing & Guards](#type-narrowing--guards)
13. [Utility Types](#utility-types)
14. [Modules & Namespaces](#modules--namespaces)
15. [Decorators](#decorators)
16. [TypeScript with React](#typescript-with-react)
17. [TypeScript Configuration](#typescript-configuration)
18. [Best Practices](#best-practices)

---

## 🧠 What is TypeScript?

**TypeScript** is a **strongly-typed superset of JavaScript** developed by Microsoft. It compiles down to plain JavaScript and runs anywhere JavaScript runs. TypeScript adds optional static typing, modern JavaScript features, and powerful tooling support.

> 💡 TypeScript is not a different language — it's JavaScript with a type system layered on top. All valid JavaScript is valid TypeScript.

### 📅 Why It Exists
```
JavaScript Problem:
  let user = fetchUser();
  console.log(user.nmae); // ❌ Typo! "name" vs "nmae" — only fails at runtime

TypeScript Solution:
  let user: User = fetchUser();
  console.log(user.nmae); // ✅ Caught at COMPILE TIME — before it ships!
```

---

## 🤔 Why TypeScript?

| Feature | Benefit |
|---|---|
| 🛡️ Type Safety | Catch bugs at compile time, not runtime |
| 🧠 IntelliSense | Autocomplete for everything |
| 📖 Self-Documenting | Types serve as inline documentation |
| 🔄 Refactoring | Rename safely across entire codebase |
| 🏢 Scale | Manage large codebases with confidence |
| 🌍 Industry Standard | Required/preferred at most tech companies |
| 🔄 Gradual Adoption | Add types incrementally to existing JS |

---

## 🚀 Installation & Setup

```bash
# Install TypeScript globally
npm install -g typescript

# Or install per project (recommended)
npm install --save-dev typescript

# Check version
tsc --version

# Initialize TypeScript config
tsc --init
# → Creates tsconfig.json

# Compile a TypeScript file
tsc index.ts        # → Creates index.js

# Watch mode (recompile on changes)
tsc --watch

# For Node.js development
npm install --save-dev ts-node tsx nodemon @types/node
npx ts-node index.ts   # Run TS directly without compiling
```

---

## 🎯 Basic Types

```typescript
// ─── Primitive Types ───────────────────────────────────────────────────────

let username: string = "Alice 👤";
let age: number = 25;
let isActive: boolean = true;
let nothing: null = null;
let undef: undefined = undefined;
let bigNum: bigint = 9007199254740991n;
let sym: symbol = Symbol('unique');

// ─── Any, Unknown, Never ────────────────────────────────────────────────────

let anything: any = "I can be anything";   // ⚠️ Escape hatch — avoid
anything = 42;                              // No error
anything.whatever();                        // No error (dangerous!)

let mystery: unknown = "safer than any";    // ✅ Must narrow before use
if (typeof mystery === 'string') {
  console.log(mystery.toUpperCase());       // ✅ Safe
}

function throwError(msg: string): never {   // 🚫 Never returns
  throw new Error(msg);
}

// ─── Arrays ────────────────────────────────────────────────────────────────

let numbers: number[] = [1, 2, 3, 4, 5];
let names: Array<string> = ["Alice", "Bob"];
let matrix: number[][] = [[1, 2], [3, 4]];

// ─── Tuples ─────────────────────────────────────────────────────────────────

let point: [number, number] = [10, 20];        // Fixed length & types
let entry: [string, number] = ["Alice", 95];   // Name + score

// ─── Object Types ───────────────────────────────────────────────────────────

let user: {
  name: string;
  age: number;
  email?: string;  // ❓ Optional property
} = {
  name: "Alice",
  age: 25,
};

// ─── Literal Types ──────────────────────────────────────────────────────────

let direction: "north" | "south" | "east" | "west" = "north";
let statusCode: 200 | 400 | 401 | 403 | 500 = 200;

// ─── Type Assertions ────────────────────────────────────────────────────────

const input = document.getElementById('search') as HTMLInputElement;
input.value = "TypeScript rocks! 🔷";

const val = someValue as unknown as string; // Double assertion (use sparingly)
```

---

## 🏗️ Interfaces

Interfaces define the **shape** of an object.

```typescript
// 🔹 Basic Interface
interface User {
  id: number;
  name: string;
  email: string;
  avatar?: string;              // Optional
  readonly createdAt: Date;     // Read-only (can't be changed after assignment)
}

// 🔹 Extending Interfaces
interface AdminUser extends User {
  role: 'admin' | 'superadmin';
  permissions: string[];
}

// 🔹 Interface with Methods
interface Repository<T> {
  findAll(): Promise<T[]>;
  findById(id: number): Promise<T | null>;
  create(data: Omit<T, 'id'>): Promise<T>;
  update(id: number, data: Partial<T>): Promise<T>;
  delete(id: number): Promise<void>;
}

// 🔹 Implementing an Interface in a Class
class UserRepository implements Repository<User> {
  async findAll(): Promise<User[]> { return []; }
  async findById(id: number): Promise<User | null> { return null; }
  async create(data: Omit<User, 'id'>): Promise<User> { return { id: 1, ...data }; }
  async update(id: number, data: Partial<User>): Promise<User> { return { id, ...data } as User; }
  async delete(id: number): Promise<void> { }
}

// 🔹 Interface for Functions
interface Formatter {
  (value: string, locale?: string): string;
}
const formatDate: Formatter = (value, locale = 'en-US') => {
  return new Intl.DateTimeFormat(locale).format(new Date(value));
};

// 🔹 Index Signatures
interface StringMap {
  [key: string]: string;
}
const config: StringMap = { host: 'localhost', port: '3000' };
```

---

## 🏷️ Type Aliases

```typescript
// 🔹 Simple alias
type ID = string | number;
type Nullable<T> = T | null;
type Callback = () => void;

// 🔹 Object type alias
type Product = {
  id: number;
  name: string;
  price: number;
  category: Category;
  tags: string[];
};

// 🔹 Union and Intersection
type Status = 'pending' | 'processing' | 'completed' | 'failed';

type WithTimestamps = {
  createdAt: Date;
  updatedAt: Date;
};

type AuditedProduct = Product & WithTimestamps; // 🔗 Intersection

// 🔹 Mapped Types
type ReadOnly<T> = { readonly [K in keyof T]: T[K] };
type Optional<T> = { [K in keyof T]?: T[K] };
type StringValues<T> = { [K in keyof T]: string };

// Interface vs Type Alias
// Use Interface: for object shapes, especially when you want extensibility
// Use Type:      for unions, intersections, primitives, computed types
```

---

## 🔧 Functions

```typescript
// 🔹 Basic typed function
function add(a: number, b: number): number {
  return a + b;
}

// 🔹 Optional & Default parameters
function greet(name: string, greeting: string = "Hello", title?: string): string {
  const prefix = title ? `${title} ` : '';
  return `${greeting}, ${prefix}${name}! 👋`;
}

// 🔹 Rest parameters
function sum(...numbers: number[]): number {
  return numbers.reduce((total, n) => total + n, 0);
}

// 🔹 Function type signatures
type MathOperation = (a: number, b: number) => number;
const multiply: MathOperation = (a, b) => a * b;

// 🔹 Overloads
function formatValue(value: string): string;
function formatValue(value: number): string;
function formatValue(value: boolean): string;
function formatValue(value: string | number | boolean): string {
  if (typeof value === 'boolean') return value ? '✅ Yes' : '❌ No';
  if (typeof value === 'number') return value.toLocaleString();
  return value.trim();
}

// 🔹 Generic functions
function firstItem<T>(array: T[]): T | undefined {
  return array[0];
}

const firstNum = firstItem([1, 2, 3]);     // Type: number | undefined
const firstStr = firstItem(['a', 'b']);    // Type: string | undefined
```

---

## 🎨 Enums

```typescript
// 🔹 Numeric Enum (default)
enum Direction {
  North,   // 0
  South,   // 1
  East,    // 2
  West,    // 3
}
let dir: Direction = Direction.North;

// 🔹 String Enum (recommended — more readable)
enum UserRole {
  Admin   = 'ADMIN',
  Editor  = 'EDITOR',
  Viewer  = 'VIEWER',
}

function checkAccess(role: UserRole): boolean {
  return role === UserRole.Admin || role === UserRole.Editor;
}

// 🔹 Const Enum (compiled away — most efficient)
const enum HttpStatus {
  OK                  = 200,
  Created             = 201,
  BadRequest          = 400,
  Unauthorized        = 401,
  NotFound            = 404,
  InternalServerError = 500,
}

const response: HttpStatus = HttpStatus.OK;
```

---

## 🏛️ Classes

```typescript
// 🔹 Full-featured TypeScript class
abstract class Animal {
  constructor(
    protected name: string,  // 'protected' — accessible in subclasses
    private age: number,      // 'private'   — only within this class
    public species: string    // 'public'    — accessible everywhere
  ) {}

  abstract makeSound(): string; // Must be implemented by subclasses

  getInfo(): string {
    return `🐾 ${this.name} (${this.species}), ${this.age} years old`;
  }
}

class Dog extends Animal {
  private tricks: string[] = [];

  constructor(name: string, age: number) {
    super(name, age, 'Canis lupus familiaris');
  }

  makeSound(): string { return '🐶 Woof!'; }

  learn(trick: string): void {
    this.tricks.push(trick);
    console.log(`✅ ${this.name} learned: ${trick}`);
  }

  get trickCount(): number { return this.tricks.length; } // Getter

  static create(name: string, age: number): Dog {
    return new Dog(name, age);
  }
}

const dog = Dog.create('Buddy', 3);
dog.learn('sit');
console.log(dog.getInfo());     // 🐾 Buddy (Canis lupus familiaris), 3 years old
console.log(dog.makeSound());   // 🐶 Woof!
```

---

## 🧬 Generics

Generics let you write **reusable, type-safe** functions and classes.

```typescript
// 🔹 Generic function
function identity<T>(value: T): T {
  return value;
}

// 🔹 Generic with constraints
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}
const user = { name: 'Alice', age: 25 };
getProperty(user, 'name');  // ✅ 'Alice'
getProperty(user, 'phone'); // ❌ Compile error: 'phone' doesn't exist

// 🔹 Generic interface
interface ApiResponse<T> {
  data: T;
  status: number;
  message: string;
  timestamp: Date;
}

type UsersResponse = ApiResponse<User[]>;
type ProductResponse = ApiResponse<Product>;

// 🔹 Generic class
class Stack<T> {
  private items: T[] = [];

  push(item: T): void  { this.items.push(item); }
  pop(): T | undefined { return this.items.pop(); }
  peek(): T | undefined { return this.items[this.items.length - 1]; }
  get size(): number    { return this.items.length; }
  isEmpty(): boolean    { return this.items.length === 0; }
}

const numberStack = new Stack<number>();
numberStack.push(1);
numberStack.push(2);
console.log(numberStack.pop()); // 2

// 🔹 Generic with default
interface PaginatedResult<T, TExtra = {}> {
  items: T[];
  total: number;
  page: number;
  extra?: TExtra;
}
```

---

## 🔀 Union & Intersection Types

```typescript
// 🔹 Union Types — one of these types
type StringOrNumber = string | number;
type Response = SuccessResponse | ErrorResponse | LoadingState;

// Discriminated Unions — the most powerful pattern
type Shape =
  | { kind: 'circle';    radius: number }
  | { kind: 'rectangle'; width: number; height: number }
  | { kind: 'triangle';  base: number;  height: number };

function getArea(shape: Shape): number {
  switch (shape.kind) {
    case 'circle':    return Math.PI * shape.radius ** 2;
    case 'rectangle': return shape.width * shape.height;
    case 'triangle':  return 0.5 * shape.base * shape.height;
  }
}

// 🔹 Intersection Types — all of these types combined
type WithId   = { id: number };
type WithName = { name: string };
type WithRole = { role: string };

type StaffMember = WithId & WithName & WithRole;

const staff: StaffMember = { id: 1, name: 'Alice', role: 'engineer' };
```

---

## 🔍 Type Narrowing & Guards

```typescript
// 🔹 typeof guard
function formatInput(value: string | number | boolean): string {
  if (typeof value === 'string') return value.toUpperCase();
  if (typeof value === 'number') return value.toFixed(2);
  return value ? '✅ True' : '❌ False';
}

// 🔹 instanceof guard
function processError(error: unknown): string {
  if (error instanceof Error) return error.message;
  if (typeof error === 'string') return error;
  return 'An unknown error occurred';
}

// 🔹 'in' operator guard
interface Cat { meow(): void }
interface Dog { bark(): void }

function makeNoise(animal: Cat | Dog): void {
  if ('meow' in animal) animal.meow(); // 😸 Cat
  else animal.bark();                   // 🐶 Dog
}

// 🔹 Custom Type Guard
function isUser(value: unknown): value is User {
  return (
    typeof value === 'object' &&
    value !== null &&
    'id' in value &&
    'email' in value
  );
}

// 🔹 Assertion functions
function assertDefined<T>(val: T | null | undefined, msg: string): asserts val is T {
  if (val == null) throw new Error(msg);
}
```

---

## 🛠️ Utility Types

TypeScript provides powerful built-in utility types:

```typescript
interface User {
  id: number;
  name: string;
  email: string;
  password: string;
  role: 'admin' | 'user';
  createdAt: Date;
}

// 🔹 Partial<T> — all properties optional
type UpdateUserDto = Partial<User>;    // { id?: number; name?: string; ... }

// 🔹 Required<T> — all properties required
type RequiredUser = Required<Partial<User>>;

// 🔹 Pick<T, K> — select specific properties
type PublicUser = Pick<User, 'id' | 'name' | 'role'>;

// 🔹 Omit<T, K> — exclude specific properties
type SafeUser = Omit<User, 'password'>;
type CreateUserDto = Omit<User, 'id' | 'createdAt'>;

// 🔹 Readonly<T> — all properties read-only
type ImmutableUser = Readonly<User>;

// 🔹 Record<K, V> — object type with specific keys and values
type RolePermissions = Record<User['role'], string[]>;
const perms: RolePermissions = {
  admin: ['read', 'write', 'delete'],
  user:  ['read'],
};

// 🔹 ReturnType<T> — extract return type of a function
function getUser() { return { id: 1, name: 'Alice' }; }
type UserType = ReturnType<typeof getUser>; // { id: number; name: string }

// 🔹 Parameters<T> — extract parameter types
type FetchParams = Parameters<typeof fetch>; // [input: RequestInfo, init?: RequestInit]

// 🔹 Exclude & Extract
type AdminOrUser = 'admin' | 'user' | 'guest';
type NotGuest = Exclude<AdminOrUser, 'guest'>; // 'admin' | 'user'
type OnlyAdmin = Extract<AdminOrUser, 'admin'>; // 'admin'

// 🔹 NonNullable<T>
type SafeString = NonNullable<string | null | undefined>; // string
```

---

## ⚙️ TypeScript Configuration

```json
// tsconfig.json — Recommended strict configuration
{
  "compilerOptions": {
    "target":           "ES2022",
    "module":           "ESNext",
    "moduleResolution": "bundler",
    "lib":              ["ES2022", "DOM", "DOM.Iterable"],
    "outDir":           "./dist",
    "rootDir":          "./src",

    // 🛡️ Strictness
    "strict":                      true,   // Enables all strict checks
    "noImplicitAny":               true,   // No implicit 'any' type
    "strictNullChecks":            true,   // null/undefined handled explicitly
    "strictFunctionTypes":         true,
    "noUncheckedIndexedAccess":    true,   // Array access might be undefined

    // ✅ Additional checks
    "noUnusedLocals":              true,
    "noUnusedParameters":          true,
    "noImplicitReturns":           true,
    "noFallthroughCasesInSwitch":  true,

    // 🚀 Module features
    "esModuleInterop":             true,
    "allowSyntheticDefaultImports": true,
    "resolveJsonModule":           true,
    "skipLibCheck":                true,

    // 🗺️ Path aliases
    "baseUrl":                     ".",
    "paths": {
      "@/*":         ["./src/*"],
      "@components/*": ["./src/components/*"]
    },

    // 🎁 Extras
    "emitDecoratorMetadata":       true,
    "experimentalDecorators":      true,
    "declaration":                 true,   // Generate .d.ts files
    "sourceMap":                   true    // Generate source maps
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist", "**/*.spec.ts"]
}
```

---

## ⚛️ TypeScript with React

```typescript
// Props with TypeScript
interface ButtonProps {
  label: string;
  variant?: 'primary' | 'secondary' | 'danger';
  size?: 'sm' | 'md' | 'lg';
  onClick?: (e: React.MouseEvent<HTMLButtonElement>) => void;
  disabled?: boolean;
  children?: React.ReactNode;
}

const Button: React.FC<ButtonProps> = ({
  label,
  variant = 'primary',
  size = 'md',
  onClick,
  disabled = false,
}) => (
  <button
    className={`btn btn-${variant} btn-${size}`}
    onClick={onClick}
    disabled={disabled}
  >
    {label}
  </button>
);

// useState with TypeScript
const [user, setUser] = useState<User | null>(null);
const [items, setItems] = useState<string[]>([]);

// useRef with TypeScript
const inputRef = useRef<HTMLInputElement>(null);

// Custom hook with types
function useFetch<T>(url: string): {
  data: T | null;
  loading: boolean;
  error: string | null;
} {
  const [data, setData] = useState<T | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    fetch(url)
      .then(r => r.json() as Promise<T>)
      .then(setData)
      .catch(e => setError(e.message))
      .finally(() => setLoading(false));
  }, [url]);

  return { data, loading, error };
}

// Usage
const { data: users, loading } = useFetch<User[]>('/api/users');
```

---

## ✅ Best Practices

| 🏆 Practice | 📖 Description |
|---|---|
| 🛡️ Enable strict mode | Use `"strict": true` in tsconfig — always |
| 🚫 Avoid `any` | Use `unknown` and narrow it instead |
| 📖 Prefer interfaces for objects | Easier to extend and implement |
| 🏷️ Use type aliases for unions | `type Status = 'active' \| 'inactive'` |
| 🔑 Readonly for immutability | Mark data that shouldn't change |
| 🧬 Generics over `any` | Write reusable type-safe code |
| 🗂️ Organize types | Put types in `types/` or colocate with files |
| 📦 Use utility types | Don't reinvent `Partial`, `Omit`, `Pick`, etc. |
| 🔍 Narrowing over assertion | Narrow types with guards, not `as` casts |
| 📝 JSDoc comments | Document complex types with comments |

---

## 📚 Learning Resources

- 🌐 [TypeScript Handbook](https://www.typescriptlang.org/docs/) — Official & comprehensive
- 🎮 [TypeScript Playground](https://www.typescriptlang.org/play) — Experiment online
- 🎓 [Total TypeScript](https://www.totaltypescript.com) — Matt Pocock's free tutorials
- 📺 YouTube: Matt Pocock, Fireship, Jack Herrington

---

> 💡 **Pro Tip:** Turn on `"strict": true` from day one. It catches the most bugs and prevents the bad habits that make TypeScript feel like overhead instead of a superpower.

> 🚀 **Next Steps:** Once you understand the type system, explore advanced patterns like conditional types, template literal types, and infer — they unlock incredibly powerful type-level programming.

---
*🔷 TypeScript — Write JavaScript. Ship confidence.*
