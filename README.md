# siv-reprex-vite8

Minimal repro for `svelte-inspect-value` CSS bug with Vite 8.

## Problem

- `svelte-inspect-value@0.10.0` has invalid CSS in 3 files:
  - `dist/Panel.svelte` (line 644)
  - `dist/Wrapper.svelte` (line 340)
  - `dist/vars.css` (line 106)
- The bug: `var(var(--text-search-highlight-color, var(--base0A)))` — the first argument to `var()` must be a `<dashed-ident>` (e.g. `--foo`), not another `var()` call ([spec](https://drafts.csswg.org/css-variables/#funcdef-var))
- Vite 7 used esbuild for CSS minification — esbuild doesn't error on this, so the invalid `var()` never broke builds
- Vite 8 defaults to [LightningCSS](https://lightningcss.dev/) for CSS minification ([migration guide](https://main.vitejs.dev/guide/migration)), which parses CSS and rejects this

## Fix

- pnpm patch in `patches/svelte-inspect-value@0.10.0.patch`
- Fixes `var(var(...))` to `var(...)` in all 3 files
- Applied via `pnpm.patchedDependencies` in `package.json`

## Reproduction

```bash
pnpm install
pnpm build
```

> the repo has 3 commits:  
> - `init` Vite 7 setup - works  
> - `build: vite 8` Vite 8 setup - fails  
> - `pnpm patch` applies patch from `/patches/svelte-inspect-value@0.10.0.patch` - works  
