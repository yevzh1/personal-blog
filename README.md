# personal-blog

A minimal, fast personal blog and portfolio built with [Astro](https://astro.build). Features dark/light theme toggle, markdown-based blog posts, and a clean single-page layout with sections for posts, about, projects, and contact.

<img width="1788" height="2146" alt="image" src="https://github.com/user-attachments/assets/d1843229-897c-4dd7-b785-01c81ad33ae6" />

## Features

- **Astro 5** — static site generation with zero client-side JS by default
- **Dark / Light theme** — toggle with system preference detection and `localStorage` persistence
- **Markdown blog** — write posts in `.md` files with frontmatter (`title`, `excerpt`, `date`, `readTime`)
- **Responsive design** — mobile-friendly layout using Inter and JetBrains Mono fonts
- **Single-page sections** — Posts, About, Projects, Contact all on the home page
- **Individual post pages** — dynamic routes via `[slug].astro`
- **Posts listing page** — browse all posts at `/posts`

## Project Structure

```
src/
├── components/
│   └── PostCard.astro        # Blog post preview card
├── content/
│   └── posts/                # Markdown blog posts
├── layouts/
│   └── Base.astro            # Shared HTML layout with nav, hero, footer
├── pages/
│   ├── index.astro           # Home page
│   └── posts/
│       ├── index.astro       # All posts listing
│       └── [slug].astro      # Individual post page
├── styles/
│   └── global.css            # All styles (theme variables, layout, components)
└── content.config.ts         # Content collection schema
```

## Prerequisites

- [Node.js](https://nodejs.org) 18+
- npm (or pnpm / yarn)

## Getting Started

```bash
# Install dependencies
npm install

# Start the dev server (http://localhost:4321)
npm run dev

# Build for production
npm run build

# Preview the production build locally
npm run preview
```

## Adding a Blog Post

Create a new `.md` file in `src/content/posts/`:

```markdown
---
title: My New Post
excerpt: A short summary of the post.
date: 2026-02-18
readTime: 4 min
---

Post content goes here...
```

The post will automatically appear on the home page (latest 5) and the `/posts` listing.

## Customization

- **Site name & bio** — edit `src/layouts/Base.astro` (nav logo, hero heading, tagline)
- **Social links** — update URLs in `src/layouts/Base.astro` hero section
- **About / Projects / Contact** — edit the corresponding sections in `src/pages/index.astro`
- **Styles** — all CSS lives in `src/styles/global.css` with CSS custom properties for theming
- **Avatar** — replace `public/avatar.jpg`

## License

MIT
