# TypeScript Patterns

## Table of Contents

- [TypeScript Configuration](#typescript-configuration)
- [Type Definitions](#type-definitions)
- [Component Props](#component-props)
- [API Types](#api-types)
- [Common Patterns](#common-patterns)

## TypeScript Configuration

Ensure `tsconfig.json` includes these essential settings:

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "useDefineForClassFields": true,
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "skipLibCheck": true,
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx",
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true,
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

## Type Definitions

### API Types

Define API response types (`src/types/api.ts`):

```typescript
export interface User {
  id: number;
  name: string;
  email: string;
  createdAt: string;
}

export interface PaginatedResponse<T> {
  data: T[];
  total: number;
  page: number;
  pageSize: number;
}

export interface ApiError {
  message: string;
  code: string;
  details?: Record<string, unknown>;
}
```

### Component State Types

```typescript
interface FormState {
  isSubmitting: boolean;
  errors: Record<string, string>;
  touched: Record<string, boolean>;
}

interface LoadingState {
  isLoading: boolean;
  error: Error | null;
  data: unknown | null;
}
```

## Component Props

### Button Component

```typescript
import { ButtonHTMLAttributes, ReactNode } from "react";

interface ButtonProps extends ButtonHTMLAttributes<HTMLButtonElement> {
  children: ReactNode;
  variant?: "primary" | "secondary" | "ghost";
  size?: "sm" | "md" | "lg";
  isLoading?: boolean;
}

export default function Button({
  children,
  variant = "primary",
  size = "md",
  isLoading = false,
  disabled,
  className = "",
  ...props
}: ButtonProps) {
  return (
    <button
      className={`btn btn--${variant} btn--${size} ${className}`}
      disabled={disabled || isLoading}
      {...props}
    >
      {isLoading ? <span className="spinner" /> : children}
    </button>
  );
}
```

### Input Component

```typescript
import { InputHTMLAttributes, forwardRef } from "react";

interface InputProps extends InputHTMLAttributes<HTMLInputElement> {
  label?: string;
  error?: string;
  helperText?: string;
}

const Input = forwardRef<HTMLInputElement, InputProps>(
  ({ label, error, helperText, className = "", ...props }, ref) => {
    return (
      <div className="input-wrapper">
        {label && <label>{label}</label>}
        <input
          ref={ref}
          className={`input ${error ? "input--error" : ""} ${className}`}
          {...props}
        />
        {error && <span className="error">{error}</span>}
        {helperText && <span className="helper">{helperText}</span>}
      </div>
    );
  }
);

export default Input;
```

### Generic Component Props

```typescript
interface BaseComponentProps {
  className?: string;
  children?: ReactNode;
}

interface CardProps extends BaseComponentProps {
  title: string;
  description?: string;
  onClick?: () => void;
}

interface ModalProps extends BaseComponentProps {
  isOpen: boolean;
  onClose: () => void;
  title?: string;
}
```

## API Types

### Request/Response Pattern

```typescript
// src/types/api.ts
export interface LoginRequest {
  email: string;
  password: string;
}

export interface LoginResponse {
  user: User;
  token: string;
  expiresAt: string;
}

export interface CreateUserRequest {
  name: string;
  email: string;
  password: string;
}

export interface UpdateUserRequest {
  name?: string;
  email?: string;
}
```

### API Client Types

```typescript
// src/api/client.ts
import { AxiosResponse } from "axios";

export type ApiResponse<T> = Promise<AxiosResponse<T>>;

export interface ApiClient {
  get<T>(url: string): ApiResponse<T>;
  post<T, D = unknown>(url: string, data?: D): ApiResponse<T>;
  put<T, D = unknown>(url: string, data?: D): ApiResponse<T>;
  patch<T, D = unknown>(url: string, data?: D): ApiResponse<T>;
  delete<T>(url: string): ApiResponse<T>;
}
```

## Common Patterns

### Discriminated Unions

```typescript
type LoadingState =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "success"; data: unknown }
  | { status: "error"; error: Error };

function handleState(state: LoadingState) {
  switch (state.status) {
    case "idle":
      return null;
    case "loading":
      return <Spinner />;
    case "success":
      return <Data data={state.data} />;
    case "error":
      return <Error error={state.error} />;
  }
}
```

### Utility Types

```typescript
// Make all properties optional
type Partial<User> = {
  id?: number;
  name?: string;
  email?: string;
};

// Pick specific properties
type UserPreview = Pick<User, "id" | "name">;

// Omit specific properties
type CreateUser = Omit<User, "id" | "createdAt">;

// Make properties readonly
type ReadonlyUser = Readonly<User>;
```

### Custom Utility Types

```typescript
// src/types/utils.ts
export type Nullable<T> = T | null;
export type Optional<T> = T | undefined;
export type ID = string | number;

export type DeepPartial<T> = {
  [P in keyof T]?: T[P] extends object ? DeepPartial<T[P]> : T[P];
};

export type ValueOf<T> = T[keyof T];
```

### Event Handlers

```typescript
import { ChangeEvent, FormEvent, MouseEvent } from "react";

interface FormComponentProps {
  onSubmit: (e: FormEvent<HTMLFormElement>) => void;
  onChange: (e: ChangeEvent<HTMLInputElement>) => void;
  onClick: (e: MouseEvent<HTMLButtonElement>) => void;
}

// With custom data
interface CustomEvent<T = unknown> {
  value: T;
  name?: string;
}

interface SelectProps {
  onChange: (event: CustomEvent<string>) => void;
}
```

### Async Function Types

```typescript
type AsyncFunction<T> = () => Promise<T>;

type MutationFn<TData, TVariables> = (variables: TVariables) => Promise<TData>;

// Example usage
const fetchUsers: AsyncFunction<User[]> = async () => {
  const response = await api.getUsers();
  return response.data;
};
```

## Best Practices

### ✅ Do:

- Use strict mode in TypeScript
- Define interfaces for all data structures
- Use type inference where obvious
- Leverage utility types (Pick, Omit, Partial)
- Use discriminated unions for state
- Add types for event handlers
- Export types alongside components

### ❌ Don't:

- Use `any` type - use `unknown` if needed
- Skip interface definitions for API responses
- Over-complicate types unnecessarily
- Forget to type component props
- Use `as` casting excessively
- Leave implicit `any` in parameters
