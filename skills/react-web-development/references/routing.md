# Routing with React Router

## Table of Contents

- [Router Setup](#router-setup)
- [Layout System](#layout-system)
- [Protected Routes](#protected-routes)
- [Navigation](#navigation)
- [Route Parameters](#route-parameters)

## Router Setup

### Basic Router Configuration

```typescript
// src/router/index.tsx
import { createBrowserRouter, Navigate } from "react-router-dom";
import RootLayout from "../layouts/RootLayout";
import HomePage from "../pages/HomePage";
import UsersPage from "../pages/UsersPage";
import UserDetailPage from "../pages/UserDetailPage";
import LoginPage from "../pages/LoginPage";
import NotFoundPage from "../pages/NotFoundPage";
import ProtectedRoute from "../components/ProtectedRoute";

export const router = createBrowserRouter([
  {
    path: "/",
    element: <RootLayout />,
    errorElement: <NotFoundPage />,
    children: [
      {
        index: true,
        element: <HomePage />,
      },
      {
        path: "login",
        element: <LoginPage />,
      },
      {
        path: "users",
        element: (
          <ProtectedRoute>
            <UsersPage />
          </ProtectedRoute>
        ),
      },
      {
        path: "users/:id",
        element: (
          <ProtectedRoute>
            <UserDetailPage />
          </ProtectedRoute>
        ),
      },
      {
        path: "*",
        element: <Navigate to="/" replace />,
      },
    ],
  },
]);
```

### App Integration

```typescript
// src/App.tsx
import { RouterProvider } from "react-router-dom";
import { router } from "./router";

function App() {
  return <RouterProvider router={router} />;
}

export default App;
```

## Layout System

### Root Layout with Outlet

```typescript
// src/layouts/RootLayout.tsx
import { Outlet } from "react-router-dom";
import Navbar from "../components/Navbar";
import "./RootLayout.css";

export default function RootLayout() {
  return (
    <div className="root-layout">
      <Navbar />
      <main className="main-content">
        <Outlet />
      </main>
    </div>
  );
}
```

### Nested Layouts

```typescript
// src/router/index.tsx
export const router = createBrowserRouter([
  {
    path: "/",
    element: <RootLayout />,
    children: [
      {
        path: "dashboard",
        element: <DashboardLayout />,
        children: [
          {
            index: true,
            element: <DashboardHome />,
          },
          {
            path: "analytics",
            element: <Analytics />,
          },
          {
            path: "settings",
            element: <Settings />,
          },
        ],
      },
    ],
  },
]);
```

## Protected Routes

### Protected Route Component

```typescript
// src/components/ProtectedRoute.tsx
import { Navigate, useLocation } from "react-router-dom";
import { useAuthStore } from "../store/useAuthStore";

interface ProtectedRouteProps {
  children: React.ReactNode;
  redirectTo?: string;
}

export default function ProtectedRoute({
  children,
  redirectTo = "/login",
}: ProtectedRouteProps) {
  const isAuthenticated = useAuthStore((state) => state.isAuthenticated);
  const location = useLocation();

  if (!isAuthenticated) {
    // Save current location to redirect after login
    return <Navigate to={redirectTo} state={{ from: location }} replace />;
  }

  return <>{children}</>;
}
```

### Role-Based Protection

```typescript
// src/components/RoleProtectedRoute.tsx
import { Navigate } from "react-router-dom";
import { useAuthStore } from "../store/useAuthStore";

interface RoleProtectedRouteProps {
  children: React.ReactNode;
  allowedRoles: string[];
}

export default function RoleProtectedRoute({
  children,
  allowedRoles,
}: RoleProtectedRouteProps) {
  const { isAuthenticated, user } = useAuthStore();

  if (!isAuthenticated) {
    return <Navigate to="/login" replace />;
  }

  if (!user?.role || !allowedRoles.includes(user.role)) {
    return <Navigate to="/unauthorized" replace />;
  }

  return <>{children}</>;
}
```

## Navigation

### Link Component

```typescript
import { Link } from "react-router-dom";

function Navbar() {
  return (
    <nav>
      <Link to="/">Home</Link>
      <Link to="/users">Users</Link>
      <Link to="/about">About</Link>
    </nav>
  );
}
```

### NavLink with Active State

```typescript
import { NavLink } from "react-router-dom";

function Sidebar() {
  return (
    <nav>
      <NavLink
        to="/dashboard"
        className={({ isActive }) =>
          isActive ? "nav-link active" : "nav-link"
        }
      >
        Dashboard
      </NavLink>
    </nav>
  );
}
```

### Programmatic Navigation

```typescript
import { useNavigate } from "react-router-dom";

function LoginPage() {
  const navigate = useNavigate();

  const handleLogin = async () => {
    await login();
    navigate("/dashboard");
    // Or with state
    navigate("/dashboard", { state: { message: "Login successful" } });
    // Or go back
    navigate(-1);
  };

  return <button onClick={handleLogin}>Login</button>;
}
```

## Route Parameters

### URL Parameters

```typescript
import { useParams } from "react-router-dom";

function UserDetailPage() {
  const { id } = useParams<{ id: string }>();

  const { data: user } = useUser(Number(id));

  return <div>{user?.name}</div>;
}
```

### Query Parameters

```typescript
import { useSearchParams } from "react-router-dom";

function SearchPage() {
  const [searchParams, setSearchParams] = useSearchParams();

  const query = searchParams.get("q");
  const page = searchParams.get("page") || "1";

  const updateSearch = (newQuery: string) => {
    setSearchParams({ q: newQuery, page: "1" });
  };

  return (
    <input value={query || ""} onChange={(e) => updateSearch(e.target.value)} />
  );
}
```

### Location State

```typescript
import { useLocation, useNavigate } from "react-router-dom";

// Redirect after login
function LoginPage() {
  const navigate = useNavigate();
  const location = useLocation();

  const from = location.state?.from?.pathname || "/";

  const handleLogin = async () => {
    await login();
    navigate(from, { replace: true });
  };

  return <form>...</form>;
}
```

## Advanced Patterns

### Lazy Loading Routes

```typescript
import { lazy, Suspense } from "react";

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
          <Suspense fallback={<Loading />}>
            <DashboardPage />
          </Suspense>
        ),
      },
    ],
  },
]);
```

### Loader and Action Pattern

```typescript
// src/router/index.tsx
export const router = createBrowserRouter([
  {
    path: "users/:id",
    element: <UserDetailPage />,
    loader: async ({ params }) => {
      const response = await usersApi.getById(Number(params.id));
      return response.data;
    },
    action: async ({ request, params }) => {
      const formData = await request.formData();
      // Handle form submission
      return redirect("/users");
    },
  },
]);

// In component
import { useLoaderData } from "react-router-dom";

function UserDetailPage() {
  const user = useLoaderData() as User;
  return <div>{user.name}</div>;
}
```

## Best Practices

### ✅ Do:

- Use nested routes for shared layouts
- Implement protected routes for auth
- Use lazy loading for large pages
- Save location state for redirects
- Use NavLink for active states
- Organize routes in separate config file

### ❌ Don't:

- Put routing logic in components
- Forget to handle 404 pages
- Skip error boundaries
- Use window.location for navigation
- Ignore location state for redirects
- Mix routing libraries
