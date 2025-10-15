# AI Agent Instructions for wed-app

This document provides essential context for AI agents working in this Next.js project.

## Project Architecture

- Modern Next.js 15.5 App Router project using React 19
- App directory structure (`app/`) following Next.js 13+ conventions
- TailwindCSS for styling (configured in `postcss.config.mjs` and `tailwind.config.js`)
- ESLint for code quality (`.eslintrc.json` and `eslint.config.mjs`)

## Key Directories

- `app/` - Contains all pages and routing using the Next.js App Router pattern
  - `layout.js` - Root layout with shared UI
  - `page.js` - Home page component
- `public/` - Static assets served directly

## Development Workflow

1. Start the development server:

```bash
npm run dev  # Runs on http://localhost:3000
```

2. Available npm scripts:

```bash
npm run build  # Production build
npm run start  # Start production server
npm run lint   # Run ESLint checks
```

## Coding Patterns

1. File Structure:

   - Pages are defined in `page.js` files within the `app` directory
   - Layouts are defined in `layout.js` files
   - Route segments map directly to URL paths

2. Styling:

   - Use Tailwind CSS classes for styling
   - Global styles in `app/globals.css`

3. Font Optimization:
   - Project uses `next/font` for the Geist font family
   - Font optimization is handled automatically

## Integration Points

- Vercel deployment platform integration
- No external APIs or services configured yet

Note: This is a base Next.js project using the App Router. When adding new features or pages, follow the existing directory structure and file naming conventions in the `app` directory.
