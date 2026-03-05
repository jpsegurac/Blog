# CLAUDE.md — AI Assistant Guide for John's Web Dev Blog

## Project Overview

This is a personal web development blog built with **Astro 5**, **TypeScript**, **React 19**, and **Tailwind CSS v4**. Content is fetched from an external headless CMS called **Content Island** via `@content-island/api-client`. The site uses Astro's Node.js adapter for server-side rendering (SSR) in standalone mode.

---

## Tech Stack

| Tool | Version | Role |
|---|---|---|
| Astro | ^5.14 | Framework / SSR |
| TypeScript | strict | Type safety |
| React | ^19 | Interactive islands (e.g. like button) |
| Tailwind CSS | ^4 | Styling (via `@tailwindcss/vite` plugin) |
| Content Island | ^0.16 | Headless CMS API client |
| Prettier | ^3 | Code formatting |
| Node adapter | ^9.5 | Server runtime |

---

## Development Commands

```bash
# Install dependencies (project uses pnpm but also has package-lock.json)
pnpm install
# or
npm install

# Start development server (http://localhost:4321)
npm run dev

# Production build
npm run build

# Preview production build
npm run preview
```

> **Required environment variable**: `CONTENT_ISLAND_SECRET_TOKEN` must be set before running dev or build. Without it the server will start but all CMS API calls will fail. The default placeholder value is `INFORM_VALID_TOKEN`.

---

## Project Structure

```
src/
├── actions/           # Astro server actions (RPC-style server functions)
│   ├── index.ts       # Exports `server` and `actions` — the canonical entry point
│   ├── intex.ts       # Backwards-compatible re-export of index.ts (typo in filename, do not rename)
│   ├── model.ts       # Shared types for actions (LikesResponse)
│   └── repository.ts  # In-memory like store (Map<slug, count>)
├── components/        # Shared/global UI components (header, footer, hero, etc.)
├── layouts/
│   └── layout.astro   # Root layout: 3-slot design (hero, default, aside) + full-width newsletter footer
├── lib/
│   └── client.ts      # Singleton Content Island API client (reads CONTENT_ISLAND_SECRET_TOKEN)
├── pages/
│   ├── index.astro    # Home page
│   ├── about.astro    # About page
│   └── posts/
│       └── [slug].astro  # Dynamic post page — uses getStaticPaths() for SSG
├── pods/              # Feature-scoped modules (see Pod Architecture below)
│   ├── mini-bio/
│   ├── newsletter/
│   ├── popular-posts/
│   ├── post/
│   ├── post-collection/
│   ├── experience-collection/
│   └── tool-collection/
├── assets/            # SVG icons and decorative shapes
└── styles/
    └── global.css     # Tailwind import, CSS custom properties, typography scale, dark mode
```

---

## Path Aliases

The `#` alias maps to `./src/`. It is configured in both `package.json` (`imports`) and `tsconfig.json` (`paths`).

```ts
// Use this form everywhere:
import Layout from '#layouts/layout.astro';
import client from '#lib/client.ts';
import PostCard from '#pods/post-collection/components/post-card.astro';

// Never use relative paths that cross directory boundaries
```

---

## Pod Architecture

The `src/pods/` directory organizes features by domain. Each pod is self-contained and follows a consistent file naming pattern:

```
pods/<feature>/
├── <feature>.pod.astro     # Orchestrator: fetches data, renders sub-components
├── <feature>.api.ts         # Data fetching via the Content Island client
├── <feature>.model.ts       # TypeScript interfaces/types for this pod
└── components/              # Sub-components used only within this pod
    └── <component>.astro
```

**Rules:**
- Pods fetch their own data inside the `.pod.astro` file.
- API calls live in `.api.ts` and import from `#lib/client.ts`.
- Types/interfaces live in `.model.ts`.
- Sub-components receive typed props; they do not fetch data themselves.
- Do not import from one pod into another. Pages compose pods.

---

## Layout Slot System

`src/layouts/layout.astro` exposes three named slots:

| Slot | Usage |
|---|---|
| `hero` | Full-width hero section (image or text banner) at the top |
| _(default)_ | Main content area (left column on large screens) |
| `aside` | Sidebar widgets (right column on large screens, stacked on mobile) |

The layout always renders a wide `NewsletterPod` at the bottom, outside the grid.

