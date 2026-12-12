# AI Burn English — AI共燃英語團

A Traditional Chinese website for a 21-day English practice group. Participants use AI to rehearse everyday conversations and build a daily practice habit together.

## Site guide

| Page | What to edit |
| --- | --- |
| [Home](src/pages/index.astro) | Landing page sections and calls to action |
| [Method](src/pages/method.astro) | How the group practices each day |
| [Join](src/pages/join.astro) | Instructions for joining as a member or pacemaker |
| [Team](src/pages/team.astro) | Page layout and the [team roster](src/components/TeamGrid.astro) |

## Features

- p5.js fire-particle animation behind the hero section
- Responsive navigation with a mobile menu
- Pages for the group's method, joining instructions, and team roster
- Astro content collection schema for future posts
- Sitemap generation and default SEO / Open Graph metadata
- Warm fire palette, paper-like texture, and Traditional Chinese typography

## Tech Stack

- **Runtime**: Node.js 26 with Bun for package management
- **Framework**: Astro 7
- **Styling**: Tailwind CSS v4
- **Animation**: p5.js
- **Deployment**: Cloudflare Pages

## Prerequisites

- Node.js 22.23.4 or later (the deployment workflow uses Node.js 26)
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
├── content.config.ts  # Markdown posts collection
├── layouts/      # Shared page layouts
├── lib/          # Shared constants
├── pages/        # Routes, including the future posts route
└── styles/       # Global CSS and theme tokens
```

## Adding a Post

The `posts` collection schema is defined in [`src/content.config.ts`](src/content.config.ts). To publish a post, add a Markdown file under `src/content/posts/` with frontmatter matching the schema:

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

The collection is currently empty, so the build may warn about the missing posts directory. Create `src/content/posts/` when adding the first article. Review names, photos and links with the people featured before publishing a post or updating the roster.

## Check the first post before publishing

Save the example above as `src/content/posts/day-01.md` in a local checkout. Run `bun run build` and `bun preview`, then open `/posts/day-01/` on the preview origin. Look for the title, author, date, `daily-burn` tag and body.

Two small edits isolate common publishing problems.

- Remove `tags` and rebuild. [PostLayout](src/layouts/PostLayout.astro) defaults to an empty array and skips the tag row.
- Change just `excerpt` and rebuild. The schema accepts the field, but the [post route](src/pages/posts/%5B...slug%5D.astro) passes only the title, date, author and tags to the layout. The excerpt won't appear in the article.

If the page is missing, check the filename and collection ID first. The route uses `post.id` as the slug, following [Astro’s content collection routing pattern](https://docs.astro.build/en/guides/content-collections/).

## Deployment

Astro generates a static `dist/` directory. The [Cloudflare Pages workflow](.github/workflows/deploy.yml) runs on pushes to `main` and supports manual dispatch. Review the target in [wrangler.toml](wrangler.toml) before deploying a fork.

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

- Warm colors and hand-drawn details
- Paper texture + fire palette
- Mobile-first, accessible
- Written in Traditional Chinese (zh-TW) first

---

*Let's burn through English — together! 🔥*
