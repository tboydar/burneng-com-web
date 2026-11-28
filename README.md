# AI Burn English — AI共燃英語團

> 21 days. A group of people whose English isn't great, getting better together with AI.

## What is this?

The **AI Burn English** website is the official home of a 21-day, AI-assisted English co-learning group. It is not for people who are already good at English; it is for people who want to build a steady practice habit and get better together.

The site introduces the group, explains the daily practice format, shows the team roster, and guides visitors who want to join as members or pacemakers. Site copy is written primarily in Traditional Chinese (zh-TW).

## Features

- p5.js fire-particle animation behind the hero section
- Responsive navigation with a mobile menu
- Pages for the group's method, joining instructions, and team roster
- Astro content collection schema for future posts
- Sitemap generation and default SEO / Open Graph metadata
- Warm fire palette, paper-like texture, and Traditional Chinese typography

## Tech Stack

- **Runtime**: Bun
- **Framework**: Astro 5
- **Styling**: Tailwind CSS v4
- **Animation**: p5.js
- **Deployment**: Cloudflare Pages

## Prerequisites

- [Bun](https://bun.sh/) installed locally

## Local Development

```bash
# Install dependencies
bun install --frozen-lockfile

# Start the dev server, then open the local URL printed by Astro
bun dev

# Build for production into dist/
bun run build

# Preview the production build locally
bun preview
```

There are no dedicated test or lint scripts in `package.json`; `bun run build` is the available validation command.

## Project Structure

```
public/           # Static assets served from the site root
src/
├── components/   # Reusable Astro components and interactive UI
├── content/      # Astro content collection schema
├── layouts/      # Shared page layouts
├── lib/          # Shared constants
├── pages/        # Routes, including the future posts route
└── styles/       # Global CSS and theme tokens
```

## Adding a Post

The `posts` collection schema is defined in `src/content/config.ts`. To publish a post, add a Markdown file under `src/content/posts/` with frontmatter matching the schema:

```markdown
---
title: "第一燃"
date: 2026-01-01
author: "dar"
tags: ["daily-burn"]
excerpt: "21 天共學的第一篇練習紀錄。"
---

Post content goes here.
```

The collection is currently empty, so Astro may print a warning that `src/content/posts/` does not exist. The build still succeeds; the warning disappears after the first post is added.

## Deployment

Pushes to `main` automatically build and deploy through `.github/workflows/deploy.yml`; the workflow can also be run manually with `workflow_dispatch`.

Required GitHub Actions secrets:

- `CF_API_TOKEN`
- `CF_ACCOUNT_ID`

Cloudflare Pages settings are in `wrangler.toml`:

```toml
name = "ai-burn-english"
compatibility_date = "2024-01-01"
pages_build_output_dir = "./dist"
```

## FAQ

### Where do I update the team roster?

The rendered roster is currently hard-coded in `src/components/TeamGrid.astro`.

### Where do I update external links?

Footer links are currently hard-coded in `src/components/Footer.astro`. Related constants also exist in `src/lib/constants.ts`.

### Why does the production build warn about a large JavaScript chunk?

The fire animation imports p5.js, which makes the generated client bundle larger than Vite's default warning threshold. The warning does not stop the build.

## Philosophy

- Warm, handcrafted feel — not cold AI aesthetic
- Paper texture + fire palette
- Mobile-first, accessible
- Written in Traditional Chinese (zh-TW) first

---

*Let's burn through English — together! 🔥*
