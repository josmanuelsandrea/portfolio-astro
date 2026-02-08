# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Personal portfolio and blog for Josmanuel Sandrea (Full Stack Developer, founder of Motrix Latam). Built with Astro 5 and MDX. The site is in Spanish.

## Commands

- `npm run dev` — Start dev server at localhost:4321
- `npm run build` — Production build to `./dist/`
- `npm run preview` — Preview production build locally

## Architecture

- **Astro 5** with MDX integration, TypeScript strict mode, ES modules
- **BaseLayout** (`src/layouts/BaseLayout.astro`) — Single shared layout with nav, footer, and global styles. Accepts `title` (required) and `description` (optional) props. All CSS variables (colors, spacing) are defined here in `:root`
- **Content Collections** — Blog posts live in `src/content/blog/` as Markdown/MDX files. Schema defined in `src/content/config.ts` with fields: `title`, `description`, `date`, `tags`, and optional `draft`. Draft posts are filtered out in the blog index
- **Pages** — File-based routing under `src/pages/`. Blog listing at `/blog/`, individual posts resolved by slug
- **Styling** — Scoped `<style>` blocks per component/page using CSS custom properties from BaseLayout. No CSS framework. Responsive breakpoint at 768px

## Planned Pages (from nav)

Routes `/sobre-mi`, `/portafolio`, `/cv`, and `/contacto` are linked in the nav but not yet implemented.
