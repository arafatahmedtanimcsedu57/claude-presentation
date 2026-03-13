# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a standalone **Reveal.js presentation** for introducing Claude AI to an engineering team. The entire presentation lives in a single `index.html` file with inline CSS and no build step.

A companion tool in `marp-slide/` is a Claude Code skill for generating Marp-based presentations using pre-built themes and templates.

## Running the Presentation

Open directly in a browser:
```
open index.html
```

Or serve locally (recommended for full feature support):
```
python -m http.server 8000
```

Then navigate to `http://localhost:8000`.

**Keyboard shortcuts:** Arrow keys / Space to navigate, `F` for fullscreen, `S` for speaker notes, `?` for all shortcuts.

## Architecture

### Main Presentation (`index.html`)
- Single self-contained HTML file (~1,268 lines)
- Reveal.js 5.1.0 loaded via CDN
- All CSS is inline (no external stylesheets)
- Fonts: Inter (body) + JetBrains Mono (code) via Google Fonts CDN
- Plugins: Highlight.js (code blocks), Notes (speaker notes), Zoom

### Design Tokens (CSS variables)
```
--bg:      #0D1117   (dark background)
--surface: #161B22   (cards/panels)
--violet:  #7C3AED   (primary brand)
--cyan:    #06B6D4   (secondary accent)
--text:    #F0F6FC   (body text)
--muted:   #8B949E   (secondary text)
--codebg:  #1E2A3A   (code blocks)
--success: #10B981   (positive metrics)
--warning: #F59E0B   (before panels)
```

### Marp Slide Skill (`marp-slide/`)
A reusable Claude Code skill for creating professional Marp presentations:
- `SKILL.md` — skill definition invoked by Claude Code
- `assets/template-*.md` — 7 pre-built themes (basic, minimal, colorful, dark, gradient, tech, business)
- `assets/theme-*.css` — CSS for each theme
- `references/` — Marp syntax, image patterns, theme guide, best practices

## Slide Structure

12 slides with speaker notes and timing in `README.md`:
1. Title → 2. Problem → 3. What is Claude → 4. Why Claude → 5–8. Use Cases (Code Gen, Review, Docs, Architecture) → 9. ROI → 10. Adoption → 11. Roles → 12. CTA

## Editing Guidelines

- Add new slides by inserting `<section>` elements inside the `.slides` container
- Reuse existing layout classes: `.two-col`, `.three-col`, `.four-col`, `.stat-card`, `.surface-card`, `.terminal-block`, `.badge`
- Speaker notes go inside `<aside class="notes">` within each `<section>`
- The `README.md` contains the full slide script and timing — keep it in sync when modifying slides
