# Astro v6 Upgrade Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Upgrade naka.run from Astro 2.6.3 to Astro v6 and all related integrations, fixing all breaking changes along the way.

**Architecture:** Run the official `@astrojs/upgrade` CLI for Astro and its integrations, then manually fix the 8 files with breaking changes. No architectural changes — pure migration.

**Tech Stack:** Astro v6, @astrojs/mdx v5, @astrojs/rss v4, @astrojs/sitemap v3, UnoCSS v66, Node 22

---

## Verification method

This project has no unit tests. The verification step at each task is:

```bash
cd /Users/alexnakagawa/coding/naka.run
npm run build
```

A passing build = success. A failing build = something still broken.

---

### Task 1: Run the official Astro upgrade tool

**Files:**
- Modify: `package.json` (auto)
- Modify: `package-lock.json` (auto)

**Step 1: Run the upgrade CLI**

```bash
cd /Users/alexnakagawa/coding/naka.run
npx @astrojs/upgrade
```

When prompted, confirm the upgrade. This will update `astro`, `@astrojs/mdx`, `@astrojs/rss`, and `@astrojs/sitemap` to their latest versions.

Expected: Package versions updated in `package.json`. Node modules installed.

**Step 2: Verify the tool ran**

```bash
cat package.json | grep -E '"astro|@astrojs'
```

Expected output: versions showing `^5.x` or `^6.x` for astro packages (not `^2.x`).

**Step 3: Commit**

```bash
git add package.json package-lock.json
git commit -m "chore: upgrade astro and @astrojs/* packages to latest"
```

---

### Task 2: Upgrade UnoCSS packages

**Files:**
- Modify: `package.json`

**Step 1: Update UnoCSS packages**

```bash
cd /Users/alexnakagawa/coding/naka.run
npm install unocss@latest @unocss/preset-uno@latest @unocss/reset@latest
```

**Step 2: Verify versions**

```bash
cat package.json | grep unocss
```

Expected: versions updated from `^0.53.1` to the latest (should be `^66.x` or similar).

**Step 3: Commit**

```bash
git add package.json package-lock.json
git commit -m "chore: upgrade unocss packages to latest"
```

---

### Task 3: Migrate content collections config to Content Layer API

This is the most significant change. Astro v6 requires the Content Layer API (introduced in v5) — the old API is fully removed.

**Files:**
- Delete: `src/content/config.ts`
- Create: `src/content.config.ts` (note: in `src/`, not `src/content/`)

**Step 1: Create the new config file**

Create `src/content.config.ts` with this exact content:

```ts
import { defineCollection, z } from "astro:content";
import { glob } from "astro/loaders";

const writing = defineCollection({
  loader: glob({ pattern: "**/*.md", base: "./src/content/writing" }),
  schema: z.object({
    title: z.string(),
    description: z.string(),
    pubDate: z
      .string()
      .or(z.date())
      .transform((val) => new Date(val)),
    updatedDate: z
      .string()
      .optional()
      .transform((str) => (str ? new Date(str) : undefined)),
    heroImage: z.string().optional(),
  }),
});

const favorites = defineCollection({
  loader: glob({ pattern: "**/*.md", base: "./src/content/favorites" }),
  schema: z.object({
    title: z.string(),
    description: z.string(),
    updatedDate: z
      .string()
      .optional()
      .transform((str) => (str ? new Date(str) : undefined)),
    heroImage: z.string().optional(),
  }),
});

export const collections = { writing, favorites };
```

**Step 2: Delete the old config**

```bash
rm /Users/alexnakagawa/coding/naka.run/src/content/config.ts
```

**Step 3: Commit**

```bash
git add src/content.config.ts src/content/config.ts
git commit -m "feat: migrate content collections to Content Layer API (v5/v6)"
```

---

### Task 4: Fix writing slug page — `post.slug` → `post.id` and `render()` migration

**Files:**
- Modify: `src/pages/writing/[...slug].astro`

**Step 1: Replace the entire file content**

Current content of `src/pages/writing/[...slug].astro`:
```astro
---
import { CollectionEntry, getCollection } from 'astro:content';
import Post from '../../layouts/Post.astro';

export async function getStaticPaths() {
	const posts = await getCollection('writing');
	return posts.map((post) => ({
		params: { slug: post.slug },
		props: post,
	}));
}
type Props = CollectionEntry<'writing'>;

const post = Astro.props;
const { Content } = await post.render();
---

<Post {...post.data}>
	<Content />
</Post>
```

Replace with:
```astro
---
import type { CollectionEntry } from 'astro:content';
import { getCollection, render } from 'astro:content';
import Post from '../../layouts/Post.astro';

export async function getStaticPaths() {
	const posts = await getCollection('writing');
	return posts.map((post) => ({
		params: { slug: post.id },
		props: post,
	}));
}
type Props = CollectionEntry<'writing'>;

const post = Astro.props;
const { Content } = await render(post);
---

<Post {...post.data}>
	<Content />
</Post>
```

Key changes:
- `import type { CollectionEntry }` (explicit type import)
- Added `render` to the `astro:content` import
- `post.slug` → `post.id`
- `await post.render()` → `await render(post)`

**Step 2: Commit**

```bash
git add src/pages/writing/[...slug].astro
git commit -m "fix: migrate writing slug page to Content Layer API"
```

---

### Task 5: Fix favorites slug page — same migrations

