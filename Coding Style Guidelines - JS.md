# Coding Style Guidelines - JavaScript & TypeScript

## Table of Contents
- [JavaScript Guidelines](#javascript-guidelines)
- [TypeScript Guidelines](#typescript-guidelines)
- [General Best Practices](#general-best-practices)
- [Tools & Resources](#tools--resources)

---

## JavaScript Guidelines

### 1. Naming Conventions

#### Variables and Functions
- Use **camelCase** for variables and functions
```javascript
const userName = 'John';
function calculateTotal(items) { }
```

#### Constants
- Use **UPPER_SNAKE_CASE** for constants
```javascript
const MAX_RETRY_COUNT = 3;
const API_BASE_URL = 'https://api.example.com';
```

#### Classes
- Use **PascalCase** for class names
```javascript
class UserProfile { }
class DataProcessor { }
```

### 2. Code Structure

#### Indentation & Formatting
- **2 spaces** for indentation (no tabs)
- **100-120 characters** max line length
- **Always use semicolons** at end of statements
- Prefer **single quotes** for strings
- Use **template literals** for interpolation

```javascript
const name = 'Alice';
const greeting = `Hello, ${name}!`;
```

#### Spacing
```javascript
// Object literals with proper spacing
const person = {
  name: 'John',
  age: 30,
  greet() {
    console.log(`Hello, I'm ${this.name}`);
  }
};
```

### 3. Functions

#### Arrow Functions
- Use arrow functions for callbacks and short functions
```javascript
const numbers = [1, 2, 3];
const doubled = numbers.map(n => n * 2);
const sorted = numbers.sort((a, b) => a - b);
```

#### Function Declarations vs Expressions
```javascript
// Declaration - top-level functions
function processData(data) {
  return data.filter(item => item.active);
}

// Expression - callbacks
const multiply = (a, b) => a * b;
```

### 4. Objects and Arrays

#### Object Literals
```javascript
// Use shorthand property names
const name = 'John';
const age = 30;

const person = {
  name,  // instead of name: name
  age,
  greet() {  // instead of greet: function() { }
    return `Hello, ${this.name}`;
  }
};
```

#### Destructuring
```javascript
// Objects
const { firstName, lastName } = user;
const { name = 'Unknown' } = options;

// Arrays
const [first, second, ...rest] = array;
```

#### Spread Operator
```javascript
const newArray = [...oldArray, newItem];
const merged = { ...defaults, ...options };
```

### 5. Conditionals

#### Strict Equality
- Use **===** and **!==** (never == or !=)
```javascript
if (value === 42) { }
if (name !== '') { }
```

#### Guard Clauses
- Return early to avoid deep nesting
```javascript
function processUser(user) {
  if (!user) return null;
  if (!user.isActive) return null;
  
  // Process active user
  return user.data;
}
```

#### Ternary Operators
- Use for simple conditions only
```javascript
const status = isActive ? 'Active' : 'Inactive';
```

### 6. Async Operations

#### Async/Await (Preferred)
```javascript
async function loadData() {
  try {
    const data = await fetchData();
    return processData(data);
  } catch (error) {
    console.error('Failed to load data:', error);
    throw new Error('Load operation failed');
  }
}
```

#### Promise Chains
```javascript
fetchData()
  .then(data => processData(data))
  .catch(error => handleError(error));
```

### 7. Comments

#### When to Comment
- Explain complex logic and "why" decisions
- Document non-obvious workarounds
- Highlight important constraints

```javascript
// Calculate with fiscal year offset (business requirement)
const adjustedDate = new Date(date.getTime() + FISCAL_OFFSET);

// Retry mechanism for network resilience
for (let i = 0; i < MAX_RETRIES; i++) {
  try {
    return await fetchData();
  } catch (error) {
    if (i === MAX_RETRIES - 1) throw error;
    await delay(BACKOFF_MS * i);
  }
}
```

#### JSDoc for Public Functions
```javascript
/**
 * Calculates total price with tax
 * @param {number} subtotal - The subtotal before tax
 * @param {number} taxRate - Tax rate (e.g., 0.08 for 8%)
 * @returns {number} The total price including tax
 */
function calculateTotal(subtotal, taxRate) {
  return subtotal * (1 + taxRate);
}
```

### 8. Error Handling

```javascript
try {
  const result = riskyOperation();
  return result;
} catch (error) {
  console.error('Operation failed:', error);
  throw new Error('Failed to process operation');
}
```

---

## TypeScript Guidelines

### 1. Naming Conventions

Follows JavaScript conventions, plus:

#### Interfaces
- Use **PascalCase** (avoid 'I' prefix)
```typescript
interface UserProfile { }
interface ApiResponse<T> { }
```

#### Type Aliases
- Use **PascalCase**
```typescript
type UserId = string;
type Status = 'pending' | 'approved' | 'rejected';
```

#### Enums
- Use **PascalCase** for enum and members
```typescript
enum UserRole {
  Admin,
  Editor,
  Viewer
}
```

### 2. Type Annotations

#### Be Explicit
- Function parameters should always have types
- Function return types should be explicit
- Infer types only for obvious assignments

```typescript
// ✅ Good
function calculateArea(width: number, height: number): number {
  return width * height;
}

// ✅ Good - type is obvious
const count = 42;
const name = 'Alice';

// ❌ Bad - unclear
function process(data) { }
function getValue() { return user.id; }
```

#### Avoid `any`
- Use `unknown` if type is truly unknown
- Use proper type narrowing

```typescript
// ❌ Bad
function process(data: any) { }

// ✅ Good
function process(data: unknown) {
  if (typeof data === 'string') {
    console.log(data.toUpperCase());
  }
}
```

### 3. Interfaces vs Types

#### Use Interfaces For
- Object shapes
- Class contracts
- Declaration merging

```typescript
interface User {
  id: string;
  name: string;
  email: string;
}

interface Admin extends User {
  permissions: string[];
}
```

#### Use Type Aliases For
- Union types
- Primitive aliases
- Tuple types
- Mapped types

```typescript
type Status = 'pending' | 'approved' | 'rejected';
type Point = [number, number];
type Nullable<T> = T | null;
type ReadonlyUser = Readonly<User>;
```

### 4. Classes

#### Access Modifiers
```typescript
class UserService {
  private readonly apiUrl: string;
  protected cache: Map<string, User>;
  
  constructor(apiUrl: string) {
    this.apiUrl = apiUrl;
    this.cache = new Map();
  }
  
  public async getUser(id: string): Promise<User> {
    return this.fetchUser(id);
  }
  
  private async fetchUser(id: string): Promise<User> {
    // Implementation
  }
}
```

#### Parameter Properties
```typescript
class User {
  constructor(
    public readonly id: string,
    public name: string,
    private email: string
  ) {}
}
```

### 5. Utility Types

```typescript
// Partial - all properties optional
type PartialUser = Partial<User>;

// Pick - select specific properties
type UserPreview = Pick<User, 'id' | 'name'>;

// Omit - exclude specific properties
type UserWithoutEmail = Omit<User, 'email'>;

// Record - object with specific keys
type UserMap = Record<string, User>;

// ReturnType - extract return type
type Result = ReturnType<typeof fetchData>;
```

### 6. Generics

#### Basic Usage
```typescript
function identity<T>(arg: T): T {
  return arg;
}

function merge<TLeft, TRight>(left: TLeft, right: TRight) {
  return { ...left, ...right };
}
```

#### Generic Constraints
```typescript
interface HasId {
  id: string;
}

function findById<T extends HasId>(items: T[], id: string): T | undefined {
  return items.find(item => item.id === id);
}
```

### 7. Type Guards

```typescript
// typeof guard
function isString(value: unknown): value is string {
  return typeof value === 'string';
}

// instanceof guard
function isDate(value: unknown): value is Date {
  return value instanceof Date;
}

// Custom guard
function isUser(obj: unknown): obj is User {
  return typeof obj === 'object' && obj !== null && 'id' in obj;
}
```

### 8. Null Safety

#### Optional Chaining & Coalescing
```typescript
// Optional chaining
const userName = user?.profile?.name;

// Nullish coalescing
const displayName = userName ?? 'Anonymous';

// Non-null assertion (use sparingly)
const element = document.getElementById('app')!;
```

#### Strict Null Checks
Enable in `tsconfig.json`:
```json
{
  "compilerOptions": {
    "strictNullChecks": true
  }
}
```

### 9. Module Organization

```typescript
// Named exports (preferred)
export interface User { }
export class UserService { }
export function createUser() { }

// Default export (single primary export)
export default class Application { }
```

---

## General Best Practices

### 1. Code Organization
- Keep functions small and focused (Single Responsibility)
- Use meaningful names
- Group related code together
- Avoid nesting > 3-4 levels

### 2. Imports/Exports
- One default export per module
- Group imports: external, relative, aliases
```javascript
// External libraries
import React from 'react';
import { debounce } from 'lodash';

// Relative imports
import { UserService } from '../services/UserService';
import { format } from './utils';

// Aliases
import { useAuth } from '@hooks/useAuth';
```

### 3. Testing
- Write tests for business logic
- Use descriptive test names
- Follow AAA pattern (Arrange, Act, Assert)

```javascript
describe('calculateTotal', () => {
  it('should calculate total with tax correctly', () => {
    // Arrange
    const subtotal = 100;
    const taxRate = 0.08;
    
    // Act
    const result = calculateTotal(subtotal, taxRate);
    
    // Assert
    expect(result).toBe(108);
  });
});
```

### 4. Error Handling
- Provide meaningful error messages
- Log with context
- Don't swallow exceptions

```javascript
try {
  await saveUser(user);
} catch (error) {
  logger.error('Failed to save user', { userId: user.id, error });
  throw new Error(`Failed to save user ${user.id}`);
}
```

### 5. Performance
- Avoid premature optimization
- Use appropriate data structures
- Be mindful of memory

### 6. Security
- Validate all inputs
- Use parameterized queries
- Never store secrets in code
- Use environment variables

---

## Tools & Resources

### Essential Tools
- **ESLint** - Linting and code quality
- **Prettier** - Code formatting
- **TypeScript** - Static type checking
- **Jest** - Unit testing
- **Codecov** - Coverage tracking

### Configuration
- See `.eslintrc.json` for ESLint configuration
- See `.prettierrc` for code formatting

### Resources
- [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [ESLint Rules](https://eslint.org/docs/rules/)
- [Google JavaScript Style Guide](https://google.github.io/styleguide/javascriptguide.html)

---

*Last Updated: November 24, 2025*
