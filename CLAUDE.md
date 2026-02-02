# CLAUDE.md

## Project Overview

Personal portfolio website for Marcelo — a developer and AI specialist. This is a GitHub Pages site (`github.io`) serving a static single-page portfolio.

## Architecture

- **Single-file architecture**: All HTML, CSS, and JavaScript live in `index.html`
- **No build tools or dependencies**: Pure static site with no package manager, bundler, or framework
- **No external CSS/JS libraries**: Only external resource is Google Fonts (Syne, DM Sans)

## Tech Stack

- HTML5 (semantic elements)
- CSS3 (embedded in `<style>` — CSS variables, flexbox, grid, keyframe animations, media queries)
- Vanilla JavaScript (embedded in `<script>` — Intersection Observer API for scroll animations)

## File Structure

```
index.html   — Entire portfolio site (HTML + CSS + JS)
README.md    — Repo description
CLAUDE.md    — This file
```

## Design Details

- **Theme**: Dark mode with cyan (`#00d4ff`), purple (`#7c3aed`), and pink (`#ff006e`) accent colors
- **Responsive**: Media queries targeting `max-width: 768px` for mobile
- **Animations**: `fadeIn`, `fadeInUp`, `fadeInDown`, `gradientShift` keyframes; scroll-triggered via Intersection Observer

## Development Notes

- Edit `index.html` directly — there is no build step or compilation
- Test by opening `index.html` in a browser or via GitHub Pages
- Keep all styles and scripts inline within `index.html` to maintain the single-file pattern
- The projects section is a work in progress (placeholder content)