**Files:**
- Modify: `src/pages/favorites/[...slug].astro`

**Step 1: Replace the entire file content**

Current content:
```astro
---
import { CollectionEntry, getCollection } from "astro:content";
import FavoriteList from "../../layouts/FavoriteList.astro";

export async function getStaticPaths() {
    const favorites = await getCollection("favorites");
    return favorites.map((post) => ({
        params: { slug: post.slug },
        props: post,
    }));
}
type Props = CollectionEntry<"favorites">;

const post = Astro.props;
const { Content } = await post.render();
---

<FavoriteList {...post.data}>
    <Content />
</FavoriteList>
```

Replace with:
```astro
---
import type { CollectionEntry } from "astro:content";
import { getCollection, render } from "astro:content";
import FavoriteList from "../../layouts/FavoriteList.astro";

export async function getStaticPaths() {
    const favorites = await getCollection("favorites");
    return favorites.map((post) => ({
        params: { slug: post.id },
        props: post,
    }));
}
type Props = CollectionEntry<"favorites">;

const post = Astro.props;
const { Content } = await render(post);
---

<FavoriteList {...post.data}>
    <Content />
</FavoriteList>
```

**Step 2: Commit**

```bash
git add src/pages/favorites/[...slug].astro
git commit -m "fix: migrate favorites slug page to Content Layer API"
```

---

### Task 6: Fix writing index page — `post.slug` → `post.id` in href

**Files:**
- Modify: `src/pages/writing/index.astro:19`

**Step 1: Update the href**

Find this line in `src/pages/writing/index.astro`:
```astro
<a href={`/writing/${post.slug}/`}>{post.data.title}</a>
```

Replace with:
```astro
<a href={`/writing/${post.id}/`}>{post.data.title}</a>
```

**Step 2: Commit**

```bash
git add src/pages/writing/index.astro
git commit -m "fix: update writing index href to use post.id"
```

---

### Task 7: Fix favorites index page — `post.slug` → `post.id` in href

**Files:**
- Modify: `src/pages/favorites/index.astro:61`

**Step 1: Update the href**

Find this line in `src/pages/favorites/index.astro`:
```astro
<a href={`/favorites/${post.slug}/`}>
```

Replace with:
```astro
<a href={`/favorites/${post.id}/`}>
```

**Step 2: Commit**

```bash
git add src/pages/favorites/index.astro
git commit -m "fix: update favorites index href to use post.id"
```

---

### Task 8: Fix rss.xml.js — uppercase GET and post.slug → post.id

**Files:**
- Modify: `src/pages/rss.xml.js`

**Step 1: Replace the entire file content**

Current content:
```js
import rss from '@astrojs/rss';
import { getCollection } from 'astro:content';
import { SITE_TITLE, SITE_DESCRIPTION } from '../consts';

export async function get(context) {
  const posts = await getCollection('writing');
  return rss({
    title: SITE_TITLE,
    description: SITE_DESCRIPTION,
    site: context.site,
    items: posts.map((post) => ({
      ...post.data,
      link: `/writing/${post.slug}/`,
    })),
  });
}
```

Replace with:
```js
import rss from '@astrojs/rss';
import { getCollection } from 'astro:content';
import { SITE_TITLE, SITE_DESCRIPTION } from '../consts';

export async function GET(context) {
  const posts = await getCollection('writing');
  return rss({
    title: SITE_TITLE,
    description: SITE_DESCRIPTION,
    site: context.site,
    items: posts.map((post) => ({
      ...post.data,
      link: `/writing/${post.id}/`,
    })),
  });
}
```

Changes: `get` → `GET`, `post.slug` → `post.id`.

**Step 2: Commit**

```bash
git add src/pages/rss.xml.js
git commit -m "fix: uppercase GET endpoint and use post.id in RSS feed"
```

---

### Task 9: Update tsconfig.json

**Files:**
- Modify: `tsconfig.json`

**Step 1: Update the config**

Current content:
```json
{
  "extends": "astro/tsconfigs/strict"
}
```

Replace with:
```json
{
  "extends": "astro/tsconfigs/strict",
  "include": [".astro/types.d.ts", "**/*"],
  "exclude": ["dist"]
}
```

**Step 2: Commit**

```bash
git add tsconfig.json
git commit -m "fix: update tsconfig to include .astro types per v5+ requirements"
```

---

### Task 10: Run final build verification

**Step 1: Build the project**

```bash
cd /Users/alexnakagawa/coding/naka.run
npm run build
```

Expected: Build completes with no errors. Output in `dist/`.

**Step 2: Run dev server and spot-check**

```bash
npm run dev
```

Open http://localhost:4321 and verify:
- Home page loads
- `/writing` lists posts with working links
- `/favorites` lists favorites with working links
- A writing post page renders content
- A favorite page renders content
- `/rss.xml` returns valid XML

**Step 3: If build fails**, check the error message:
- `Cannot find module 'astro/loaders'` → `@astrojs/upgrade` didn't fully complete; check package versions
- `post.slug is undefined` → missed a slug→id replacement; search with `grep -r "post\.slug" src/`
- `post.render is not a function` → missed a render() migration; search with `grep -r "\.render()" src/`
- UnoCSS errors → check `uno.config.ts` for any deprecated config options

**Step 4: Commit if any fixes were made during verification**

```bash
git add -A
git commit -m "fix: resolve remaining build issues after Astro v6 upgrade"
```
