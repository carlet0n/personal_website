# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Personal website built with Next.js 15, React 19, TypeScript, and Tailwind CSS 4. Uses the App Router architecture with Turbopack for faster development builds.

## Development Commands

### Running the Development Server
```bash
npm run dev
```
- Starts development server on http://localhost:3000
- Uses Turbopack for faster builds
- Hot reload enabled for instant updates

### Building for Production
```bash
npm run build
```
- Creates optimized production build using Turbopack
- Output goes to `.next/` directory

### Starting Production Server
```bash
npm start
```
- Runs the production build
- Must run `npm run build` first

### Linting
```bash
npm run lint
```
- Runs ESLint across the codebase

## Architecture and Structure

### App Router (Next.js 15)
This project uses the Next.js App Router (not Pages Router). Key concepts:

- **Routing**: File-system based routing in `src/app/`
  - `src/app/page.tsx` → `/` (homepage)
  - `src/app/about/page.tsx` → `/about`
  - `src/app/blog/[slug]/page.tsx` → `/blog/:slug` (dynamic routes)

- **Layouts**: `layout.tsx` files wrap pages and can be nested
  - Root layout at `src/app/layout.tsx` applies to all pages
  - Contains global metadata and font configuration

- **Server Components by default**: All components in `src/app/` are React Server Components unless marked with `"use client"`
  - Server Components: Can fetch data directly, no client-side JS
  - Client Components: Need `"use client"` directive for interactivity (hooks, event handlers)

### Directory Structure

```
src/
├── app/              # App Router pages and layouts
│   ├── layout.tsx    # Root layout with fonts and metadata
│   ├── page.tsx      # Homepage
│   └── globals.css   # Global styles and Tailwind imports
├── components/       # Reusable React components
└── lib/             # Utility functions and shared code
```

### TypeScript Configuration

- Path alias `@/*` maps to `src/*`
- Import example: `import { Component } from "@/components/Component"`
- Strict mode enabled

### Styling with Tailwind CSS 4

- **Configuration**: Tailwind 4 uses CSS-based configuration via `@theme` in `src/app/globals.css`
- **Custom theme values**: Define in `globals.css` using `@theme inline` block
- **CSS variables**: Used for theming (see `--background`, `--foreground`)
- **Dark mode**: Configured via `prefers-color-scheme: dark` media query
- **Utility classes**: Use directly in JSX className attributes

### Fonts

Project uses JetBrains Mono as the primary font for a terminal aesthetic:
- `JetBrains Mono` (monospace) → loaded via `next/font/google`
- Accessible via `--font-jetbrains-mono` CSS variable
- Applied globally to all text via `globals.css`
- Designed for developers with excellent readability

Font is configured in `src/app/layout.tsx` and applied in `src/app/globals.css`.

## Common Development Patterns

### Creating New Pages

1. Create `page.tsx` in desired route directory:
```typescript
// src/app/about/page.tsx
export default function About() {
  return <div>About page</div>
}
```

2. Add metadata:
```typescript
import type { Metadata } from "next"

export const metadata: Metadata = {
  title: "About",
  description: "About page description"
}
```

### Creating Components

- Place reusable components in `src/components/`
- Use `.tsx` extension for TypeScript + JSX
- Server Components by default; add `"use client"` only when needed

### Image Optimization

Use Next.js `<Image>` component from `next/image`:
```typescript
import Image from "next/image"

<Image
  src="/image.jpg"
  alt="Description"
  width={500}
  height={300}
  priority // for LCP images
/>
```

### Styling Patterns

Tailwind utilities with TypeScript template literals:
```typescript
const baseClasses = "flex items-center gap-4"
const variant = isActive ? "bg-blue-500" : "bg-gray-500"
className={`${baseClasses} ${variant}`}
```

## Tech Stack Details

- **Next.js**: 15.5.6 (App Router, Turbopack)
- **React**: 19.1.0
- **TypeScript**: 5.x
- **Tailwind CSS**: 4.x (CSS-based config)
- **Build Tool**: Turbopack (Next.js default)
