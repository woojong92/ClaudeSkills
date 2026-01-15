# Design System and Styling

## Table of Contents

- [Vanilla CSS vs Tailwind](#vanilla-css-vs-tailwind)
- [Tailwind CSS Setup](#tailwind-css-setup)
- [Tailwind Component Patterns](#tailwind-component-patterns)
- [CSS Variables (Vanilla CSS)](#css-variables-vanilla-css)
- [Component Styling (Vanilla CSS)](#component-styling-vanilla-css)
- [Animations](#animations)
- [Responsive Design](#responsive-design)
- [Theming](#theming)

## Vanilla CSS vs Tailwind

### When to Use What

**Tailwind CSS** - Recommended for:

- Rapid prototyping and development
- Consistent design tokens out of the box
- Component-based React applications
- Team collaboration (no CSS naming conflicts)
- Projects requiring a design system

**Vanilla CSS** - Use when:

- Learning CSS fundamentals
- Custom complex animations
- Unique design requirements
- Small projects without build step
- Maximum control over styling

**This guide covers both approaches.**

---

## Tailwind CSS Setup

### 1. Installation

```bash
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

### 2. Configuration

```javascript
// tailwind.config.js
/** @type {import('tailwindcss').Config} */
export default {
  content: ["./index.html", "./src/**/*.{js,ts,jsx,tsx}"],
  darkMode: "class", // or 'media' for system preference
  theme: {
    extend: {
      colors: {
        primary: {
          50: "#f0f4ff",
          100: "#e0e9ff",
          200: "#c7d6fe",
          300: "#a5bbfc",
          400: "#8199f8",
          500: "#667eea", // Main
          600: "#5568de",
          700: "#4652c3",
          800: "#3a439e",
          900: "#333c7d",
        },
        secondary: {
          500: "#764ba2",
          600: "#6a4391",
        },
      },
      fontFamily: {
        sans: ["Inter", "system-ui", "sans-serif"],
        mono: ["Fira Code", "monospace"],
      },
      boxShadow: {
        glow: "0 0 20px rgba(102, 126, 234, 0.5)",
      },
      animation: {
        "fade-in": "fadeIn 0.3s ease-out",
        "slide-up": "slideUp 0.3s ease-out",
      },
      keyframes: {
        fadeIn: {
          "0%": { opacity: "0", transform: "translateY(10px)" },
          "100%": { opacity: "1", transform: "translateY(0)" },
        },
        slideUp: {
          "0%": { transform: "translateY(100%)" },
          "100%": { transform: "translateY(0)" },
        },
      },
    },
  },
  plugins: [],
};
```

### 3. Import Tailwind

```css
/* src/index.css */
@tailwind base;
@tailwind components;
@tailwind utilities;

/* Custom base styles */
@layer base {
  html {
    @apply antialiased;
  }

  body {
    @apply bg-white dark:bg-slate-900 text-slate-900 dark:text-slate-100 transition-colors;
  }
}

/* Custom component classes */
@layer components {
  .btn-primary {
    @apply px-4 py-2 bg-gradient-to-r from-primary-500 to-secondary-500
           text-white font-semibold rounded-lg shadow-md hover:shadow-lg
           transform hover:-translate-y-0.5 transition-all duration-200
           disabled:opacity-50 disabled:cursor-not-allowed;
  }

  .glass-card {
    @apply bg-white/10 dark:bg-slate-900/10 backdrop-blur-md 
           border border-white/20 dark:border-slate-700/50
           rounded-2xl p-6 
           hover:bg-white/15 dark:hover:bg-slate-900/20
           hover:-translate-y-2 transform transition-all duration-300;
  }
}
```

## Tailwind Component Patterns

### Button Component with Variants

```typescript
// src/components/common/Button.tsx
import { ButtonHTMLAttributes, ReactNode } from "react";
import { cva, type VariantProps } from "class-variance-authority";

// Install: npm install class-variance-authority clsx
const buttonVariants = cva(
  // Base styles
  "inline-flex items-center justify-center gap-2 font-semibold rounded-lg transition-all duration-200 disabled:opacity-50 disabled:cursor-not-allowed",
  {
    variants: {
      variant: {
        primary:
          "bg-gradient-to-r from-primary-500 to-secondary-500 text-white hover:shadow-lg hover:-translate-y-0.5",
        secondary:
          "bg-slate-200 dark:bg-slate-700 text-slate-900 dark:text-white hover:bg-slate-300 dark:hover:bg-slate-600",
        ghost:
          "bg-transparent text-primary-500 hover:bg-primary-50 dark:hover:bg-primary-900/20",
        outline:
          "border-2 border-primary-500 text-primary-500 hover:bg-primary-50 dark:hover:bg-primary-900/20",
      },
      size: {
        sm: "px-3 py-1.5 text-sm",
        md: "px-4 py-2",
        lg: "px-6 py-3 text-lg",
      },
    },
    defaultVariants: {
      variant: "primary",
      size: "md",
    },
  }
);

interface ButtonProps
  extends ButtonHTMLAttributes<HTMLButtonElement>,
    VariantProps<typeof buttonVariants> {
  children: ReactNode;
  isLoading?: boolean;
}

export default function Button({
  children,
  variant,
  size,
  isLoading,
  className = "",
  ...props
}: ButtonProps) {
  return (
    <button
      className={buttonVariants({ variant, size, className })}
      disabled={isLoading}
      {...props}
    >
      {isLoading ? (
        <>
          <span className="animate-spin h-4 w-4 border-2 border-current border-t-transparent rounded-full" />
          Loading...
        </>
      ) : (
        children
      )}
    </button>
  );
}
```

### Card Components

```typescript
// src/components/common/Card.tsx
import { ReactNode } from "react";

interface CardProps {
  children: ReactNode;
  className?: string;
  hover?: boolean;
}

// Standard Card
export default function Card({
  children,
  className = "",
  hover = true,
}: CardProps) {
  return (
    <div
      className={`
        bg-white dark:bg-slate-800 
        rounded-xl shadow-md 
        p-6 
        ${
          hover
            ? "hover:shadow-xl hover:-translate-y-1 transition-all duration-300"
            : ""
        }
        ${className}
      `}
    >
      {children}
    </div>
  );
}

// Glass Card
export function GlassCard({ children, className = "" }: CardProps) {
  return <div className={`glass-card ${className}`}>{children}</div>;
}
```

### Input Component

```typescript
// src/components/common/Input.tsx
import { InputHTMLAttributes, forwardRef } from "react";

interface InputProps extends InputHTMLAttributes<HTMLInputElement> {
  label?: string;
  error?: string;
  helperText?: string;
}

const Input = forwardRef<HTMLInputElement, InputProps>(
  ({ label, error, helperText, className = "", ...props }, ref) => {
    return (
      <div className="space-y-1">
        {label && (
          <label className="block text-sm font-medium text-slate-700 dark:text-slate-300">
            {label}
          </label>
        )}
        <input
          ref={ref}
          className={`
            w-full px-4 py-2
            bg-white dark:bg-slate-800
            border-2 ${
              error
                ? "border-red-500"
                : "border-slate-300 dark:border-slate-600"
            }
            rounded-lg
            text-slate-900 dark:text-white
            placeholder:text-slate-400 dark:placeholder:text-slate-500
            focus:outline-none focus:ring-2 focus:ring-primary-500 focus:border-transparent
            transition-colors duration-200
            disabled:opacity-50 disabled:cursor-not-allowed
            ${className}
          `}
          {...props}
        />
        {error && <p className="text-sm text-red-500">{error}</p>}
        {helperText && !error && (
          <p className="text-sm text-slate-500 dark:text-slate-400">
            {helperText}
          </p>
        )}
      </div>
    );
  }
);

export default Input;
```

### Layout Components

```typescript
// src/components/layout/index.tsx
import { ReactNode } from "react";

// Container
export function Container({
  children,
  className = "",
}: {
  children: ReactNode;
  className?: string;
}) {
  return (
    <div className={`max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 ${className}`}>
      {children}
    </div>
  );
}

// Grid
export function Grid({
  children,
  className = "",
}: {
  children: ReactNode;
  className?: string;
}) {
  return (
    <div
      className={`grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 ${className}`}
    >
      {children}
    </div>
  );
}

// Flex
export function Flex({
  children,
  direction = "row",
  align = "start",
  justify = "start",
  gap = "4",
  className = "",
}: {
  children: ReactNode;
  direction?: "row" | "col";
  align?: "start" | "center" | "end";
  justify?: "start" | "center" | "end" | "between";
  gap?: string;
  className?: string;
}) {
  const directionClass = direction === "row" ? "flex-row" : "flex-col";
  const alignClass = {
    start: "items-start",
    center: "items-center",
    end: "items-end",
  }[align];
  const justifyClass = {
    start: "justify-start",
    center: "justify-center",
    end: "justify-end",
    between: "justify-between",
  }[justify];

  return (
    <div
      className={`flex ${directionClass} ${alignClass} ${justifyClass} gap-${gap} ${className}`}
    >
      {children}
    </div>
  );
}
```

### Dark Mode with Tailwind

```typescript
// src/hooks/useDarkMode.ts
import { useEffect } from "react";
import { useUIStore } from "../store/useUIStore";

export function useDarkMode() {
  const { theme, setTheme } = useUIStore();

  useEffect(() => {
    // Add or remove 'dark' class on <html>
    if (theme === "dark") {
      document.documentElement.classList.add("dark");
    } else {
      document.documentElement.classList.remove("dark");
    }
  }, [theme]);

  const toggleTheme = () => {
    setTheme(theme === "light" ? "dark" : "light");
  };

  return { theme, toggleTheme };
}
```

```typescript
// Theme Toggle Button
function ThemeToggle() {
  const { theme, toggleTheme } = useDarkMode();

  return (
    <button
      onClick={toggleTheme}
      className="
        p-2 rounded-lg
        bg-slate-200 dark:bg-slate-700
        hover:bg-slate-300 dark:hover:bg-slate-600
        transition-colors duration-200
      "
      aria-label="Toggle theme"
    >
      {theme === "light" ? "🌙" : "☀️"}
    </button>
  );
}
```

### Tailwind Utility Components

```typescript
// Loading Spinner
export function Spinner({ size = 'md' }: { size?: 'sm' | 'md' | 'lg' }) {
  const sizeClass = {
    sm: 'h-4 w-4 border-2',
    md: 'h-8 w-8 border-3',
    lg: 'h-12 w-12 border-4',
  }[size];

  return (
    <div className={`${sizeClass} border-primary-500 border-t-transparent rounded-full animate-spin`} />
  );
}

// Fade In Wrapper
export function FadeIn({ children, className = '' }: { children: ReactNode; className?: string }) {
  return (
    <div className={`animate-fade-in ${className}`}>
      {children}
    </div>
  );
}

// Skeleton Loader
export function Skeleton({ className = '' }: { className?: string }) {
  return (
    <div className={`
      animate-pulse
      bg-slate-200 dark:bg-slate-700
      rounded
      ${className}
    `} />
  );
}

// Usage examples
<Skeleton className="h-4 w-full" />     // Line
<Skeleton className="h-48 w-full" />    // Block
<Skeleton className="h-12 w-12 rounded-full" /> // Circle
```

### Complete Page Example

```typescript
// src/pages/UsersPage.tsx
import { Container, Grid } from "../components/layout";
import Card from "../components/common/Card";
import Button from "../components/common/Button";
import { Skeleton, FadeIn } from "../components/common/Utilities";
import { useUsers } from "../hooks/useUsers";

export default function UsersPage() {
  const { data: users, isLoading } = useUsers();

  if (isLoading) {
    return (
      <Container className="py-12">
        <Grid>
          {Array.from({ length: 6 }).map((_, i) => (
            <Card key={i}>
              <Skeleton className="h-6 w-3/4 mb-2" />
              <Skeleton className="h-4 w-1/2" />
            </Card>
          ))}
        </Grid>
      </Container>
    );
  }

  return (
    <Container className="py-12">
      <div className="flex justify-between items-center mb-8">
        <h1 className="text-4xl font-bold bg-gradient-to-r from-primary-500 to-secondary-500 bg-clip-text text-transparent">
          Users
        </h1>
        <Button>Add User</Button>
      </div>

      <Grid>
        {users?.map((user) => (
          <FadeIn key={user.id}>
            <Card hover>
              <h3 className="text-xl font-semibold mb-2">{user.name}</h3>
              <p className="text-slate-600 dark:text-slate-400">{user.email}</p>
              <div className="mt-4 flex gap-2">
                <Button variant="ghost" size="sm">
                  View
                </Button>
                <Button variant="outline" size="sm">
                  Edit
                </Button>
              </div>
            </Card>
          </FadeIn>
        ))}
      </Grid>
    </Container>
  );
}
```

---

## CSS Variables (Vanilla CSS)

### Global Variables

```css
/* src/styles/variables.css */
:root {
  /* Colors - HSL for easy manipulation */
  --primary-hue: 220;
  --primary: hsl(var(--primary-hue), 80%, 50%);
  --primary-light: hsl(var(--primary-hue), 80%, 65%);
  --primary-dark: hsl(var(--primary-hue), 80%, 35%);

  --secondary-hue: 280;
  --secondary: hsl(var(--secondary-hue), 70%, 55%);

  /* Gradients */
  --gradient-primary: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  --gradient-secondary: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);

  /* Spacing */
  --spacing-xs: 0.25rem;
  --spacing-sm: 0.5rem;
  --spacing-md: 1rem;
  --spacing-lg: 1.5rem;
  --spacing-xl: 2rem;
  --spacing-2xl: 3rem;

  /* Border Radius */
  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 12px;
  --radius-xl: 20px;
  --radius-full: 9999px;

  /* Shadows */
  --shadow-sm: 0 2px 4px rgba(0, 0, 0, 0.1);
  --shadow-md: 0 4px 12px rgba(0, 0, 0, 0.15);
  --shadow-lg: 0 8px 24px rgba(0, 0, 0, 0.2);
  --shadow-xl: 0 16px 48px rgba(0, 0, 0, 0.25);

  /* Transitions */
  --transition-fast: 150ms ease-in-out;
  --transition-normal: 250ms ease-in-out;
  --transition-slow: 350ms ease-in-out;

  /* Typography */
  --font-sans: "Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  --font-mono: "Fira Code", Consolas, monospace;
}
```

## Component Styling (Vanilla CSS)

### Button Styles

```css
/* src/components/common/Button.css */
.btn {
  padding: var(--spacing-sm) var(--spacing-lg);
  border: none;
  border-radius: var(--radius-md);
  font-weight: 600;
  cursor: pointer;
  transition: all var(--transition-normal);
  box-shadow: var(--shadow-sm);
}

.btn:hover {
  transform: translateY(-2px);
  box-shadow: var(--shadow-md);
}

.btn--primary {
  background: var(--gradient-primary);
  color: white;
}

.btn--primary:hover {
  filter: brightness(1.1);
}

.btn--secondary {
  background: var(--gradient-secondary);
  color: white;
}

.btn--ghost {
  background: transparent;
  color: var(--primary);
  box-shadow: none;
}

.btn--sm {
  padding: var(--spacing-xs) var(--spacing-md);
  font-size: 0.875rem;
}

.btn--lg {
  padding: var(--spacing-md) var(--spacing-xl);
  font-size: 1.125rem;
}
```

### Card Component

```css
/* Glassmorphism Card */
.glass-card {
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px);
  border-radius: var(--radius-xl);
  border: 1px solid rgba(255, 255, 255, 0.2);
  padding: var(--spacing-lg);
  transition: all var(--transition-normal);
}

.glass-card:hover {
  background: rgba(255, 255, 255, 0.15);
  transform: translateY(-8px);
  box-shadow: var(--shadow-lg);
}
```

## Animations

### Keyframe Animations

```css
/* Fade in */
@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.animate-in {
  animation: fadeIn var(--transition-normal) ease-out;
}

/* Slide in from left */
@keyframes slideInLeft {
  from {
    opacity: 0;
    transform: translateX(-30px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

/* Pulse */
@keyframes pulse {
  0%,
  100% {
    opacity: 1;
  }
  50% {
    opacity: 0.5;
  }
}

.loading {
  animation: pulse 2s cubic-bezier(0.4, 0, 0.6, 1) infinite;
}
```

### Tailwind Animations

Already included in Tailwind config above. Usage:

```typescript
<div className="animate-fade-in">Fades in</div>
<div className="animate-slide-up">Slides up</div>
<div className="animate-pulse">Pulses</div>
<div className="animate-spin">Spins</div>
```

## Responsive Design

### Tailwind Breakpoints

Tailwind uses mobile-first breakpoints:

```typescript
<div
  className="
  p-4              // padding on mobile
  md:p-8           // padding on tablets
  lg:p-12          // padding on desktop
  grid
  grid-cols-1      // 1 column on mobile
  md:grid-cols-2   // 2 columns on tablets
  lg:grid-cols-3   // 3 columns on desktop
  gap-4
"
>
  {/* Content */}
</div>
```

Breakpoints:

- `sm`: 640px
- `md`: 768px
- `lg`: 1024px
- `xl`: 1280px
- `2xl`: 1536px

### Vanilla CSS Breakpoints

```css
/* Mobile first approach */
.container {
  padding: var(--spacing-md);
}

@media (min-width: 768px) {
  .container {
    padding: var(--spacing-xl);
  }
}

@media (min-width: 1024px) {
  .container {
    padding: var(--spacing-2xl);
  }
}
```

## Theming

### Tailwind Dark Mode

Already configured in `tailwind.config.js` with `darkMode: 'class'`.

```typescript
// Usage
<div className="bg-white dark:bg-slate-900 text-slate-900 dark:text-white">
  Content adapts to theme
</div>
```

### Vanilla CSS Theming

```css
/* Light theme */
[data-theme="light"] {
  --bg-primary: #ffffff;
  --bg-secondary: #f8fafc;
  --text-primary: #0f172a;
  --text-secondary: #64748b;
  --border-color: #e2e8f0;
}

/* Dark theme */
[data-theme="dark"] {
  --bg-primary: #0f172a;
  --bg-secondary: #1e293b;
  --text-primary: #f1f5f9;
  --text-secondary: #cbd5e1;
  --border-color: #334155;
}

body {
  background: var(--bg-primary);
  color: var(--text-primary);
  transition: background var(--transition-normal);
}
```

## Best Practices

### Tailwind Best Practices

#### ✅ Do:

- Use custom color palette in config
- Create reusable component classes with `@layer components`
- Use `class-variance-authority` for component variants
- Leverage dark mode with `dark:` prefix
- Use responsive prefixes (`md:`, `lg:`, etc.)
- Extract repeated patterns into components

#### ❌ Don't:

- Write inline styles with `style=` attribute
- Create deeply nested class names
- Ignore Tailwind's design tokens
- Skip using component composition
- Forget to purge unused styles (automatic in Vite)

### Vanilla CSS Best Practices

#### ✅ Do:

- Use CSS variables for theming
- Apply consistent spacing from design system
- Add hover effects to interactive elements
- Implement smooth transitions
- Test on multiple screen sizes

#### ❌ Don't:

- Use plain hex colors
- Skip hover states on buttons
- Ignore responsive design
- Use inline styles excessively
- Forget about dark mode
- Overcomplicate animations

## Comparison Example

### Same Button - Both Approaches

**Tailwind**:

```typescript
<button
  className="
  px-4 py-2 
  bg-gradient-to-r from-primary-500 to-secondary-500 
  text-white font-semibold rounded-lg 
  shadow-md hover:shadow-lg 
  hover:-translate-y-0.5 
  transition-all duration-200
  disabled:opacity-50
"
>
  Click Me
</button>
```

**Vanilla CSS**:

```typescript
<button className="btn btn--primary">Click Me</button>
```

```css
.btn {
  padding: var(--spacing-sm) var(--spacing-lg);
  border-radius: var(--radius-md);
  font-weight: 600;
  box-shadow: var(--shadow-md);
  transition: all var(--transition-normal);
}

.btn--primary {
  background: var(--gradient-primary);
  color: white;
}

.btn--primary:hover {
  transform: translateY(-2px);
  box-shadow: var(--shadow-lg);
}

.btn:disabled {
  opacity: 0.5;
}
```

Both approaches are valid - choose based on your project needs and team preferences!
