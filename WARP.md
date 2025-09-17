# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Package Manager

This project uses **pnpm** with workspaces. Always use `pnpm` commands instead of npm or yarn.

## Common Development Commands

### Development Server

```bash
# Start dev server with Turbopack (faster builds)
pnpm dev

# Production build with Turbopack
pnpm build

# Start production server
pnpm start
```

### Code Quality

```bash
# Lint all files with ESLint (auto-fix enabled)
pnpm lint

# Format all files with Prettier
pnpm format
```

### Git Hooks

Pre-commit hooks are configured with Husky and run automatically:

- ESLint with auto-fix and max-warnings=0
- Prettier formatting on all files

## Architecture Overview

### Tech Stack

- **Framework**: Next.js 15 with App Router and React 19
- **Styling**: Tailwind CSS v4 (new architecture) with custom CSS variables
- **UI Components**: Radix UI primitives with shadcn/ui components
- **Theme**: next-themes for light/dark mode with system preference support
- **Build Tool**: Turbopack for faster development and builds
- **Icons**: Lucide React
- **Fonts**: Geist Sans and Geist Mono from Vercel

### Project Structure

```
src/
├── app/                    # Next.js App Router pages
│   ├── globals.css        # Global styles with Tailwind v4 theming
│   ├── layout.tsx         # Root layout with theme provider
│   └── page.tsx          # Home page
├── components/
│   ├── ui/               # Reusable UI components (shadcn/ui)
│   ├── theme-provider.tsx # Theme context wrapper
│   └── theme-toggle.tsx  # Theme switcher component
└── lib/
    └── utils.ts         # Utility functions (cn helper for class merging)
```

### Styling Architecture

- **Tailwind v4**: Uses new `@import "tailwindcss"` syntax
- **CSS Variables**: Extensive use of CSS custom properties for theming
- **shadcn/ui**: Component system configured with "new-york" style
- **Theme System**: OKLCH color space for better color consistency
- **Responsive Design**: Mobile-first approach with Tailwind responsive classes

### Component Patterns

- **Composition**: Uses Radix Slot for polymorphic components
- **Variants**: Class Variance Authority (CVA) for component variations
- **Theme Aware**: Components automatically adapt to light/dark themes
- **TypeScript**: Full TypeScript support with strict mode enabled

### Configuration Details

- **Path Aliases**: `@/*` maps to `src/*` for clean imports
- **ESLint**: Next.js recommended config + TypeScript + Prettier integration
- **Prettier**: Configured with semicolons, double quotes, trailing commas
- **Git**: Husky pre-commit hooks ensure code quality before commits

### Adding shadcn/ui Components

Use the shadcn/ui CLI to add new components:

```bash
npx shadcn@latest add [component-name]
```

Components will be added to `src/components/ui/` and automatically configured.

### Theming Guidelines

- Use semantic color tokens (e.g., `text-foreground`, `bg-background`)
- Add new colors to the CSS custom properties in `globals.css`
- Test both light and dark themes when making UI changes
- Leverage the `cn()` utility for conditional classes
