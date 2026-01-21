# Lesson 1.1: Project Setup and TypeScript Configuration - Reference Guide

**Estimated Reading Time**: 12 minutes
**Difficulty**: Beginner
**Prerequisites**: Basic understanding of Node.js and npm

---

## Table of Contents

1. [Learning Objectives](#learning-objectives)
2. [Why TypeScript and Strict Mode](#why-typescript-and-strict-mode)
3. [Git Repository Setup](#git-repository-setup)
4. [Monorepo Architecture](#monorepo-architecture)
5. [TypeScript Configuration Deep Dive](#typescript-configuration-deep-dive)
6. [Common Pitfalls](#common-pitfalls)
7. [Additional Resources](#additional-resources)

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Initialize a Git repository with proper .gitignore configuration
- Set up a monorepo structure for full-stack development
- Configure TypeScript with strict mode for maximum type safety
- Understand the trade-offs between strict and lenient TypeScript settings
- Compile TypeScript code and understand the compilation process

---

## Why TypeScript and Strict Mode

### The Case for TypeScript

JavaScript's dynamic typing provides flexibility but sacrifices safety. Common runtime errors include:

```javascript
// JavaScript - fails at runtime
function calculateTotal(price, quantity) {
  return price * quantity;
}

calculateTotal("10", 5); // Returns "1010101010" (string concatenation!)
calculateTotal(10); // Returns NaN (undefined * 10)
```

TypeScript catches these errors at compile time:

```typescript
// TypeScript - fails at compile time
function calculateTotal(price: number, quantity: number): number {
  return price * quantity;
}

calculateTotal("10", 5); // ERROR: Argument of type 'string' is not assignable to parameter of type 'number'
calculateTotal(10); // ERROR: Expected 2 arguments, but got 1
```

### Why Strict Mode Matters

TaskFlow learned this lesson the hard way. In 2022, a production bug caused by `undefined` handling cost the company $50K in refunds and damaged customer trust.

**The bug**:
```typescript
// Without strictNullChecks
interface User {
  name: string;
  email: string;
}

function sendEmail(user: User) {
  return sendToServer(user.email.toLowerCase()); // Crashes if email is undefined!
}
```

**With strict mode**:
```typescript
// With strictNullChecks enabled
interface User {
  name: string;
  email: string | undefined; // Compiler forces you to acknowledge undefined possibility
}

function sendEmail(user: User) {
  if (!user.email) {
    throw new Error('Email is required');
  }
  return sendToServer(user.email.toLowerCase()); // Safe!
}
```

---

## Git Repository Setup

### Why .gitignore Matters

The .gitignore file prevents sensitive and unnecessary files from being committed:

**Security**: `.env` files contain secrets (API keys, database passwords)
**Size**: `node_modules/` can be 100+ MB and is reconstructed via `npm install`
**Cleanliness**: Build artifacts (`dist/`, `build/`) are generated from source

**Example .gitignore**:
```gitignore
# Dependencies
node_modules/

# Build outputs
dist/
build/

# Environment variables (contains secrets!)
.env
.env.local
.env.production

# Logs
*.log
npm-debug.log*

# OS files
.DS_Store
Thumbs.db

# IDE files
.vscode/
.idea/
*.swp
```

### Best Practices

1. **Add .gitignore before first commit**: Once files are committed, they're in history forever
2. **Never commit secrets**: Use environment variables and secret managers
3. **Don't commit build artifacts**: They can be regenerated and create merge conflicts

---

## Monorepo Architecture

### Why Monorepo?

TaskFlow chose a monorepo for several reasons:

**Pros**:
- **Atomic changes**: Update API and frontend in one commit
- **Code sharing**: Shared types ensure frontend/backend stay in sync
- **Consistent tooling**: One ESLint config, one TypeScript version
- **Simplified dependencies**: No version mismatches between packages

**Cons**:
- **Slower installs**: All dependencies install together
- **Larger repository**: More code to clone
- **Build complexity**: Need to build multiple packages

### Directory Structure

```
taskflow-backend/
├── backend/                 # Node.js/Express API
│   ├── src/                 # Source code
│   │   ├── routes/          # API endpoints
│   │   ├── services/        # Business logic
│   │   ├── middleware/      # Express middleware
│   │   └── index.ts         # Entry point
│   ├── tests/               # Test files
│   ├── tsconfig.json        # TypeScript config
│   └── package.json         # Backend dependencies
│
├── frontend/                # React application
│   ├── src/                 # React components
│   │   ├── components/      # Reusable components
│   │   ├── pages/           # Page components
│   │   ├── hooks/           # Custom React hooks
│   │   └── App.tsx          # Root component
│   ├── public/              # Static assets
│   ├── tsconfig.json        # TypeScript config
│   └── package.json         # Frontend dependencies
│
├── shared/                  # Shared code
│   └── types/               # TypeScript type definitions
│       ├── api.types.ts     # API request/response types
│       ├── user.types.ts    # User-related types
│       └── task.types.ts    # Task-related types
│
├── .gitignore               # Git exclusions
├── package.json             # Root package (shared dev dependencies)
└── README.md                # Project documentation
```

### Shared Types Example

```typescript
// shared/types/task.types.ts
export enum TaskStatus {
  TODO = 'TODO',
  IN_PROGRESS = 'IN_PROGRESS',
  DONE = 'DONE',
}

export interface Task {
  id: string;
  title: string;
  status: TaskStatus;
  assigneeId: string | null;
  createdAt: Date;
}

// Backend uses this type
// backend/src/services/task.service.ts
import { Task, TaskStatus } from '../../../shared/types/task.types';

function createTask(title: string): Task {
  return {
    id: generateId(),
    title,
    status: TaskStatus.TODO,
    assigneeId: null,
    createdAt: new Date(),
  };
}

// Frontend uses the same type - guaranteed compatibility!
// frontend/src/components/TaskCard.tsx
import { Task } from '../../../shared/types/task.types';

function TaskCard({ task }: { task: Task }) {
  return <div>{task.title}</div>;
}
```

---

## TypeScript Configuration Deep Dive

### Essential Compiler Options

#### `strict: true`
Enables all strict type-checking options. Equivalent to:
- `noImplicitAny`
- `noImplicitThis`
- `alwaysStrict`
- `strictBindCallApply`
- `strictNullChecks`
- `strictFunctionTypes`
- `strictPropertyInitialization`

**Why use it**: Catches entire categories of bugs. The pain of adding types is less than debugging production issues.

#### `noImplicitAny: true`
```typescript
// ❌ Without this flag
function log(message) { // Implicitly 'any'
  console.log(message);
}

// ✅ With this flag
function log(message: string) { // Must specify type
  console.log(message);
}
```

#### `strictNullChecks: true`
```typescript
// ❌ Without this flag
function getLength(str: string) {
  return str.length; // Runtime error if str is null!
}

// ✅ With this flag
function getLength(str: string | null) {
  if (str === null) {
    return 0;
  }
  return str.length; // TypeScript knows str is not null here
}
```

#### `noUnusedLocals: true` and `noUnusedParameters: true`
```typescript
// ❌ Catches dead code
function calculate(a: number, b: number, c: number) {
  const result = a + b; // 'c' is unused - probably a bug!
  return result;
}

// ✅ Prefix with _ if intentionally unused
function handler(_req: Request, res: Response) {
  res.json({ status: 'ok' }); // _req indicates "intentionally not used"
}
```

#### `noImplicitReturns: true`
```typescript
// ❌ Without this flag
function getStatus(code: number): string {
  if (code === 200) {
    return 'OK';
  }
  if (code === 404) {
    return 'Not Found';
  }
  // What happens with code 500? Implicitly returns undefined!
}

// ✅ With this flag
function getStatus(code: number): string {
  if (code === 200) {
    return 'OK';
  }
  if (code === 404) {
    return 'Not Found';
  }
  return 'Unknown'; // Compiler forces you to handle all cases
}
```

### Module Resolution

```json
{
  "compilerOptions": {
    "module": "commonjs",        // Output format (Node.js uses CommonJS)
    "moduleResolution": "node",  // How to find modules (node_modules, etc.)
    "esModuleInterop": true,     // Compatibility between CommonJS and ES modules
    "resolveJsonModule": true    // Allow importing .json files
  }
}
```

### Paths and Aliases

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/types": ["../shared/types"],
      "@/utils": ["./src/utils"]
    }
  }
}
```

**Enables cleaner imports**:
```typescript
// Without aliases
import { Task } from '../../../shared/types/task.types';

// With aliases
import { Task } from '@/types/task.types';
```

---

## Common Pitfalls

### 1. Disabling Strict Checks to "Fix" Errors

**❌ Bad Approach**:
```typescript
// Turning off strict mode when you encounter errors
{
  "compilerOptions": {
    "strict": false, // DON'T DO THIS!
    "noImplicitAny": false
  }
}
```

**✅ Good Approach**:
Fix the underlying type issues. If truly stuck, use targeted `@ts-ignore` comments (sparingly):
```typescript
// @ts-ignore - TODO: Fix this type after backend API is updated
const result = legacyFunction(data);
```

### 2. Forgetting to Add .env to .gitignore

**Consequence**: Secrets leaked to GitHub, potentially exposing database credentials or API keys.

**Solution**: Always add .env files to .gitignore BEFORE committing anything.

### 3. Not Understanding `any` vs `unknown`

```typescript
// ❌ 'any' disables type checking
function process(data: any) {
  return data.value.toLowerCase(); // No error, but crashes if data.value is undefined
}

// ✅ 'unknown' requires type checking
function process(data: unknown) {
  if (typeof data === 'object' && data !== null && 'value' in data) {
    const typedData = data as { value: string };
    return typedData.value.toLowerCase();
  }
  throw new Error('Invalid data');
}
```

### 4. Circular Dependencies in Shared Types

```typescript
// ❌ Circular dependency
// user.types.ts
import { Task } from './task.types';
export interface User {
  tasks: Task[];
}

// task.types.ts
import { User } from './user.types';
export interface Task {
  assignee: User; // Circular!
}

// ✅ Solution: Use IDs instead of full objects
// task.types.ts
export interface Task {
  assigneeId: string; // Reference by ID, not full object
}
```

---

## Additional Resources

### Official Documentation
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html) - Official TypeScript guide
- [TSConfig Reference](https://www.typescriptlang.org/tsconfig) - Every compiler option explained
- [TypeScript Deep Dive](https://basarat.gitbook.io/typescript/) - Free comprehensive guide

### Articles
- [TypeScript Strict Mode Explained](https://www.typescriptlang.org/docs/handbook/2/basic-types.html#strictness) - Why strict mode matters
- [Monorepo Best Practices](https://monorepo.tools/) - Comparison of monorepo tools
- [Git Best Practices](https://www.conventionalcommits.org/) - Conventional commit messages

### TaskFlow-Specific
- Review `/company-context/COMPANY.md` to understand why TaskFlow chose TypeScript
- Check `PERSONAS.md` to see Marcus's background and teaching style
- Read `PRODUCT.md` to understand the product you're building

---

## Key Takeaways

✅ **TypeScript strict mode catches bugs at compile time, not runtime**
✅ **Monorepo architecture enables code sharing and atomic changes**
✅ **Proper .gitignore prevents security incidents and keeps repositories clean**
✅ **Every compiler option has a purpose - understand before disabling**
✅ **Type safety is worth the initial friction - it pays off in production**

---

## Next Lesson

In **Lesson 1.2: Monorepo Organization Best Practices**, you'll learn:
- How to set up path aliases for cleaner imports
- Creating shared type definitions that both frontend and backend use
- Configuring ESLint and Prettier for automated code quality
- Setting up nodemon for development auto-reload

**Ready to continue?** Type `/start-1-2` in the CLI.

---

*This reference guide is part of the TaskFlow TypeScript Full-Stack Course.*
