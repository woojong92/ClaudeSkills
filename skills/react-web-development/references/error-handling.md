# Error Handling and Loading States

## Table of Contents

- [ErrorBoundary Pattern](#errorboundary-pattern)
- [Suspense for Data Fetching](#suspense-for-data-fetching)
- [Integration Patterns](#integration-patterns)
- [Best Practices](#best-practices)

## ErrorBoundary Pattern

ErrorBoundary catches React component errors and displays fallback UI.

### Basic ErrorBoundary

```typescript
// src/components/ErrorBoundary.tsx
import { Component, ReactNode } from "react";

interface Props {
  children: ReactNode;
  fallback?: ReactNode;
  onError?: (error: Error, errorInfo: React.ErrorInfo) => void;
}

interface State {
  hasError: boolean;
  error: Error | null;
}

export class ErrorBoundary extends Component<Props, State> {
  constructor(props: Props) {
    super(props);
    this.state = { hasError: false, error: null };
  }

  static getDerivedStateFromError(error: Error): State {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, errorInfo: React.ErrorInfo) {
    console.error("ErrorBoundary caught:", error, errorInfo);
    this.props.onError?.(error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return (
        this.props.fallback || (
          <div className="error-boundary">
            <h2>Something went wrong</h2>
            <p>{this.state.error?.message}</p>
            <button
              onClick={() => this.setState({ hasError: false, error: null })}
            >
              Try again
            </button>
          </div>
        )
      );
    }

    return this.props.children;
  }
}
```

### Usage

```typescript
// Wrap your app or specific components
import { ErrorBoundary } from "./components/ErrorBoundary";

function App() {
  return (
    <ErrorBoundary fallback={<ErrorFallback />}>
      <Router />
    </ErrorBoundary>
  );
}

// Or wrap specific routes
function UsersPage() {
  return (
    <ErrorBoundary fallback={<div>Failed to load users</div>}>
      <UsersList />
    </ErrorBoundary>
  );
}
```

### Enhanced ErrorBoundary with Logging

```typescript
// src/components/ErrorBoundary.tsx
import { Component, ReactNode } from "react";

interface Props {
  children: ReactNode;
  fallback?: (error: Error, retry: () => void) => ReactNode;
  onReset?: () => void;
  logError?: (error: Error, errorInfo: React.ErrorInfo) => void;
}

interface State {
  hasError: boolean;
  error: Error | null;
}

export class ErrorBoundary extends Component<Props, State> {
  constructor(props: Props) {
    super(props);
    this.state = { hasError: false, error: null };
  }

  static getDerivedStateFromError(error: Error): State {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, errorInfo: React.ErrorInfo) {
    // Log to error reporting service
    this.props.logError?.(error, errorInfo);

    // Example: Send to Sentry, LogRocket, etc.
    // Sentry.captureException(error, { contexts: { react: errorInfo } });
  }

  resetError = () => {
    this.setState({ hasError: false, error: null });
    this.props.onReset?.();
  };

  render() {
    if (this.state.hasError && this.state.error) {
      if (this.props.fallback) {
        return this.props.fallback(this.state.error, this.resetError);
      }

      return (
        <div className="error-boundary">
          <h2>Oops! Something went wrong</h2>
          <details>
            <summary>Error details</summary>
            <pre>{this.state.error.message}</pre>
          </details>
          <button onClick={this.resetError}>Try again</button>
        </div>
      );
    }

    return this.props.children;
  }
}
```

## Suspense for Data Fetching

Suspense handles loading states declaratively while components wait for data.

### Basic Suspense

```typescript
import { Suspense } from "react";
import { UserProfile } from "./UserProfile";

function App() {
  return (
    <Suspense fallback={<LoadingSpinner />}>
      <UserProfile userId={1} />
    </Suspense>
  );
}
```

### Suspense with React Query

React Query supports Suspense mode:

```typescript
// src/hooks/useUsers.ts
import { useSuspenseQuery } from "@tanstack/react-query";
import { usersApi } from "../api/endpoints/users";

export const useUsers = () => {
  return useSuspenseQuery({
    queryKey: ["users"],
    queryFn: async () => {
      const response = await usersApi.getAll();
      return response.data;
    },
  });
};
```

```typescript
// src/pages/UsersPage.tsx
import { Suspense } from "react";
import { useUsers } from "../hooks/useUsers";

function UsersList() {
  const { data: users } = useUsers(); // No loading state needed!

  return (
    <div>
      {users.map((user) => (
        <UserCard key={user.id} user={user} />
      ))}
    </div>
  );
}

export default function UsersPage() {
  return (
    <Suspense fallback={<UsersListSkeleton />}>
      <UsersList />
    </Suspense>
  );
}
```

### Nested Suspense Boundaries

```typescript
function DashboardPage() {
  return (
    <div className="dashboard">
      {/* Load header independently */}
      <Suspense fallback={<HeaderSkeleton />}>
        <DashboardHeader />
      </Suspense>

      <div className="dashboard-content">
        {/* Load sidebar independently */}
        <Suspense fallback={<SidebarSkeleton />}>
          <Sidebar />
        </Suspense>

        {/* Load main content independently */}
        <Suspense fallback={<ContentSkeleton />}>
          <MainContent />
        </Suspense>
      </div>
    </div>
  );
}
```

### Suspense with Router

```typescript
import { lazy, Suspense } from "react";
import { createBrowserRouter } from "react-router-dom";

// Lazy load pages
const DashboardPage = lazy(() => import("../pages/DashboardPage"));
const SettingsPage = lazy(() => import("../pages/SettingsPage"));

export const router = createBrowserRouter([
  {
    path: "/",
    element: <RootLayout />,
    children: [
      {
        path: "dashboard",
        element: (
          <Suspense fallback={<PageLoader />}>
            <DashboardPage />
          </Suspense>
        ),
      },
      {
        path: "settings",
        element: (
          <Suspense fallback={<PageLoader />}>
            <SettingsPage />
          </Suspense>
        ),
      },
    ],
  },
]);
```

## Integration Patterns

### ErrorBoundary + Suspense

Combine both for comprehensive error and loading handling:

```typescript
import { Suspense } from "react";
import { ErrorBoundary } from "./components/ErrorBoundary";

function App() {
  return (
    <ErrorBoundary
      fallback={(error, retry) => (
        <ErrorFallback error={error} onRetry={retry} />
      )}
    >
      <Suspense fallback={<AppLoadingScreen />}>
        <Router />
      </Suspense>
    </ErrorBoundary>
  );
}
```

### Per-Route Error Boundaries

```typescript
function ProtectedRoute({ children }: { children: ReactNode }) {
  const isAuthenticated = useAuthStore((state) => state.isAuthenticated);

  if (!isAuthenticated) {
    return <Navigate to="/login" replace />;
  }

  return (
    <ErrorBoundary fallback={<RouteErrorFallback />}>
      <Suspense fallback={<RouteLoader />}>{children}</Suspense>
    </ErrorBoundary>
  );
}
```

### Query Error Handling

```typescript
// Enable React Query's Suspense mode
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      suspense: true, // Enable Suspense
      useErrorBoundary: true, // Throw errors to ErrorBoundary
    },
  },
});

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <ErrorBoundary>
        <Suspense fallback={<Loading />}>
          <Router />
        </Suspense>
      </ErrorBoundary>
    </QueryClientProvider>
  );
}
```

### Granular Error Boundaries

```typescript
function DataPage() {
  return (
    <div className="page">
      {/* Critical data - block entire page on error */}
      <ErrorBoundary fallback={<PageError />}>
        <Suspense fallback={<HeaderSkeleton />}>
          <PageHeader />
        </Suspense>
      </ErrorBoundary>

      {/* Non-critical data - show partial error */}
      <ErrorBoundary fallback={<WidgetError />}>
        <Suspense fallback={<WidgetSkeleton />}>
          <StatsWidget />
        </Suspense>
      </ErrorBoundary>

      {/* Another independent section */}
      <ErrorBoundary fallback={<ChartError />}>
        <Suspense fallback={<ChartSkeleton />}>
          <Chart />
        </Suspense>
      </ErrorBoundary>
    </div>
  );
}
```

## Loading Skeletons

### Skeleton Component

```typescript
// src/components/Skeleton.tsx
interface SkeletonProps {
  width?: string | number;
  height?: string | number;
  className?: string;
}

export function Skeleton({ width, height, className = "" }: SkeletonProps) {
  return <div className={`skeleton ${className}`} style={{ width, height }} />;
}
```

```css
/* src/components/Skeleton.css */
.skeleton {
  background: linear-gradient(
    90deg,
    var(--skeleton-base) 25%,
    var(--skeleton-shine) 50%,
    var(--skeleton-base) 75%
  );
  background-size: 200% 100%;
  animation: shimmer 1.5s infinite;
  border-radius: var(--radius-md);
}

@keyframes shimmer {
  0% {
    background-position: 200% 0;
  }
  100% {
    background-position: -200% 0;
  }
}

:root {
  --skeleton-base: #e0e0e0;
  --skeleton-shine: #f0f0f0;
}

[data-theme="dark"] {
  --skeleton-base: #2a2a2a;
  --skeleton-shine: #3a3a3a;
}
```

### Page Skeleton

```typescript
// src/components/skeletons/UsersPageSkeleton.tsx
import { Skeleton } from "../Skeleton";

export function UsersPageSkeleton() {
  return (
    <div className="users-page">
      <div className="users-header">
        <Skeleton width={200} height={40} />
        <Skeleton width={120} height={40} />
      </div>
      <div className="users-grid">
        {Array.from({ length: 6 }).map((_, i) => (
          <div key={i} className="user-card">
            <Skeleton width="100%" height={24} />
            <Skeleton width="80%" height={16} />
            <Skeleton width="60%" height={16} />
          </div>
        ))}
      </div>
    </div>
  );
}
```

## Best Practices

### Error Boundaries

#### ✅ Do:

- Place ErrorBoundary at route level
- Provide retry mechanism
- Log errors to monitoring service
- Use multiple boundaries for granular handling
- Show user-friendly error messages
- Include error details in development mode

#### ❌ Don't:

- Rely on a single global ErrorBoundary
- Catch errors in event handlers (use try-catch)
- Ignore error logging
- Show technical stack traces to users
- Forget to test error scenarios

### Suspense

#### ✅ Do:

- Use Suspense with React Query's `useSuspenseQuery`
- Create meaningful loading skeletons
- Use nested Suspense for independent sections
- Lazy load route components
- Enable Suspense mode in React Query config
- Combine with ErrorBoundary

#### ❌ Don't:

- Use Suspense without ErrorBoundary
- Create too many nested Suspense boundaries
- Use generic spinners everywhere
- Forget about Suspense in nested routes
- Mix loading states (Suspense + manual isLoading)

### General

#### ✅ Do:

- Test error scenarios thoroughly
- Provide meaningful fallback UI
- Use skeleton screens for better UX
- Monitor error rates in production
- Handle network errors gracefully
- Reset state on retry

#### ❌ Don't:

- Ignore error boundaries
- Show blank screens on errors
- Forget to handle offline scenarios
- Skip error monitoring setup
- Use alerts for error messages
- Crash the entire app on errors

## Example: Complete Setup

```typescript
// src/main.tsx
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { ErrorBoundary } from "./components/ErrorBoundary";
import { Suspense } from "react";
import App from "./App";
import { AppLoadingScreen } from "./components/AppLoadingScreen";
import { AppErrorScreen } from "./components/AppErrorScreen";

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      suspense: true,
      useErrorBoundary: true,
      staleTime: 5 * 60 * 1000,
      retry: 1,
    },
    mutations: {
      useErrorBoundary: true,
    },
  },
});

function logError(error: Error, errorInfo: React.ErrorInfo) {
  // Send to error tracking service
  console.error("Application error:", error, errorInfo);
}

ReactDOM.createRoot(document.getElementById("root")!).render(
  <React.StrictMode>
    <ErrorBoundary
      fallback={(error, retry) => (
        <AppErrorScreen error={error} onRetry={retry} />
      )}
      logError={logError}
    >
      <QueryClientProvider client={queryClient}>
        <Suspense fallback={<AppLoadingScreen />}>
          <App />
        </Suspense>
      </QueryClientProvider>
    </ErrorBoundary>
  </React.StrictMode>
);
```
