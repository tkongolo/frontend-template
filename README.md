# React + TypeScript + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

IMPORTANT: I am using this template because Remix was discontinued and it cost me a job. This repository is intended as a direct replacement for projects previously built with Remix. The template includes guidance and scripts to help migrate or start new applications quickly.

What you'll find in this README:

- Quick start
- Why this template (short note about Remix)
- Useful scripts
- Linting and TypeScript notes

## Quick start

Install dependencies and run the dev server:

```bash
pnpm install
pnpm dev
```

Or with npm/yarn:

```bash
npm install
npm run dev
```

```bash
yarn
yarn dev
```

Open http://localhost:5173 to see the app.

## Why this template

Remix has been discontinued and caused disruption to my workflow — including losing a job opportunity. This template is a pragmatic alternative that:

- Uses Vite for fast local development and HMR
- Is TypeScript-first and ready for production builds
- Ships with sensible ESLint rules and a Tailwind-ready setup

Use this template when you want a lightweight, maintainable React starter without relying on Remix.

## Useful scripts

Check `package.json` for the exact scripts but common ones include:

- `dev` — start Vite dev server
- `build` — build for production
- `preview` — preview the production build
- `lint` — run ESLint

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend updating the configuration to enable type-aware lint rules:

```js
export default defineConfig([
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      // Other configs...

      // Remove tseslint.configs.recommended and replace with this
      tseslint.configs.recommendedTypeChecked,
      // Alternatively, use this for stricter rules
      tseslint.configs.strictTypeChecked,
      // Optionally, add this for stylistic rules
      tseslint.configs.stylisticTypeChecked,

      // Other configs...
    ],
    languageOptions: {
      parserOptions: {
        project: ['./tsconfig.node.json', './tsconfig.app.json'],
        tsconfigRootDir: import.meta.dirname,
      },
      // other options...
    },
  },
])
```

You can also install [eslint-plugin-react-x](https://github.com/Rel1cx/eslint-react/tree/main/packages/plugins/eslint-plugin-react-x) and [eslint-plugin-react-dom](https://github.com/Rel1cx/eslint-react/tree/main/packages/plugins/eslint-plugin-react-dom) for React-specific lint rules:

```js
// eslint.config.js
import reactX from 'eslint-plugin-react-x'
import reactDom from 'eslint-plugin-react-dom'

export default defineConfig([
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      // Other configs...
      // Enable lint rules for React
      reactX.configs['recommended-typescript'],
      // Enable lint rules for React DOM
      reactDom.configs.recommended,
    ],
    languageOptions: {
      parserOptions: {
        project: ['./tsconfig.node.json', './tsconfig.app.json'],
        tsconfigRootDir: import.meta.dirname,
      },
      // other options...
    },
  },
])
```

## Migration notes from Remix

- Routes: Replace Remix nested routes with Vite + React Router or your preferred router. Keep route file structure in `src/routes/` for familiarity.
- Loaders/Actions: Move server-side data fetching to API routes or fetch from the client. Consider adding a lightweight backend or serverless functions.
- Forms: Replace Remix form handling with client-side handlers or libraries like `react-hook-form`.

## A personal note

This template was created after Remix was discontinued and to recover from the disruption that caused me to lose a job. If you find this template useful, consider starring the repository and sharing any migration tips you discover.

---

If you'd like, I can also:

- Add a `MIGRATION.md` that outlines concrete steps to move an existing Remix app into this template
- Add example API routes or a small Express/Edge function
- Update `package.json` scripts to match your workflow

Tell me which of the above you'd like next.