```astro
<Layout title="Page Title">
  <Hero slot="hero" />
  <MainContent />          <!-- goes into default slot -->
  <Fragment slot="aside">
    <MiniBioPod type="card" />
    <NewsletterPod type="mini" />
  </Fragment>
</Layout>
```

---

## Content Island CMS

All blog content (posts, mini-bio) is fetched via the `@content-island/api-client`.

**Client singleton:** `src/lib/client.ts`

```ts
import client from '#lib/client.ts';

// Fetch a list
await client.getContentList<Post>({
  contentType: 'Post',
  sort: { 'fields.date': 'desc' },
  pagination: { take: 6 },
});

// Fetch a single item
await client.getContent<MiniBio>({ contentType: 'MiniBio' });
```

**Content types defined in models:**

- `Post` (`post-collection.model.ts`): `id`, `language`, `title`, `slug`, `date` (ISO 8601), `summary`, `image` (Media), `content` (markdown string), `readTime`
- `MiniBio` (`mini-bio.model.ts`): `id`, `language`, `title`, `name`, `role`, `description`, `image` (Media), `imageAlt`

---

## Astro Server Actions (Like Button)

Astro Actions are defined in `src/actions/index.ts` and exported as both `server` and `actions`.

- `addLike(slug: string)` — increments the in-memory like count for a post slug
- `getLikes(slug: string)` — returns the current count

> **Note:** The like store is in-memory (`Map<string, number>`). Likes reset on every server restart. To persist, replace `repository.ts` with a database or external API call.

The `LikeButton` React component (`src/pods/post/components/like-button.component.tsx`) is an interactive island that calls these actions client-side via `astro:actions`.

---

## Styling Conventions

### Tailwind CSS v4
Tailwind is configured via the `@tailwindcss/vite` plugin — there is no `tailwind.config.*` file. Theme customizations are declared directly in `src/styles/global.css` using `@theme {}`.

### Design Tokens (CSS custom properties)
Defined in `:root` in `global.css`:

- **Typography scale**: `--step--2` through `--step-6` — fluid values from Utopia, mapped to Tailwind text sizes (`text-xs` → `text-5xl`)
- **Primary palette**: `--color-primary-50` through `--color-primary-950` (green-based)
- **Secondary palette**: `--color-secondary-*` (blue-based)
- **Fonts**: `--font-instrument` (Instrument Sans, used for headings), `--font-geist` (Geist, used for body)

### Dark Mode
Dark mode is implemented with the `dark` class on `<html>`. The CSS custom variant is:
```css
@custom-variant dark (&:where(.dark, .dark *));
```
Palette values are inverted in `:root.dark`. Use `dark:` Tailwind variants where needed.

### Markdown Content
Rendered markdown should receive the `marked` CSS class (defined in `global.css` `@layer components`) for consistent prose styling including code blocks (highlight.js with `github-dark` theme).

---

## TypeScript Conventions

- Config extends `astro/tsconfigs/strict` — all strict checks are enabled.
- JSX is handled by React (`jsx: "react-jsx"`, `jsxImportSource: "react"`).
- Use `interface` for object shapes (CMS models), `type` for unions and aliases.
- All Astro component props are typed with a local `interface Props { ... }` in the component frontmatter.

---

## Formatting

Prettier is configured in `.prettierrc`:

- Print width: **120**
- Single quotes, no semicolons... wait — `semi: true` (semicolons **on**)
- Tab width: 2 spaces, LF line endings
- Trailing commas: ES5 style
- Arrow parens: omit when possible (`avoid`)
- Plugins: `prettier-plugin-astro`, `prettier-plugin-tailwindcss` (auto-sorts class names)

Run formatter:
```bash
npx prettier --write .
```

---

## Known Issues / Notes

- `src/actions/intex.ts` is a misspelled duplicate of `index.ts` kept for backwards compatibility. Do not rename or delete it; fix by importing from `index.ts` instead.
- The likes repository is in-memory only. Data does not persist across restarts.
- `src/pods/popular-posts/mock-data.ts` contains hardcoded mock data. Popular posts are not yet fetched from the CMS.
- The about page (`src/pages/about.astro`) and experience/tool pods may have limited or placeholder content.

---

## MCP Server (VS Code)

An Astro documentation MCP server is configured at `.vscode/mcp.json`:
```
https://mcp.docs.astro.build/mcp
```
This provides AI assistants in VS Code with direct access to Astro documentation.
