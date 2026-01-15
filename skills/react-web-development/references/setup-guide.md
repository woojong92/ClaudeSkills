# Project Setup Guide

## Table of Contents

- [Initial Setup](#initial-setup)
- [Project Structure](#project-structure)
- [Package Installation](#package-installation)
- [Environment Configuration](#environment-configuration)
- [Verification Checklist](#verification-checklist)

## Initial Setup

Create a new React + TypeScript project with Vite:

```bash
npm create vite@latest my-app -- --template react-ts
cd my-app
npm install
```

## Package Installation

Install core dependencies:

```bash
# State management
npm install zustand

# API layer
npm install @tanstack/react-query axios

# Routing
npm install react-router-dom

# React Compiler (experimental)
npm install -D babel-plugin-react-compiler

# Dev dependencies
npm install -D @types/node
```

### React Compiler Setup

React Compiler automatically optimizes your React code by memoizing components and values. To enable:

1. **Install the Babel plugin** (already included above)

2. **Configure Vite** (`vite.config.ts`):

```typescript
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [
    react({
      babel: {
        plugins: [
          [
            "babel-plugin-react-compiler",
            {
              target: "18", // React version
            },
          ],
        ],
      },
    }),
  ],
});
```

3. **Verify compilation**: Check console for compiler warnings

> **Note**: React Compiler is experimental. Monitor React's official documentation for updates and breaking changes.

## Project Structure

Recommended directory layout:

```
src/
├── api/                 # API client and endpoints
│   ├── client.ts       # Axios instance configuration
│   └── endpoints/      # API endpoint functions
├── components/         # Reusable UI components
│   ├── common/        # Shared components (Button, Card, etc.)
│   └── features/      # Feature-specific components
├── pages/             # Page components (routes)
├── store/             # Zustand stores
│   └── useAuthStore.ts
├── hooks/             # Custom React hooks
│   └── useUsers.ts    # React Query hooks
├── types/             # TypeScript type definitions
│   └── api.ts
├── styles/            # Global styles
│   ├── globals.css
│   └── variables.css
├── router/            # Router configuration
│   └── index.tsx
├── App.tsx
└── main.tsx
```

## Environment Configuration

Create `.env` file:

```env
VITE_API_BASE_URL=http://localhost:3000/api
```

Access in code:

```typescript
const apiUrl = import.meta.env.VITE_API_BASE_URL;
```

## Verification Checklist

Before proceeding with development:

- [ ] TypeScript configured with strict mode
- [ ] All packages installed successfully
- [ ] Development server runs (`npm run dev`)
- [ ] No TypeScript errors in base template
- [ ] Folder structure created
- [ ] Environment variables configured
- [ ] Git repository initialized (optional)

## Quick Start Script

Optional: Create a setup script for repeated use:

```bash
#!/bin/bash
# setup-react-project.sh

PROJECT_NAME=$1

npm create vite@latest $PROJECT_NAME -- --template react-ts
cd $PROJECT_NAME
npm install
npm install zustand @tanstack/react-query axios react-router-dom
npm install -D @types/node

# Create directory structure
mkdir -p src/{api/endpoints,components/{common,features},pages,store,hooks,types,styles,router}

echo "✅ Project $PROJECT_NAME setup complete!"
```

Run with: `bash setup-react-project.sh my-app`
