# State Management

## Table of Contents

- [Zustand - Client State](#zustand---client-state)
- [React Query - Server State](#react-query---server-state)
- [Axios Setup](#axios-setup)
- [Integration Patterns](#integration-patterns)

## Zustand - Client State

Use Zustand for client-side state (UI state, user preferences, app state).

### Auth Store

```typescript
// src/store/useAuthStore.ts
import { create } from "zustand";
import { persist } from "zustand/middleware";

interface User {
  id: number;
  name: string;
  email: string;
}

interface AuthState {
  user: User | null;
  token: string | null;
  isAuthenticated: boolean;
  login: (user: User, token: string) => void;
  logout: () => void;
  updateUser: (user: Partial<User>) => void;
}

export const useAuthStore = create<AuthState>()(
  persist(
    (set) => ({
      user: null,
      token: null,
      isAuthenticated: false,
      login: (user, token) => {
        localStorage.setItem("authToken", token);
        set({ user, token, isAuthenticated: true });
      },
      logout: () => {
        localStorage.removeItem("authToken");
        set({ user: null, token: null, isAuthenticated: false });
      },
      updateUser: (userData) =>
        set((state) => ({
          user: state.user ? { ...state.user, ...userData } : null,
        })),
    }),
    {
      name: "auth-storage",
      partialize: (state) => ({
        user: state.user,
        token: state.token,
        isAuthenticated: state.isAuthenticated,
      }),
    }
  )
);
```

### UI Store

```typescript
// src/store/useUIStore.ts
import { create } from "zustand";

interface UIState {
  isSidebarOpen: boolean;
  theme: "light" | "dark";
  toggleSidebar: () => void;
  setTheme: (theme: "light" | "dark") => void;
}

export const useUIStore = create<UIState>((set) => ({
  isSidebarOpen: true,
  theme: "light",
  toggleSidebar: () =>
    set((state) => ({ isSidebarOpen: !state.isSidebarOpen })),
  setTheme: (theme) => set({ theme }),
}));
```

### Using Zustand Stores

```typescript
// In components
import { useAuthStore } from "../store/useAuthStore";

function ProfilePage() {
  // Select specific state
  const user = useAuthStore((state) => state.user);
  const logout = useAuthStore((state) => state.logout);

  // Or destructure multiple values
  const { isAuthenticated, updateUser } = useAuthStore();

  return <div>...</div>;
}
```

## React Query - Server State

Use React Query for all server data (API calls, caching, synchronization).

### Query Client Setup

```typescript
// src/main.tsx
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { ReactQueryDevtools } from "@tanstack/react-query-devtools";

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      retry: 1,
      refetchOnWindowFocus: false,
      staleTime: 5 * 60 * 1000, // 5 minutes
    },
  },
});

ReactDOM.createRoot(document.getElementById("root")!).render(
  <QueryClientProvider client={queryClient}>
    <App />
    <ReactQueryDevtools initialIsOpen={false} />
  </QueryClientProvider>
);
```

### API Endpoints Structure

```typescript
// src/api/endpoints/users.ts
import apiClient from "../client";

export interface User {
  id: number;
  name: string;
  email: string;
}

export const usersApi = {
  getAll: () => apiClient.get<User[]>("/users"),
  getById: (id: number) => apiClient.get<User>(`/users/${id}`),
  create: (data: Omit<User, "id">) => apiClient.post<User>("/users", data),
  update: (id: number, data: Partial<User>) =>
    apiClient.patch<User>(`/users/${id}`, data),
  delete: (id: number) => apiClient.delete(`/users/${id}`),
};
```

### React Query Hooks

```typescript
// src/hooks/useUsers.ts
import { useQuery, useMutation, useQueryClient } from "@tanstack/react-query";
import { usersApi, User } from "../api/endpoints/users";

// Fetch all users
export const useUsers = () => {
  return useQuery({
    queryKey: ["users"],
    queryFn: async () => {
      const response = await usersApi.getAll();
      return response.data;
    },
  });
};

// Fetch single user
export const useUser = (id: number) => {
  return useQuery({
    queryKey: ["users", id],
    queryFn: async () => {
      const response = await usersApi.getById(id);
      return response.data;
    },
    enabled: !!id, // Only run if id exists
  });
};

// Create user mutation
export const useCreateUser = () => {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: usersApi.create,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ["users"] });
    },
  });
};

// Update user mutation
export const useUpdateUser = () => {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: ({ id, data }: { id: number; data: Partial<User> }) =>
      usersApi.update(id, data),
    onSuccess: (_, variables) => {
      queryClient.invalidateQueries({ queryKey: ["users"] });
      queryClient.invalidateQueries({ queryKey: ["users", variables.id] });
    },
  });
};

// Delete user mutation
export const useDeleteUser = () => {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: usersApi.delete,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ["users"] });
    },
  });
};
```

### Using React Query in Components

```typescript
function UsersPage() {
  const { data: users, isLoading, error } = useUsers();
  const createUser = useCreateUser();
  const deleteUser = useDeleteUser();

  if (isLoading) return <div>Loading...</div>;
  if (error) return <div>Error: {error.message}</div>;

  const handleCreate = async () => {
    await createUser.mutateAsync({
      name: "New User",
      email: "user@example.com",
    });
  };

  return <div>...</div>;
}
```

## Axios Setup

### API Client Configuration

```typescript
// src/api/client.ts
import axios from "axios";

const apiClient = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL || "http://localhost:3000/api",
  timeout: 10000,
  headers: {
    "Content-Type": "application/json",
  },
});

// Request interceptor - add auth token
apiClient.interceptors.request.use(
  (config) => {
    const token = localStorage.getItem("authToken");
    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
  },
  (error) => Promise.reject(error)
);

// Response interceptor - handle errors globally
apiClient.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      localStorage.removeItem("authToken");
      window.location.href = "/login";
    }
    return Promise.reject(error);
  }
);

export default apiClient;
```

## Integration Patterns

### Login Flow with Both States

```typescript
// src/pages/LoginPage.tsx
import { useState } from "react";
import { useNavigate } from "react-router-dom";
import { useMutation } from "@tanstack/react-query";
import { useAuthStore } from "../store/useAuthStore";
import apiClient from "../api/client";

export default function LoginPage() {
  const navigate = useNavigate();
  const login = useAuthStore((state) => state.login);
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");

  const loginMutation = useMutation({
    mutationFn: async (credentials: { email: string; password: string }) => {
      const response = await apiClient.post("/auth/login", credentials);
      return response.data;
    },
    onSuccess: (data) => {
      // Store in Zustand (client state)
      login(data.user, data.token);
      navigate("/");
    },
  });

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    loginMutation.mutate({ email, password });
  };

  return <form onSubmit={handleSubmit}>...</form>;
}
```

### Syncing React Query with Zustand

```typescript
// Update Zustand when React Query fetches user data
function ProfilePage() {
  const updateUser = useAuthStore((state) => state.updateUser);

  const { data: userProfile } = useQuery({
    queryKey: ["profile"],
    queryFn: fetchProfile,
    onSuccess: (data) => {
      // Sync with Zustand
      updateUser(data);
    },
  });

  return <div>...</div>;
}
```

## Best Practices

### When to Use What

**Zustand (Client State)**:

- UI state (modals, sidebar, theme)
- User preferences
- Authentication state
- Form wizard progress
- App-level settings

**React Query (Server State)**:

- API data fetching
- Server synchronization
- Caching
- Background updates
- Optimistic updates

### ✅ Do:

- Separate server state from client state
- Invalidate queries after mutations
- Use React Query devtools in development
- Handle loading and error states
- Implement optimistic updates for better UX
- Use query keys consistently

### ❌ Don't:

- Store server data in Zustand
- Forget to handle error states
- Skip query invalidation
- Use Zustand for everything
- Ignore stale data configuration
- Mix state management patterns inconsistently
