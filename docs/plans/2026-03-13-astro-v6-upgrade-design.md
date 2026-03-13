# Design: Astro v2 → v6 Upgrade

**Date:** 2026-03-13
**Scope:** Upgrade Astro from 2.6.3 to v6, plus all related integrations and dev dependencies.

## Context

The project is a small personal site (naka.run) built with Astro 2.6.3. Node.js has been upgraded to v22 (required for Astro v6). The project uses:
- `@astrojs/mdx`, `@astrojs/rss`, `@astrojs/sitemap`
- `unocss` with `unocss/astro` integration
- Two content collections: `writing` and `favorites`

## Package Updates

Use `npx @astrojs/upgrade` to auto-bump `astro` and all `@astrojs/*` packages. Manually bump UnoCSS packages:
- `unocss`, `@unocss/preset-uno`, `@unocss/reset`: 0.53.1 → 66.6.6

## Changes Required

### 1. Content config rename + Content Layer API
- Rename `src/content/config.ts` → `src/content.config.ts`
- Add `loader: glob()` to both collections:

```ts
import { defineCollection, z } from "astro:content";
import { glob } from "astro/loaders";

const writing = defineCollection({
  loader: glob({ pattern: "**/*.md", base: "./src/content/writing" }),
  schema: z.object({ ... }),
});

const favorites = defineCollection({
  loader: glob({ pattern: "**/*.md", base: "./src/content/favorites" }),
  schema: z.object({ ... }),
});
```

### 2. `post.slug` → `post.id` (4 files)
- `src/pages/writing/[...slug].astro`: params and getStaticPaths
- `src/pages/favorites/[...slug].astro`: params and getStaticPaths
- `src/pages/writing/index.astro`: href link
- `src/pages/favorites/index.astro`: href link

### 3. `post.render()` → standalone `render(post)` (2 files)
- `src/pages/writing/[...slug].astro`
- `src/pages/favorites/[...slug].astro`

```ts
import { render } from 'astro:content';
const { Content } = await render(post);
```

### 4. Uppercase HTTP method in rss.xml.js
- `export async function get(` → `export async function GET(`
- Also update `post.slug` → `post.id` in the RSS item links

### 5. tsconfig.json
Add explicit include/exclude per Astro v5 requirements:
```json
{
  "extends": "astro/tsconfigs/strict",
  "include": [".astro/types.d.ts", "**/*"],
  "exclude": ["dist"]
}
```

## Non-Changes

- **Zod**: Only uses `z.string()`, `.transform()`, `.optional()` — no Zod 4 breaking changes apply.
- **ViewTransitions/ClientRouter**: Not used in this project.
- **`Astro.glob()`**: Not used; already using content collections.
- **`astro.config.mjs`**: No changes needed beyond what `@astrojs/upgrade` handles.

## Files Modified

| File | Change |
|------|--------|
| `package.json` | Version bumps via `@astrojs/upgrade` + manual UnoCSS |
| `src/content/config.ts` | Rename + add glob loaders |
| `src/pages/writing/[...slug].astro` | slug→id, render() migration |
| `src/pages/favorites/[...slug].astro` | slug→id, render() migration |
| `src/pages/writing/index.astro` | slug→id in href |
| `src/pages/favorites/index.astro` | slug→id in href |
| `src/pages/rss.xml.js` | get→GET, slug→id |
| `tsconfig.json` | Add include/exclude |
