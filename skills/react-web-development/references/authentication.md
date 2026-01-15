# Authentication and Token Management

## Table of Contents

- [Token Storage Strategy](#token-storage-strategy)
- [Access Token Management](#access-token-management)
- [Refresh Token Pattern](#refresh-token-pattern)
- [Login Implementation](#login-implementation)
- [Logout Implementation](#logout-implementation)
- [Security Best Practices](#security-best-practices)

## Token Storage Strategy

### Storage Options Comparison

| Storage              | Security  | XSS Vulnerable | CSRF Vulnerable | Use Case                           |
| -------------------- | --------- | -------------- | --------------- | ---------------------------------- |
| **httpOnly Cookie**  | ✅ High   | ✅ Safe        | ⚠️ Mitigated    | **Recommended** for refresh tokens |
| **Memory (Zustand)** | ✅ High   | ✅ Safe        | ✅ Safe         | **Recommended** for access tokens  |
| **sessionStorage**   | ⚠️ Medium | ❌ Vulnerable  | ✅ Safe         | Tab-specific sessions              |
| **localStorage**     | ❌ Low    | ❌ Vulnerable  | ✅ Safe         | **Not recommended**                |

### Recommended Approach

**Access Token**: Store in memory only (Zustand state)  
**Refresh Token**: Store in httpOnly cookie (server-controlled)

## Access Token Management

### Auth Store Setup

```typescript
// src/store/useAuthStore.ts
import { create } from "zustand";

interface User {
  id: number;
  name: string;
  email: string;
  role?: string;
}

interface AuthState {
  user: User | null;
  accessToken: string | null; // Memory only - NOT persisted
  isAuthenticated: boolean;
  setAuth: (user: User, token: string) => void;
  clearAuth: () => void;
}

export const useAuthStore = create<AuthState>((set) => ({
  user: null,
  accessToken: null,
  isAuthenticated: false,
  setAuth: (user, token) => {
    set({ user, accessToken: token, isAuthenticated: true });
  },
  clearAuth: () => {
    set({ user: null, accessToken: null, isAuthenticated: false });
  },
}));

// Utility to get current token
export const getAccessToken = () => useAuthStore.getState().accessToken;
```

### Axios Interceptor with Auto-Refresh

```typescript
// src/api/client.ts
import axios from "axios";
import { useAuthStore, getAccessToken } from "../store/useAuthStore";

const apiClient = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL,
  timeout: 10000,
  withCredentials: true, // Send httpOnly cookies
  headers: {
    "Content-Type": "application/json",
  },
});

// Request interceptor - Add access token
apiClient.interceptors.request.use(
  (config) => {
    const token = getAccessToken();
    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
  },
  (error) => Promise.reject(error)
);

// Response interceptor - Handle 401 and auto-refresh
apiClient.interceptors.response.use(
  (response) => response,
  async (error) => {
    const originalRequest = error.config;

    // 401 Unauthorized && not already retried
    if (error.response?.status === 401 && !originalRequest._retry) {
      originalRequest._retry = true;

      try {
        // Request new access token using refresh token (httpOnly cookie)
        const response = await axios.post(
          `${import.meta.env.VITE_API_BASE_URL}/auth/refresh`,
          {},
          { withCredentials: true }
        );

        const { accessToken, user } = response.data;

        // Update store
        useAuthStore.getState().setAuth(user, accessToken);

        // Retry original request with new token
        originalRequest.headers.Authorization = `Bearer ${accessToken}`;
        return apiClient(originalRequest);
      } catch (refreshError) {
        // Refresh failed - logout
        useAuthStore.getState().clearAuth();
        window.location.href = "/login";
        return Promise.reject(refreshError);
      }
    }

    return Promise.reject(error);
  }
);

export default apiClient;
```

## Refresh Token Pattern

### Auto Token Refresh Hook

Optional: Proactively refresh token before expiration

```typescript
// src/hooks/useTokenRefresh.ts
import { useEffect } from "react";
import { useAuthStore } from "../store/useAuthStore";
import apiClient from "../api/client";

export function useTokenRefresh() {
  const { accessToken, setAuth, clearAuth } = useAuthStore();

  useEffect(() => {
    if (!accessToken) return;

    try {
      // Decode JWT to get expiration
      const tokenPayload = JSON.parse(atob(accessToken.split(".")[1]));
      const expiresAt = tokenPayload.exp * 1000; // Convert to ms
      const now = Date.now();

      // Refresh 5 minutes before expiration
      const refreshTime = expiresAt - now - 5 * 60 * 1000;

      if (refreshTime > 0) {
        const timer = setTimeout(async () => {
          try {
            const response = await apiClient.post("/auth/refresh");
            setAuth(response.data.user, response.data.accessToken);
          } catch (error) {
            console.error("Token refresh failed:", error);
            clearAuth();
          }
        }, refreshTime);

        return () => clearTimeout(timer);
      }
    } catch (error) {
      console.error("Failed to decode token:", error);
    }
  }, [accessToken, setAuth, clearAuth]);
}
```

Usage in App:

```typescript
// src/App.tsx
import { useTokenRefresh } from "./hooks/useTokenRefresh";

function App() {
  useTokenRefresh(); // Auto-refresh tokens
  return <RouterProvider router={router} />;
}
```

## Login Implementation

### Login Page

```typescript
// src/pages/LoginPage.tsx
import { useState, FormEvent } from "react";
import { useNavigate, useLocation } from "react-router-dom";
import { useMutation } from "@tanstack/react-query";
import { useAuthStore } from "../store/useAuthStore";
import apiClient from "../api/client";
import Button from "../components/common/Button";

interface LoginResponse {
  user: {
    id: number;
    name: string;
    email: string;
    role?: string;
  };
  accessToken: string;
  // refreshToken is in httpOnly cookie
}

export default function LoginPage() {
  const navigate = useNavigate();
  const location = useLocation();
  const setAuth = useAuthStore((state) => state.setAuth);

  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");

  const from = location.state?.from?.pathname || "/";

  const loginMutation = useMutation({
    mutationFn: async (credentials: { email: string; password: string }) => {
      const response = await apiClient.post<LoginResponse>(
        "/auth/login",
        credentials,
        { withCredentials: true } // Receive httpOnly refresh token cookie
      );
      return response.data;
    },
    onSuccess: (data) => {
      // Store access token in memory, refresh token already in httpOnly cookie
      setAuth(data.user, data.accessToken);
      navigate(from, { replace: true });
    },
  });

  const handleSubmit = (e: FormEvent) => {
    e.preventDefault();
    loginMutation.mutate({ email, password });
  };

  return (
    <div className="login-page">
      <div className="login-card">
        <h1>Welcome Back</h1>

        <form onSubmit={handleSubmit}>
          <div className="form-group">
            <label htmlFor="email">Email</label>
            <input
              id="email"
              type="email"
              value={email}
              onChange={(e) => setEmail(e.target.value)}
              required
              autoComplete="email"
            />
          </div>

          <div className="form-group">
            <label htmlFor="password">Password</label>
            <input
              id="password"
              type="password"
              value={password}
              onChange={(e) => setPassword(e.target.value)}
              required
              autoComplete="current-password"
            />
          </div>

          {loginMutation.isError && (
            <div className="error-message">Invalid email or password</div>
          )}

          <Button
            type="submit"
            isLoading={loginMutation.isPending}
            className="login-button"
          >
            Login
          </Button>
        </form>
      </div>
    </div>
  );
}
```

### API Endpoint

```typescript
// src/api/endpoints/auth.ts
import apiClient from "../client";

export interface LoginRequest {
  email: string;
  password: string;
}

export interface LoginResponse {
  user: {
    id: number;
    name: string;
    email: string;
    role?: string;
  };
  accessToken: string;
}

export const authApi = {
  login: (credentials: LoginRequest) =>
    apiClient.post<LoginResponse>("/auth/login", credentials),

  refresh: () => apiClient.post<LoginResponse>("/auth/refresh"),

  logout: () => apiClient.post("/auth/logout"),
};
```

## Logout Implementation

### Logout Function

```typescript
// src/hooks/useLogout.ts
import { useMutation } from "@tanstack/react-query";
import { useNavigate } from "react-router-dom";
import { useAuthStore } from "../store/useAuthStore";
import { authApi } from "../api/endpoints/auth";

export function useLogout() {
  const navigate = useNavigate();
  const clearAuth = useAuthStore((state) => state.clearAuth);

  return useMutation({
    mutationFn: authApi.logout,
    onSettled: () => {
      // Clear state regardless of API response
      clearAuth();
      navigate("/login");
    },
  });
}
```

Usage:

```typescript
// In a component (e.g., Navbar)
import { useLogout } from "../hooks/useLogout";

function Navbar() {
  const logout = useLogout();

  return <button onClick={() => logout.mutate()}>Logout</button>;
}
```

## Security Best Practices

### Frontend Security

#### ✅ Do:

1. **Use httpOnly Cookies for Refresh Tokens**

   - Prevents XSS attacks
   - Server-controlled expiration

2. **Store Access Tokens in Memory**

   - Not in localStorage (XSS vulnerable)
   - Lost on page refresh (use refresh token to restore)

3. **Short Access Token Lifetime**

   - 15 minutes or less
   - Reduces impact of token theft

4. **HTTPS in Production**

   - Prevents man-in-the-middle attacks
   - Required for secure cookies

5. **Auto-Logout on Inactivity**

   ```typescript
   // src/hooks/useInactivityLogout.ts
   import { useEffect } from "react";
   import { useLogout } from "./useLogout";

   export function useInactivityLogout(timeoutMinutes = 30) {
     const logout = useLogout();

     useEffect(() => {
       let timeout: NodeJS.Timeout;

       const resetTimer = () => {
         clearTimeout(timeout);
         timeout = setTimeout(() => {
           logout.mutate();
         }, timeoutMinutes * 60 * 1000);
       };

       const events = ["mousedown", "keydown", "scroll", "touchstart"];
       events.forEach((event) => {
         document.addEventListener(event, resetTimer);
       });

       resetTimer();

       return () => {
         clearTimeout(timeout);
         events.forEach((event) => {
           document.removeEventListener(event, resetTimer);
         });
       };
     }, [timeoutMinutes]);
   }
   ```

6. **Validate Tokens**
   - Check expiration before API calls
   - Handle 401 responses properly

#### ❌ Don't:

1. **Never store tokens in localStorage**

   - Vulnerable to XSS attacks
   - Persists across sessions

2. **Don't include tokens in URLs**

   - Logged in browser history
   - Shared in referrer headers

3. **Don't use long access token lifetimes**

   - Increases security risk
   - Use refresh tokens instead

4. **Don't forget CORS configuration**
   ```typescript
   // Axios config
   withCredentials: true; // Required for cookies
   ```

### Backend Requirements

Server must implement:

```javascript
// Example: Node.js/Express backend

// Login endpoint
app.post("/auth/login", async (req, res) => {
  // Validate credentials
  const user = await validateUser(req.body.email, req.body.password);

  // Generate tokens
  const accessToken = generateAccessToken(user, "15m");
  const refreshToken = generateRefreshToken(user, "7d");

  // Set httpOnly cookie for refresh token
  res.cookie("refreshToken", refreshToken, {
    httpOnly: true, // Cannot be accessed by JavaScript
    secure: true, // HTTPS only in production
    sameSite: "strict", // CSRF protection
    maxAge: 7 * 24 * 60 * 60 * 1000, // 7 days
  });

  // Return access token in response body
  res.json({
    user: {
      id: user.id,
      name: user.name,
      email: user.email,
      role: user.role,
    },
    accessToken,
  });
});

// Refresh endpoint
app.post("/auth/refresh", async (req, res) => {
  const refreshToken = req.cookies.refreshToken;

  if (!refreshToken) {
    return res.status(401).json({ error: "No refresh token" });
  }

  try {
    const decoded = verifyToken(refreshToken);
    const user = await getUserById(decoded.userId);

    // Generate new access token
    const accessToken = generateAccessToken(user, "15m");

    // Optionally rotate refresh token
    const newRefreshToken = generateRefreshToken(user, "7d");
    res.cookie("refreshToken", newRefreshToken, {
      httpOnly: true,
      secure: true,
      sameSite: "strict",
      maxAge: 7 * 24 * 60 * 60 * 1000,
    });

    res.json({
      user: {
        id: user.id,
        name: user.name,
        email: user.email,
        role: user.role,
      },
      accessToken,
    });
  } catch (error) {
    res.status(401).json({ error: "Invalid refresh token" });
  }
});

// Logout endpoint
app.post("/auth/logout", (req, res) => {
  // Clear refresh token cookie
  res.clearCookie("refreshToken", {
    httpOnly: true,
    secure: true,
    sameSite: "strict",
  });

  res.json({ message: "Logged out successfully" });
});
```

### CORS Configuration

```javascript
// Backend CORS setup
app.use(
  cors({
    origin: process.env.FRONTEND_URL, // e.g., 'http://localhost:5173'
    credentials: true, // Allow cookies
  })
);
```

## Complete Setup Example

### 1. Environment Variables

```env
# .env
VITE_API_BASE_URL=http://localhost:3000/api
```

### 2. Main App Setup

```typescript
// src/main.tsx
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { ErrorBoundary } from "./components/ErrorBoundary";
import { Suspense } from "react";
import App from "./App";

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      retry: (failureCount, error: any) => {
        // Don't retry on 401 (handled by interceptor)
        if (error?.response?.status === 401) return false;
        return failureCount < 1;
      },
    },
  },
});

ReactDOM.createRoot(document.getElementById("root")!).render(
  <React.StrictMode>
    <ErrorBoundary>
      <QueryClientProvider client={queryClient}>
        <Suspense fallback={<LoadingScreen />}>
          <App />
        </Suspense>
      </QueryClientProvider>
    </ErrorBoundary>
  </React.StrictMode>
);
```

### 3. Protected Route

```typescript
// src/components/ProtectedRoute.tsx
import { Navigate, useLocation } from "react-router-dom";
import { useAuthStore } from "../store/useAuthStore";

export default function ProtectedRoute({
  children,
}: {
  children: React.ReactNode;
}) {
  const isAuthenticated = useAuthStore((state) => state.isAuthenticated);
  const location = useLocation();

  if (!isAuthenticated) {
    // Redirect to login, save current location
    return <Navigate to="/login" state={{ from: location }} replace />;
  }

  return <>{children}</>;
}
```

## Session Persistence

### Restore Session on Page Load

```typescript
// src/App.tsx
import { useEffect, useState } from "react";
import { useAuthStore } from "./store/useAuthStore";
import apiClient from "./api/client";

function App() {
  const [isRestoring, setIsRestoring] = useState(true);
  const setAuth = useAuthStore((state) => state.setAuth);

  useEffect(() => {
    // Try to restore session on app load
    const restoreSession = async () => {
      try {
        // Call refresh endpoint (uses httpOnly cookie)
        const response = await apiClient.post("/auth/refresh");
        setAuth(response.data.user, response.data.accessToken);
      } catch (error) {
        // No valid session
        console.log("No active session");
      } finally {
        setIsRestoring(false);
      }
    };

    restoreSession();
  }, []);

  if (isRestoring) {
    return <LoadingScreen />;
  }

  return <RouterProvider router={router} />;
}
```

## Best Practices Summary

### Token Lifetimes

- **Access Token**: 15 minutes
- **Refresh Token**: 7-30 days
- **Inactivity Timeout**: 30 minutes

### Storage

- **Access Token**: Memory only (Zustand)
- **Refresh Token**: httpOnly cookie
- **User Data**: Can persist (Zustand persist)

### Security Checklist

- [ ] HTTPS in production
- [ ] httpOnly cookies for refresh tokens
- [ ] Short access token expiration
- [ ] Auto-refresh before expiration
- [ ] Handle 401 errors properly
- [ ] Clear tokens on logout
- [ ] CORS configured correctly
- [ ] SameSite cookie attribute set
- [ ] No tokens in localStorage
- [ ] No tokens in URL parameters
