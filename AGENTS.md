# AGENTS.md — vue-project

## Stack

- **Vue 3** (`<script setup lang="ts">`, Composition API) + **Vue Router 5** (createWebHistory) + **Pinia 3** (setup stores)
- **TypeScript 6.0** (type-check `.vue` via `vue-tsc`)
- **Vite 8** + `@vitejs/plugin-vue`, `@vitejs/plugin-vue-jsx`, `vite-plugin-vue-devtools`
- **Vitest 4** (jsdom env) + **Cypress 15** (e2e)
- **ESLint 10** (flat config) + **oxlint 1.60** + **Prettier 3**
- **pnpm** (only built dep: cypress)

## Commands

| Command | What it does |
|---|---|
| `pnpm dev` | Vite dev server |
| `pnpm build` | `vue-tsc --build` + `vite build` in parallel |
| `pnpm preview` | Vite preview (port 4173) |
| `pnpm test:unit` | `vitest` (all `src/**/__tests__/*.spec.ts`) |
| `pnpm test:e2e:dev` | Start dev on 4173 → open Cypress interactive |
| `pnpm test:e2e` | Build → preview on 4173 → Cypress headless |
| `pnpm type-check` | `vue-tsc --build` |
| `pnpm lint` | `oxlint --fix` then `eslint --fix --cache` (sequential via `run-s`) |
| `pnpm format` | `prettier --write src/` |

## Conventions

- **No semicolons**, single quotes, 100 print width (Prettier)
- Path alias `@` → `./src` (configured in vite.config.ts + tsconfig.app.json)
- Unit tests: `src/**/__tests__/*.spec.ts` using `@vue/test-utils` + `vitest`
- E2E tests: `cypress/e2e/**/*.{cy,spec}.{js,ts,jsx,tsx}`
- Stores use Pinia Composition API (`defineStore` with setup function)
- Routes: `/` (home, eager), `/about` (lazy-loaded)
- `tsconfig.json` is a project references file; actual configs in `tsconfig.app.json`, `tsconfig.node.json`, `tsconfig.vitest.json`
- `vue-tsc --build` writes `.tsbuildinfo` to `node_modules/.tmp/`
- `editor.codeActionsOnSave` and `editor.formatOnSave` are enabled; Prettier is the default formatter

## Structure

```
src/
├── main.ts          # Entry: createApp, Pinia, Router
├── App.vue
├── router/index.ts
├── stores/counter.ts
├── views/           # Route page components
├── components/      # Reusable components + __tests__/
└── assets/          # CSS, SVGs
cypress/
├── e2e/             # E2E specs
├── support/         # Cypress support files
└── fixtures/
```

## Toolchain quirks

- `build` runs type-check + build in **parallel** via `npm-run-all2` (`run-p`)
- `lint` runs **oxlint first, then eslint** (`run-s`); both apply `--fix`
- ESLint uses **flat config** (`eslint.config.ts`); Cypress + Vitest + oxlint are separate plugin blocks
- Oxlint config is in `.oxlintrc.json` (correctness: error; plugins: eslint, typescript, unicorn, oxc, vue, vitest)
